# Actors, Sendable, and Shared State

**Use when**: Designing thread-safe mutable state (`actor`, `@MainActor`, `Mutex`, `Atomic`), fixing `Sendable` / `SendableMetatype` / isolated-conformance diagnostics, working with `weak let` or `~Sendable`, or eliminating retain cycles in long-lived tasks.
**Skip if**: You need task orchestration, `nonisolated async` / `@concurrent` execution rules, or Swift 6 migration steps — use [concurrency-core.md](concurrency-core.md). For `@Observable` UI state, use [state-and-observation.md](state-and-observation.md). For `NSManagedObject` / SwiftData concurrency, use [swiftdata-and-coredata.md](swiftdata-and-coredata.md).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect `Package.swift` / `.pbxproj` before version- or isolation-sensitive changes.

## Choosing a Synchronization Primitive

| Requirement | Primitive | Key Characteristics |
|---|---|---|
| Async mutable shared state | `actor` | Cooperative (non-blocking), serialized access, implicit `Sendable`, reentrant across `await` |
| UI-owned state & view models | `@MainActor` | Shared main-thread isolation domain across types/functions |
| Shared non-UI domain across types | Custom `@globalActor` | Single shared executor; always declare `private init()` to prevent duplicate executors |
| Synchronous shared state / non-async API | `Synchronization.Mutex` (iOS 18+ / macOS 15+) | Blocks contending threads; short synchronous critical sections only; checked `Sendable` |
| Independent numeric counter / metric | `Synchronization.Atomic` (iOS 18+ / macOS 15+) | Lock-free read-modify-write for a single value; no multi-field invariants |

Never replace an `actor` with `Mutex` on unmeasured speed assumptions — benchmark the actual workload first. Never use semaphores or ad hoc blocking locks across `await` points.

## Actors, Isolation & Reentrancy

Actors are reference types with compiler-enforced serialized access and implicit `Sendable` conformance. Actors cannot inherit from other actors or classes (except `NSObject` for Objective-C interop). Every external read or mutation crosses isolation via `await`.

### Actor Reentrancy

An actor unlocks at every `await` suspension point, allowing other tasks to enter and mutate state before the first task resumes.

- **Rule**: Perform all related state reads and mutations *before* suspending, or re-validate assumptions after `await`.
- To deduplicate concurrent async loads across an actor suspension, store the in-flight `Task` before suspending (see [concurrency-core.md](concurrency-core.md)).

### Reducing Suspension Points

Batch multiple actor operations under a single `await` using `isolated` parameters or isolated closures:

```swift
actor Database {
    func transaction<T>(
        _ operation: @Sendable (_ db: isolated Database) throws -> T
    ) throws -> T {
        beginTransaction()
        defer { commitTransaction() }
        return try operation(self)
    }
}
```

### `#isolation` Macro & Task Isolation Inheritance ([SE-0420](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0420-inheritance-of-actor-isolation.md))

Generic async helpers can inherit the caller's isolation via `isolation: isolated (any Actor)? = #isolation`, avoiding unnecessary hops and `Sendable` requirements.

When spawning an unstructured `Task` inside such a helper that must touch a non-Sendable argument, explicitly reference `_ = isolation` inside the closure body so the `Task` inherits the caller's isolation:

```swift
func process(
    delegate: NonSendableDelegate,
    isolation: isolated (any Actor)? = #isolation
) {
    Task {
        _ = isolation  // Required: [isolation] capture list alone does not inherit isolation
        delegate.doWork()
    }
}
```

### `@MainActor` & `MainActor.assumeIsolated`

- Prefer `@MainActor` declarations or `await MainActor.run { ... }`.
- Reserve `MainActor.assumeIsolated { ... }` strictly for synchronous callbacks whose contract guarantees main-thread execution (it traps at runtime if invoked off-main).

### `nonisolated`, Isolated Conformances & `SendableMetatype` (Swift 6.2+)

- Mark members `nonisolated` only when they access immutable `let` Sendable data or no actor state at all.
- With Swift 6.2 (`InferIsolatedConformances` / [SE-0470](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0470-isolated-conformances.md)), prefer global-actor isolated conformances when protocol methods touch isolated state:

```swift
extension PersonViewModel: @MainActor Equatable {
    static func == (lhs: PersonViewModel, rhs: PersonViewModel) -> Bool {
        lhs.id == rhs.id && lhs.name == rhs.name
    }
}
```

