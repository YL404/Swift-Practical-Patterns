# Swift Concurrency Core

**Use when**: Diagnosing Swift Concurrency compiler/lint diagnostics, choosing between `async let` / `TaskGroup` / `Task`, configuring Swift 6 / 6.2 / 6.4 concurrency settings, deduplicating in-flight async work, handling awaited cleanup / cancellation shields, observing throwing tasks, or naming tasks for diagnostics.
**Skip if**: You need actor internals, `Mutex`/`Atomic`, `Sendable` declarations, or retain-cycle fixes — use [actors-and-shared-state.md](actors-and-shared-state.md). For `AsyncSequence`, `AsyncStream`, or `AsyncAlgorithms`, use [async-streams.md](async-streams.md). For async tests, use [testing-and-concurrency.md](testing-and-concurrency.md).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect `Package.swift` / `.pbxproj` before version- or isolation-sensitive changes.

## Pre-Flight: Project Settings & Isolation Triage

Always inspect build settings before interpreting diagnostics or proposing fixes. Never guess—even for new Xcode 26+ projects (which often enable `MainActor` default isolation and Approachable Concurrency by default).

| Setting | SwiftPM (`Package.swift`) | Xcode (`.pbxproj`) | Impact |
|---|---|---|---|
| Language mode | `swiftLanguageModes` / `swiftLanguageVersions` / `-swift-version` (`// swift-tools-version:` alone is not a reliable proxy) | `SWIFT_VERSION` | Swift 6 promotes concurrency warnings to hard errors |
| Strict concurrency | `.enableExperimentalFeature("StrictConcurrency=targeted")` (or `complete`) | `SWIFT_STRICT_CONCURRENCY` (`minimal` / `targeted` / `complete`) | Controls Sendable & isolation enforcement in Swift 5 mode |
| Default isolation (Swift 6.2+) | `.defaultIsolation(MainActor.self)` | `SWIFT_DEFAULT_ACTOR_ISOLATION` | Per-module opt-in; changes unannotated declarations to `@MainActor` ([SE-0466](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0466-control-default-actor-isolation.md)) |
| Upcoming features | `.enableUpcomingFeature("NonisolatedNonsendingByDefault")` | `SWIFT_UPCOMING_FEATURE_*` | Alters `nonisolated async` execution, isolated conformances, etc. |
| Approachable Concurrency (Swift 6.2+) | Enable underlying upcoming features individually | `SWIFT_APPROACHABLE_CONCURRENCY` | Bundles `DisableOutwardActorInference`, `GlobalActorIsolatedTypesUsability`, `InferIsolatedConformances`, `InferSendableFromCaptures`, `NonisolatedNonsendingByDefault` |

### Core Guardrails

- **No blanket `@MainActor`**: Justify UI ownership before isolating a type or function to `@MainActor`.
- **Structured first**: Prefer `async/await`, `async let`, and `TaskGroup` over unstructured `Task`; use `Task.detached` only with a documented reason.
- **Smallest safe fix**: Do not combine migration with unrelated refactors.
- **Escape hatches require invariants**: Any `@preconcurrency`, `@unchecked Sendable`, or `nonisolated(unsafe)` must document why it is safe and when it will be removed.

### Common Diagnostic Triage

