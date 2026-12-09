# Async Sequences, Streams, and AsyncAlgorithms

**Use when**: Iterating values arriving over time, bridging callback or delegate APIs into `AsyncStream` / `AsyncThrowingStream`, configuring stream buffering and cancellation cleanup, or applying time-based/combining operators from `swift-async-algorithms`.
**Skip if**: You only return a single async value or need task orchestration — use [concurrency-core.md](concurrency-core.md). For `@Observable` / `Observations` UI state, use [state-and-observation.md](state-and-observation.md). For retain-cycle prevention in infinite `for await` loops, use [actors-and-shared-state.md](actors-and-shared-state.md).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect `Package.swift` / `.pbxproj` before version- or isolation-sensitive changes.

## Choosing the Right Abstraction

| Need | Preferred Tool | Why |
|---|---|---|
| Single async result | Regular `async throws` function | Never wrap a one-shot request/response in `AsyncStream` |
| Bridge callbacks, progress handlers, or delegates | `AsyncStream` / `AsyncThrowingStream` | Built into stdlib; supports buffering and `onTermination` cleanup |
| Pull-based polling loop | `AsyncStream(unfolding:onCancel:)` | Drives next element on consumer demand |
| Reusable sequence protocol type | Custom `AsyncSequence` + `AsyncIteratorProtocol` | Rarely needed in app code; check `Task.isCancelled` in `next()` |
| Debounce, throttle, timers, `merge`, `combineLatest`, `zip`, `chain` | [`swift-async-algorithms`](https://github.com/apple/swift-async-algorithms) | Battle-tested stream operators with structured cancellation |
| Producer-consumer backpressure (point-to-point) | `AsyncChannel` / `AsyncThrowingChannel` | `await channel.send(_:)` suspends until a consumer receives |
| Broadcast / multicast to multiple independent subscribers | Per-subscriber `AsyncStream` continuations in an actor (or dedicated multicast library) | Neither `AsyncStream` nor `AsyncChannel` broadcasts to all consumers |
| System notifications | `NotificationCenter.default.notifications(named:)` or iOS 26+ `MainActorMessage` / `AsyncMessage` | Compile-time concurrency safety over legacy `addObserver` / Combine `sink` |

## `AsyncSequence`, `AsyncStream` & `AsyncThrowingStream`

### Custom `AsyncSequence`

Return `nil` from `next()` on completion or cancellation (`guard !Task.isCancelled else { return nil }`). Standard library sequences already provide `map`, `filter`, `compactMap`, and `contains` without extra dependencies.

### Bridging Callbacks & Delegates

- **Progress + completion callbacks**: Use `AsyncThrowingStream` and yield intermediate states, then `continuation.yield(with: result.map { .finished($0) })` followed by `continuation.finish()` (or `continuation.finish(throwing: error)`).
- **Delegates / observers**: Capture the continuation, yield events from delegate callbacks, and **always** attach `continuation.onTermination` to stop updates, remove observers, or cancel underlying tasks:

```swift
func watchDirectory(fd: Int32, path: String) -> AsyncStream<FileEvent> {
    AsyncStream(bufferingPolicy: .bufferingNewest(1)) { continuation in
        let source = DispatchSource.makeFileSystemObjectSource(
            fileDescriptor: fd,
            eventMask: .write,
            queue: .main
        )
        source.setEventHandler { continuation.yield(.fileChanged(path)) }
        continuation.onTermination = { @Sendable _ in source.cancel() }
        source.resume()
    }
}
```

- **Standard integrations**: `NotificationCenter.default.notifications(named:)`, Combine `publisher.values`, and `for await result in group` (`TaskGroup`).

## Buffering, Lifecycle & Single-Consumer Rules

### Buffer Policies

Choose the policy to match producer/consumer speed mismatch:

| Policy | Behavior | Use When |
|---|---|---|
| `.unbounded` (default) | Buffers every yielded element until consumed | All events matter and burst size is bounded (risk: unbounded memory growth if consumer stalls) |
| `.bufferingNewest(n)` | Keeps only the latest `n` values, dropping oldest | Location updates, file-watch notifications, sensor readings |
| `.bufferingOldest(n)` | Keeps the first `n` values, dropping newer ones | Fixed-capacity admission queues |
| `.bufferingNewest(0)` | Drops all values emitted when no consumer is actively awaiting | Live-only event taps where historical emissions are irrelevant |

### Lifecycle Boundaries

- **Always call `finish()` / `finish(throwing:)`**: Otherwise `for await` loops hang indefinitely.
- **No values after termination**: Calls to `yield` after `finish()` are silently dropped.
- **No explicit `.cancel()` method**: Streams terminate when the consuming `Task` cancels or the stream goes out of scope, firing `onTermination` with `.cancelled` (normal completion fires `.finished` / `.finished(Error?)`).
- **Single-consumer only**: Iterating the same `AsyncStream` from two tasks splits elements unpredictably between them.
- **Avoid retain cycles**: In an object that stores a `Task` iterating an infinite stream, capture `[weak self]` with `guard let self else { return }` and cancel the task on teardown (see [actors-and-shared-state.md](actors-and-shared-state.md)).

## Swift Async Algorithms (`import AsyncAlgorithms`)

Add `.package(url: "https://github.com/apple/swift-async-algorithms", from: "1.0.0")` when stream pipelines need time-based, combining, or backpressure primitives.

### Time-Based Operators

- **`debounce(for:tolerance:clock:)`**: Waits for inactivity before emitting (e.g., search queries).
  - *Reconciling debounce approaches*: Never spawn an uncancelled `Task { try? await Task.sleep(...) }` per keystroke — concurrent tasks finish out of order. For simple SwiftUI views without an extra package, `.task(id: query) { try await Task.sleep(for: ...); ... }` (or cancelling a stored `Task`) is valid; prefer `AsyncAlgorithms.debounce(for:)` when composing stream pipelines or chaining `.removeDuplicates()`.
- **`throttle(for:clock:reducing:)`**: Emits at most one value per interval (e.g., button taps). Supports `.latest` (default), `.oldest`, or a custom reducing closure (`{ $0 + $1 }`).
- **`AsyncTimerSequence(interval:clock:)`**: Periodic tick sequence replacing manual `while !Task.isCancelled` sleep loops.

### Combining & Utility Operators (Stable)

| Operator | Semantics | Typical Use |
|---|---|---|
| `merge(_:...)` | Interleaves elements from independent sequences as they arrive; cancellation propagates to all inputs | Multi-room chat feeds, independent event sources |
| `combineLatest(_:...)` | Emits tuple of latest values whenever any sequence emits (after all have emitted once) | Multi-field form validation |
| `zip(_:...)` | Pairs elements strictly in index order; ends when shortest finishes | Pairing downloaded images with metadata |
| `chain(_:...)` | Emits all elements of first sequence, then starts second | Cache stream followed by network stream |
| `removeDuplicates()` | Drops consecutive equal values | Suppressing redundant state emissions |
| `chunks(ofCount:)` / `chunked(by:)` | Batches elements by count or time/condition | Bulk database/network writes |
| `compacted()` / `adjacentPairs()` | Strips `nil` values / pairs `(previous, current)` | Stream cleanup, delta calculation |

```swift
import AsyncAlgorithms

// Debounce + deduplicate search stream
for await query in searchQueryStream
    .debounce(for: .milliseconds(500))
    .removeDuplicates()
{
    self.results = (try? await APIClient.searchArticles(query)) ?? []
}

// Continuous form validation
for await (username, email) in usernameStream.combineLatest(emailStream) {
    self.formState = validate(username: username, email: email)
}
```

### Backpressure with `AsyncChannel` & `AsyncThrowingChannel`

`AsyncChannel` and `AsyncThrowingChannel` suspend producers at `await channel.send(value)` until a consumer receives (true backpressure), and finish via `channel.finish()` / `channel.finish(throwing:)`.

**Critical distinction — point-to-point, not broadcast**: Unlike Combine's `.share()`, `AsyncChannel` delivers each sent element to **one** awaiting consumer (competing-consumer / work-queue semantics). If multiple independent subscribers each need every event, create an isolated `AsyncStream` per subscriber managed by an actor (removing its continuation in `onTermination`), or use a dedicated multicast package such as `AsyncExtensions`.

## Combine-to-Concurrency Operator Mapping

| Combine | Swift Concurrency / AsyncAlgorithms | Notes |
|---|---|---|
| `.debounce` / `.throttle` / `.timer` | `debounce` / `throttle` / `AsyncTimerSequence` | Stable in `AsyncAlgorithms` |
| `.merge` / `.combineLatest` / `.zip` | `merge` / `combineLatest` / `zip` | Stable in `AsyncAlgorithms` |
| `.concat` / `.removeDuplicates` | `chain` / `removeDuplicates` | Stable in `AsyncAlgorithms` |
| `.flatMap` (concurrent fan-out) | `withTaskGroup` / `withThrowingTaskGroup` | Structured cancellation; different semantics from FRP `flatMap` |
| `.receive(on:)` | `@MainActor` / `Task` isolation | Use isolation domains instead of dispatch queues |
| `.eraseToAnyPublisher()` | `any AsyncSequence` (or `some AsyncSequence<T, E>`) | Avoid unnecessary type erasure |
| `.share()` | Per-subscriber streams (broadcast) or `AsyncChannel` (point-to-point backpressure) | Verify whether consumers should *each* receive every value or *share* work |

## Common Failure Modes

- **Forgotten `continuation.finish()`**: Consumers block forever waiting for the next element.
- **Forgotten `onTermination`**: Bridged delegates, `DispatchSource`s, or inner tasks leak after consumer cancellation.
- **Wrapping single-shot calls in `AsyncStream`**: Use `async throws -> Value` instead.
- **Sharing one `AsyncStream` across tasks**: Values split randomly between consumers.
- **Treating `AsyncChannel` as broadcast**: Only one consumer receives each element.
- **Uncancelled `Task.sleep` debounce**: Spawns overlapping tasks that resolve out of order.