- **`SendableMetatype` error**: An isolated conformance (`extension C: @MainActor P`) **cannot** satisfy a generic requirement expecting `P & SendableMetatype` (or `T: P & Sendable`) when passing `C.self`. Fix by:
  1. Making the conformance nonisolated (`nonisolated static func ...`) if requirements do not touch actor state.
  2. Calling the static method directly instead of passing the metatype through the generic boundary.
  3. Making the generic callee actor-aware if you own its signature.

### Custom `SerialExecutor`

Keep the default actor executor unless integrating with legacy `DispatchQueue`-bound APIs or C++ thread-affinity constraints. Implement `SerialExecutor.enqueue(_ job: consuming ExecutorJob)` and expose `nonisolated var unownedExecutor: UnownedSerialExecutor`.

## Synchronous Shared State: `Mutex` and `Atomic`

Requires Swift 6 toolchain and `import Synchronization` (iOS 18+, macOS 15+, Mac Catalyst 18+, tvOS 18+, watchOS 11+, visionOS 2+ — does not back-deploy).

### `Mutex` ([SE-0433](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0433-mutex.md))

[`Mutex`](https://developer.apple.com/documentation/synchronization/mutex) pairs protected state with a non-recursive lock. Store it as `private let`; a `final class` whose only storage is a `Mutex` receives checked `Sendable` conformance even when the protected state is non-Sendable.

```swift
import Synchronization

final class IntegerCache: Sendable {
    private let entries = Mutex<[String: Int]>([:])

    func value(for key: String) -> Int? {
        entries.withLock { $0[key] }
    }

    func insertIfAbsent(_ value: Int, for key: String) -> Bool {
        entries.withLock { entries in
            guard entries[key] == nil else { return false }
            entries[key] = value
            return true
        }
    }
}
```

- **Compound invariants in one lock**: Keep check-and-insert inside a single [`withLock`](https://developer.apple.com/documentation/synchronization/mutex/withlock(_:)) call; separate locked getters and setters create race windows.
- **Strict critical-section rules**: Keep closures short and synchronous. `withLock` unlocks on throw without rolling back mutations made before the throw. Never `await`, block on a task, invoke arbitrary callbacks (reentrancy risk), or reacquire the same mutex inside `withLock` (non-recursive: traps or deadlocks depending on platform). `Mutex` provides no fairness guarantee.
- **No leaked aliases**: Return `Sendable` snapshots or preserve the `sending` boundary for non-Sendable state; a mutex cannot protect mutations made through external aliases.

### `Atomic` ([SE-0410](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0410-atomics.md))

Store `Atomic` in a `private let` binding and pass literal memory orderings at call sites. Always use read-modify-write operations (e.g., `wrappingAdd`) instead of separate `load` + `store`:

```swift
import Synchronization

final class EventCounter: Sendable {
    private let count = Atomic<UInt64>(0)

    func record() { _ = count.wrappingAdd(1, ordering: .relaxed) }
    var snapshot: UInt64 { count.load(ordering: .relaxed) }
}
```

- [`.relaxed`](https://developer.apple.com/documentation/synchronization/atomicupdateordering/relaxed) guarantees atomicity of that variable only — it does **not** establish happens-before ordering for other data. Never use a `.relaxed` atomic as a readiness/publication flag for another payload.
- `wrappingAdd` intentionally wraps modulo 2⁶⁴ — unsuitable for balances, capacities, or non-wrapping totals. Separate atomics do not protect multi-field invariants.

*Verification*: Verified on Xcode 27.1 / Swift 6.4 (macOS 15 & iOS 18 targets, Swift 5 & 6 modes) under 8-task concurrent contention, throw-without-rollback, and wrapping overflow; Swift 6 rejected `await` in `withLock` and `var` atomic storage.

## `Sendable`, Region Isolation & Explicit Declarations

### Checked `Sendable` Rules

- **Structs & enums**: Implicitly `Sendable` when non-public and all stored members are `Sendable` (value semantics + COW make mutable `var` safe). `public` structs/enums require explicit `: Sendable` unless `@frozen`.
- **Classes**: Checked `Sendable` requires `final`, immutable `let` stored properties of `Sendable` types only, and no superclass (or `NSObject`). Prefer composition over class inheritance. Global-actor-isolated classes (`@MainActor class`) are implicitly `Sendable`.
- **`@Sendable` closures**: Must capture immutable `Sendable` values; use capture lists (`[query]`) to snapshot mutable locals.
- **Global & static variables**: Isolate to `@MainActor`, use `static let` of a `Sendable` type, or (last resort) `nonisolated(unsafe) static private(set) var` with a documented initialization invariant.

### Region-Based Isolation & `sending`

The compiler allows a non-Sendable value to cross an isolation boundary if the originating region never accesses it afterward. Annotate parameters or return values with `sending` to enforce ownership transfer explicitly:

```swift
func publish(article: sending Article) async {
    await logger.log(article: article)
}
```

### Fixed Weak References (`weak let`, Swift 6.3 / [SE-0481](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0481-weak-let.md))

Permits optional immutable `weak let` storage, enabling checked `Sendable` conformance on holders with fixed weak delegates (the target still requires `Sendable` and an external strong owner):

```swift
protocol SelectionDelegate: AnyObject, Sendable { func didSelect() }

final class SelectionSource: Sendable {
    weak let delegate: (any SelectionDelegate)?
    init(delegate: (any SelectionDelegate)?) { self.delegate = delegate }
}
```

If reassigning the delegate is required, keep `weak var` behind actor isolation or `Mutex`. Note that `[weak x]` capture immutability (`ImmutableWeakCaptures`) is a distinct migration setting under SE-0481.

### Suppressing Inferred `Sendable` (`~Sendable`, Swift 6.4 / [SE-0518](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0518-tilde-sendable.md))

Explicitly opts a struct, enum, or class declaration out of implicit `Sendable` inference:

```swift
struct LocalToken: ~Sendable {
    let value: Int
}
```

- **Rules**: Place on the primary type declaration only (rejected in extensions and cannot combine with unconditional `Sendable`). Conditional conformances remain valid, and unlike an unavailable conformance on a base class, `~Sendable` still permits an audited subclass to conform.
- **Not a transfer ban**: Rejects `T: Sendable` constraints, but is not a generic negative constraint, actor annotation, or ban on region-based `sending` transfer. Removing an existing public `Sendable` conformance is source-breaking.

*Verification*: `weak let` and `~Sendable` verified on Xcode 27.1 / Swift 6.4 (macOS 27.0.1, Swift 5 & 6 modes); Swift 6 rejected `weak var` in checked `Sendable`, non-Sendable delegates, extension `~Sendable`, and `LocalToken` in `T: Sendable`.

### `@unchecked Sendable` Escape Hatch

Use only as a temporary bridge for manually synchronized legacy types (e.g., `NSLock`) when neither `actor` nor `Mutex` fits immediately. Always document the exact locking invariant and file a follow-up ticket to replace it.

## Memory Management, Retain Cycles & `isolated deinit`

Tasks capture references like closures. Long-lived or stored tasks are the primary source of concurrency memory leaks.

| Capture Pattern | Risk | Guidance |
|---|---|---|
| `self` stores `Task` + strong `self` capture | **Retain cycle** | Always use `[weak self]` (`while let self` / `guard let self else { return }`) and cancel on stop |
| Infinite `for await` over `AsyncSequence` + strong `self` | **Indefinite retention** | Always `[weak self]` + `guard let self else { return }`, and cancel the task on teardown |
| Unowned short-lived `Task` + strong `self` | One-way retention until task finishes | Acceptable only for bounded, fast operations (e.g., quick save) |
| `while` loop with `try? await Task.sleep(...)` | Swallows `CancellationError` | Always check `!Task.isCancelled` in the loop condition or let `try` exit the loop |

### `isolated deinit` (Swift 6.2+, iOS 18.4+ / macOS 15.4+)

Allows an actor or global-actor-isolated class to access isolated state during deallocation (such as cancelling a stored task):

```swift
@MainActor
final class NotificationObserver {
    private var task: Task<Void, Never>?

    func startObserving() {
        task = Task { [weak self] in
            for await note in NotificationCenter.default.notifications(named: .someNotification) {
                guard let self else { return }
                self.handle(note)
            }
        }
    }

    isolated deinit {
        task?.cancel()
    }
}
```

**Critical limitation**: `isolated deinit` **does not break retain cycles** — if a strong capture prevents the reference count from reaching zero, `deinit` never runs. Verify deallocation using Xcode's Memory Graph debugger, Instruments Leaks, and weak-reference unit tests (see [testing-and-concurrency.md](testing-and-concurrency.md)).

## Sources

- [The Synchronization Framework in Swift 6](https://blog.jacobstechtavern.com/p/the-synchronisation-framework)
- [Swift 6.4: What's New in Concurrency](https://www.avanderlee.com/concurrency/swift-6-4-whats-new-in-concurrency/)