| Diagnostic | First Check | Smallest Safe Fix | Deeper Reference |
|---|---|---|---|
| `Main actor-isolated ... cannot be used from a nonisolated context` | Is the state truly UI-owned? | Isolate caller to `@MainActor` or use `await MainActor.run { ... }` only when main-actor ownership is intended | [actors-and-shared-state.md](actors-and-shared-state.md) |
| `Actor-isolated type does not conform to protocol` | Must the requirement access actor state? | Prefer isolated conformance (`extension Foo: @MainActor P`); use `nonisolated` only for truly actor-independent requirements | [actors-and-shared-state.md](actors-and-shared-state.md) |
| `Sending value of non-Sendable type ... risks causing data races` | What isolation boundary is crossed? | Keep access inside one actor, convert to immutable/value snapshot, or use `nonisolated(nonsending)` / `sending` | [actors-and-shared-state.md](actors-and-shared-state.md) |
| `... cannot satisfy conformance requirement for a 'Sendable' type parameter` (`SendableMetatype`) | Does the conformance carry global-actor isolation? | Make the conformance nonisolated, avoid passing `Type.self` across boundaries, or make the callee actor-aware | [actors-and-shared-state.md](actors-and-shared-state.md) |
| `Thread.current` unavailable from async contexts | Debugging by thread instead of isolation? | Reason in isolation domains; inspect runtime scheduling in Instruments/debugger | Below & [instruments-trace-workflow.md](instruments-trace-workflow.md) |
| `SwiftLint async_without_await` | Required by protocol, override, or `@concurrent`? | Remove `async`, or use narrow suppression — never add dummy `await` | [SwiftLint & Escape Hatches](#swiftlint--escape-hatches) |
| `wait(...) is unavailable from asynchronous contexts` | Legacy XCTest async test? | Replace with `await fulfillment(of:)` or migrate to Swift Testing | [testing-and-concurrency.md](testing-and-concurrency.md) |
| `@Observable` or Core Data concurrency warnings | Non-Sendable model crossing actors? | `@MainActor` for UI `@Observable`; pass `NSManagedObjectID` or Sendable DTOs | [state-and-observation.md](state-and-observation.md), [swiftdata-and-coredata.md](swiftdata-and-coredata.md) |

## Execution Model, Isolation & Swift 6.2 Semantics

### Key Distinctions

- **Isolation domain vs. thread**: Swift schedules tasks onto a hardware-sized cooperative thread pool. An `await` is a *potential* suspension point that frees the thread without blocking; tasks may resume on a different thread. `Thread.current` is unavailable from async contexts in Swift 6 language mode — never use thread IDs to reason about correctness.
- **Data race vs. race condition**: Compile-time isolation and `Sendable` prevent *data races* (unsynchronized concurrent memory access with a write), not *race conditions* (ordering/timing bugs across `await` suspension points or concurrent tasks).
- **Region-based isolation (`sending`) vs. `Sendable`**: `Sendable` allows concurrent sharing; region-based isolation and `sending` transfer exclusive ownership of a non-Sendable value across a boundary without allowing further access in the sender's region.

### Swift 6.2 `nonisolated async` ([SE-0461](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0461-async-function-isolation.md))

- **Pre-6.2 / flag off**: `nonisolated async` functions hop off the caller's actor onto the generic cooperative pool.
- **With `NonisolatedNonsendingByDefault` (Swift 6.2+)**: `nonisolated async` functions inherit the caller's isolation by default, avoiding unnecessary hops and `Sendable` friction.
- Use `@concurrent` to explicitly opt an `async` function (or `Task` closure) off the caller's actor for CPU/background work.
- Use `nonisolated(nonsending)` to guarantee caller-isolation inheritance regardless of module flags, allowing non-Sendable arguments without crossing isolation.

### Task Entry Isolation (Synchronous Prefix Rule)

`Task { ... }` inherits the enclosing actor context — including `@MainActor` when `defaultIsolation(MainActor.self)` is active. Choose entry isolation by inspecting the **synchronous prefix** (everything from `{` to the first `await`):

- **Prefix needs `@MainActor`** (e.g., setting `self.isLoading = true` before `await`): keep inherited `@MainActor` entry. Trivial non-main lines like `print` in the same prefix ride along rather than forcing an extra hop.
- **Prefix needs no `@MainActor`** (empty prefix, only `print`, `Task.sleep` backoff/retry, actor hop, or Sendable work): use `Task { @concurrent in ... }` and hop back with `await MainActor.run { ... }` only for the UI update.

```swift
// ✅ Prefix has no main-actor work — start off-main, hop back for UI mutation
Task { @concurrent in
    let data = try await fetchData()
    await MainActor.run { self.updateUI(with: data) }
}

// ✅ Prefix mutates @MainActor state before first await — keep inherited isolation
Task {
    self.isLoading = true
    let data = try await fetchData()
    self.updateUI(with: data)
}
```

Because `@concurrent` leaves the enclosing actor, move non-Sendable / `@MainActor` state touches inside `MainActor.run { ... }` (or capture `[weak self]` cleanly). Conversely, check if `defaultIsolation(MainActor.self)` is already active before writing redundant `MainActor.run` wrappers inside `@MainActor` code.

## Choosing Concurrency Primitives & Task Lifecycle

| Need | Primitive | Key Rules |
|---|---|---|
| Sequential async steps | `async/await` | Executes top-to-bottom; prefer `URLSession.shared.data(for:)` and typed throws `async throws(MyError)` |
| Fixed parallel fan-out (2–5 items) | `async let` | Starts immediately; omit `try await` on binding line; auto-cancels unawaited siblings on throw/scope exit; function bodies only |
| Dynamic parallel fan-out | `withTaskGroup` / `withThrowingTaskGroup` | Child errors only propagate when consumed (`for try await`, `next()`, `reduce`); call `group.cancelAll()` on early exit; use `addTaskUnlessCancelled` when appropriate |
| Fire-and-forget parallel side effects | `withDiscardingTaskGroup` / `withThrowingDiscardingTaskGroup` | Waits for all children without buffering results; first error cancels a throwing discarding group |
| Sync → async bridge | `Task { }` | Unstructured; inherits isolation/priority/task-locals; store handle to cancel |
| Fully independent background work | `Task.detached` | Last resort: drops isolation, priority (defaults to `.medium`), task-locals, and cancellation |

### Cancellation, Sleeping & Timeouts

- **Cooperative cancellation**: Check `try Task.checkCancellation()` or `Task.isCancelled` before expensive phases. Parent cancellation propagates automatically to structured children (`async let` / `TaskGroup`), not to unstructured `Task`s.
- **`Task.sleep(for:)` vs `Task.yield()`**: Always use `Task.sleep(for:)` (never legacy `Task.sleep(nanoseconds:)`). `Task.sleep(for:)` throws `CancellationError` on cancellation; `Task.yield()` does not check cancellation and may resume immediately if the current task has highest priority.
- **Timeout pattern**: Race the operation and a `Task.sleep(for: duration)` child inside `withThrowingTaskGroup`, then immediately call `group.cancelAll()` after the first `group.next()` returns so the losing child does not outlive the race.
- **Priorities**: `.high`/`.userInitiated`, `.medium`, `.utility`, `.low`, `.background` are scheduling hints, never correctness guarantees. The runtime escalates priority automatically to prevent priority inversion (e.g., high-priority task awaiting a low-priority task's `.value`).
- **SwiftUI `.task` / `.task(id:)`**: Automatically cancels when the view disappears or `id` changes — prefer over manual `Task` lifecycle management in views.

## Deduplicating Shared In-Flight Async Work

Because actors are reentrant across `await`, checking a cache and awaiting I/O directly allows concurrent callers to trigger duplicate loads. Store the in-flight `Task` handle *before* the first suspension ([WWDC21-10133](https://developer.apple.com/videos/play/wwdc2021/10133/?time=719)):

```swift
actor SharedSnapshot<Value: Sendable> {
    private var cached: Value?
    private var inFlight: Task<Value, Error>?
    private let load: @Sendable () async throws -> Value

    init(load: @escaping @Sendable () async throws -> Value) { self.load = load }

    func value() async throws -> Value {
        if let cached { return cached }
        if let inFlight { return try await inFlight.value }

        let task = Task { [load] in try await load() }
        inFlight = task
        defer { inFlight = nil }

        let value = try await task.value
        cached = value
        return value
    }
}
```

- **Single-owner publication**: Only the creating call clears `inFlight` and writes `cached` (with no suspension between them); failures are not cached so subsequent calls retry. Joining callers only await `inFlight.value`.
- **Cancellation policy**: The unstructured `Task` ([SE-0304](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0304-structured-concurrency.md#unstructured-tasks), [`Task`](https://developer.apple.com/documentation/swift/task)) intentionally decouples load lifetime from any single waiter — do not forward one waiter's cancellation to `task.cancel()`, or other waiters fail. Callers needing prompt cancellation checks must check `Task.isCancelled` before calling or committing results.
- **Execution & invalidation**: Wrapping `load` in `Task` does not guarantee offloading — mark `load` `@concurrent` if it must leave actor isolation. If adding invalidation/logout/TTL while suspended, tag each load with a generation ID so stale completions cannot overwrite newer state.

*Verification*: Verified on Xcode 27.1 / Swift 6.4 (Swift 5 & 6 modes, with and without `NonisolatedNonsendingByDefault`) for 64 concurrent waiters sharing one load, nil-optional caching, retry after failure, and non-forwarded waiter cancellation; production auth/invalidation/network behavior is caller-owned.

## Awaited Cleanup (`defer`) & Cancellation Shields (Swift 6.4)

### `defer { await ... }` ([SE-0493](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0493-defer-async.md))

Requires a **Swift 6.4 compiler** and an async enclosing context (no new OS deployment requirement; `#available` cannot enable it on older compilers).

```swift
func use(_ session: Session, fail: Bool) async throws {
    defer { await session.close() }
    try await session.work(fail: fail)
}
```

- **Lexical ordering**: Runs in reverse declaration order at scope exit (both normal return and error throw) before the caller resumes ([TSPL defer](https://github.com/swiftlang/swift-book/blob/main/TSPL.docc/ReferenceManual/Statements.md#defer-statement)). Register immediately after successful acquisition; do not offload required cleanup to an unstructured `Task { ... }`.
- **Error & reentrancy rules**: `defer` cannot throw out of its body — handle cleanup errors inside it, or use explicit `do/catch` control flow if cleanup failures must reach the caller (never silently swallow with `try?`). Inside an actor, awaited cleanup still suspends and is not atomic against reentrancy.
- **Cancellation visibility**: Cancellation remains visible inside deferred cleanup (e.g., `Task.sleep(for:)` throws `CancellationError`). On pre-6.4 compilers, explicitly `await` cleanup on both success and catch paths.

### `withTaskCancellationShield` ([SE-0504](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0504-task-cancellation-shields.md))

Requires **Swift 6.4 and iOS/macOS 27+ runtime** (cannot back-deploy). Use strictly for short, bounded resource release where observing cancellation would abort cleanup — never for retries, main work, or cancellation-terminated waits.

```swift
@available(iOS 27.0, macOS 27.0, *)
nonisolated(nonsending) func withReleasedResource(
    operation: () async throws -> Void,
    release: () async -> Void
) async throws {
    defer {
        await withTaskCancellationShield {
            await release()
        }
    }
    try await operation()
}
```

- Inside the shield: static `Task.isCancelled` is `false`, `Task.checkCancellation()` does not throw, cancellation handlers registered *inside* are suppressed (outer handlers are unaffected), and structured children spawned inside do not inherit incoming cancellation (explicit child/group cancellation still works; shielding only `group.addTask` does not shield the child's execution).
- A retained `Task` handle still exposes the true cancelled state; leaving the shield restores cancellation visibility.

*Verification*: Local macOS 27.0.1 / Xcode 27.1 (Swift 6.4) checks confirmed awaited `defer` ordering, error-path waiting, cancellation visibility, and `withTaskCancellationShield` availability gating (rejected unguarded on macOS 26); cancellation-handler suppression and real I/O latency bounds follow SE-0504 and were not exercised locally.

## Throwing Task Outcomes & Async `Result` (Swift 6.4)

- **Unused throwing tasks ([SE-0520](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0520-discardableresult-task-initializers.md))**: Swift 6.4 warns when an unstructured throwing `Task` (including detached/immediate variants) is ignored. Either handle errors inside the closure or retain the handle and `try await task.value` (storing a handle alone does not observe failure; `_ = Task { ... }` only silences the warning).
- **SDK constraint**: In the Xcode 27.1 SDK, throwing `Task` initializers are still constrained to `Failure == any Error` (typed `Task<Value, MyError>` initializers are rejected). Inspect the installed SDK before exposing a typed `Task` failure.
- **Async `Result.init(catching:)` ([SE-0530](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0530-async-result-support.md))**: Captures success/failure in the current task (preserving isolation, no extra task) and supports typed throws when explicitly annotated:

```swift
func capturedCount() async -> Result<Int, LoadFailure> {
    await Result { () async throws(LoadFailure) -> Int in
        try await loadCount()
    }
}
```

`Result.init(catching:)` does not pre-check cancellation; if the error type permits `CancellationError`, cancellation is captured as `.failure`. On older toolchains, use explicit `do/catch`.

## Task Names for Diagnostics (Swift 6.2+ / [SE-0469](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0469-task-names.md))

Task names are optional, immutable diagnostic labels — they do not establish uniqueness/identity or alter isolation, priority, cancellation, or ownership. Never parse names for business logic or embed sensitive user data.

| Operation | Compiler / Runtime Requirement | Fallback / Caveat |
|---|---|---|
| Pass `name:` to `Task`, `Task.detached`, `group.addTask` | Swift 6.2+ | Deploys to older OS versions; older runtimes ignore the label |
| Read static [`Task.name`](https://developer.apple.com/documentation/swift/task/name-swift.type.property) | iOS 26+ / macOS 26+ | Guard with `@available` when deploying earlier |
| Read instance [`task.name`](https://developer.apple.com/documentation/swift/task/name-swift.property) | Swift 6.4 + iOS 27+ / macOS 27+ | Separate availability from static `Task.name` |
| SwiftUI [`.task(name:)` / `.task(id:name:)`](https://developer.apple.com/documentation/swiftui/view/task(id:name:priority:file:line:_:)) | Xcode 27.1 SDK (deploys to iOS 15 / macOS 12) | `name`/`file`/`line` take effect on iOS/macOS 26.4+; `nil` generates a `file:line` label; `id` controls restarts, `name` does not |

No explicit naming syntax exists for `async let` ([SE-0469 future directions](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0469-task-names.md#future-directions)) — never wrap an `async let` expression in an unstructured `Task` solely to add a name; use named `TaskGroup` children instead.

*Verification*: Checked against SE-0469, Apple docs, and Xcode 27.1 / Swift 6.4 SDK interfaces (macOS 27.0.1 runtime + iOS/macOS availability typechecks); LLDB/Instruments display requires separate profiling validation.

## Swift 6 Migration, Interop & Linting

### Incremental Migration Sequence

1. Start with an isolated leaf package or file; update third-party dependencies in a separate PR first.
2. Add `async` wrappers alongside deprecated closure APIs using `withCheckedThrowingContinuation` so callers and tests migrate independently.
3. For app targets (not libraries), consider Swift 6.2 `.defaultIsolation(MainActor.self)`.
4. Raise `SWIFT_STRICT_CONCURRENCY` incrementally: `minimal` → `targeted` → `complete`.
5. Migrate upcoming features individually before flipping Approachable Concurrency: use Xcode Build Setting **Migrate** or `swift package migrate --target MyTarget --to-feature ExistentialAny` (also supports `InferIsolatedConformances`).
6. Switch to Swift 6 language mode.
7. **Validation loop per change**: Build → fix one diagnostic category → rebuild → run tests (`swift test` / Cmd+U). Keep PRs small and avoid mixing refactors.

### Interop Patterns (GCD, Combine, Notifications)

- **GCD → Isolation**: `DispatchQueue.main.async` → `@MainActor`; `DispatchQueue.global().async` → `async` (or `@concurrent` to guarantee leaving caller isolation); serial queue protecting state → `actor` (or `Mutex` for synchronous contracts; see [actors-and-shared-state.md](actors-and-shared-state.md)).
- **Combine `sink` actor trap**: `NotificationCenter` / Combine `sink` closures do not enforce actor isolation at compile time and can crash if notifications post off-main. Migrate to `for await _ in NotificationCenter.default.notifications(named:)` or wrap temporarily in `Task { @MainActor in ... }`. For stream operator migrations, see [async-streams.md](async-streams.md).
- **Concurrency-safe notifications (iOS 26+ / macOS 26+)**: Prefer typed `NotificationCenter.MainActorMessage` (guaranteed `@MainActor` delivery) and `NotificationCenter.AsyncMessage` with `NotificationCenter.MessageIdentifier` over `userInfo`/`Any` casting.

### SwiftLint & Escape Hatches

- **`async_without_await`**: Never silence with dummy `await Task.yield()` or `await Task { ... }.value` — that injects meaningless suspension points. Remove `async` if unneeded; when forced by protocol, override, or `@concurrent`, use narrow `// swiftlint:disable:next async_without_await`.
- **`unowned_variable_capture`**: Avoid `unowned` in async closures/tasks where lifetime spans suspension points; prefer `[weak self]`.
- **`@preconcurrency import` / `nonisolated(unsafe)` / `@unchecked Sendable`**: Only when compiler-prompted or owning a verified lock; always document the safety invariant and a removal ticket. The compiler warns when `@preconcurrency` becomes unused.

## Sources

- [Defer in Swift explained with Code Examples](https://www.avanderlee.com/swift/defer-usage-swift/)
- [Swift 6.4: What's New in Concurrency](https://www.avanderlee.com/concurrency/swift-6-4-whats-new-in-concurrency/)
- [Task Names in Swift Concurrency](https://artemnovichkov.com/blog/task-names-in-swift-concurrency)
- [How I Architect SwiftUI Apps for Swift Concurrency – So the Compiler Stays Quiet](https://www.swiftyplace.com/blog/swiftui-architecture-swift-concurrency)
