# State & Observation

**Use when**: Choosing SwiftUI property wrappers, owning or seeding `@Observable` models, debugging redundant invalidations, migrating `onChange`, or isolating `@Observable` classes under Swift 6 concurrency.
**Skip if**: You need custom `@Entry` environment/focused values or view decomposition → [environment-and-view-structure.md](environment-and-view-structure.md); focus management → [navigation-sheets-and-focus.md](navigation-sheets-and-focus.md); general actor/Sendable mechanics → [actors-and-shared-state.md](actors-and-shared-state.md); `AsyncAlgorithms` operators → [async-streams.md](async-streams.md); SwiftData `@Query`/CloudKit → [swiftdata-and-coredata.md](swiftdata-and-coredata.md).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## Property Wrapper Selection & Ownership

| Declaration | Use When | Rules |
|---|---|---|
| `@State private var` | View creates and owns value state, an `@Observable` model, or an expensive non-observable cache (e.g. `CIContext`) | Always `private`; never store changing parent inputs here |
| `@Binding var` | Child view reads and mutates parent state | Never use for read-only values; never store as plain `let x: Binding<T>` |
| `@Bindable var` | Child receives an `@Observable` instance (or reads one from `@Environment`) and needs `$model.prop` bindings | No wrapper needed if child only reads properties |
| `let` | Read-only value or `@Observable` reference passed from parent | Still works with `.onChange(of:)`; pass only fields the view reads |
| `@Environment(Model.self)` | Shared `@Observable` model injected via `.environment(model)` | Tracks only properties read during `body` |

**Legacy fallback**: Only use `ObservableObject`, `@StateObject` (owned; pass inline expression directly to `StateObject(wrappedValue:)` to preserve `@autoclosure`), `@ObservedObject` (received; never create inline; no nested tracking), and `@EnvironmentObject` when targeting pre-iOS 17 or integrating unavoidable legacy/Combine APIs—and add explicit `import Combine` (SwiftUI no longer re-exports it).

## `@State` Ownership, Construction & Xcode 27 Macro

- **Always mark `@State` `private`**: Prevents callers from passing initial values that SwiftUI subsequently ignores. Under Xcode 27's `@State` macro (back-deployed to Observation-era OSes; selected by build toolchain, not `#available`), a `private` or `fileprivate` inline default like `@State private var model = EditorDraft(title: "")` is deferred rather than reallocated on every parent reconstruction ([Apple State macro](https://developer.apple.com/documentation/swiftui/state()), [WWDC26](https://developer.apple.com/videos/play/wwdc2026/269/?time=1313)). Non-private `@State` allocates and discards a new instance on every view init. On review, recommend `private` without breaking existing callers unasked.
- **Keep window-specific UI state per scene**: Store active tab, displayed record, or navigation path in scene-root `@State` or `@SceneStorage`—not `@AppStorage`, singletons, or shared observable models—so multi-window iPad and iPhone Duo scenes navigate independently.
- **One-time `init` seeds & TN3211 diagnostics**: Expressions explicitly evaluated in `init` (`model = EditorDraft(title: title)` or `State(wrappedValue:)`) still execute on every view construction even though SwiftUI retains the first instance; use them only for cheap one-time seeds. Per [TN3211](https://developer.apple.com/documentation/technotes/tn3211-resolving-swiftui-source-incompatibilities-for-state-and-contentbuilder), distinguish two Xcode 27 `@State` macro cases:
  1. **No declaration default**: Initialize ordinary stored properties *before* assigning `@State` in `init` to resolve the use-before-initialization diagnostic.
  2. **Declaration default already present**: Never also assign that `@State` in `init`—remove the declaration default instead. Even when it compiles, the installed view reads the declaration's value and ignores the `init` assignment.
  3. **Other SDK 27 diagnostics**: *"Invalid redeclaration of synthesized property"* means another property wrapper collides with `@State` macro storage (remove or restructure composition); a missing synthesized private memberwise initializer requires declaring `init` explicitly.

```swift
struct SeededCounter: View {
    let name: String
    @State private var count: Int // Omit declaration default when seeding in init

    init(name: String, initialCount: Int) {
        self.name = name          // Assign ordinary properties first (TN3211)
        self.count = initialCount
    }

    var body: some View { Stepper("\(name): \(count)", value: $count) }
}
```

### Defer Parent-Configured Models & Handle Input Changes

When a model needs parent inputs and construction is non-trivial, keep optional `@State` and initialize it once in a guarded `.task` on the stable outer view, unwrapping into a `@Bindable` child:

```swift
@MainActor @Observable
final class EditorDraft {
    var title: String
    init(title: String) { self.title = title }
}

struct DeferredDraftEditor: View {
    let initialTitle: String
    @State private var draft: EditorDraft? = nil

    var body: some View {
        Group {
            if let draft { DraftFields(draft: draft) } else { ProgressView() }
        }
        .task { @MainActor in
            guard draft == nil else { return }
            draft = EditorDraft(title: initialTitle)
        }
    }
}

private struct DraftFields: View {
    @Bindable var draft: EditorDraft
    var body: some View { TextField("Title", text: $draft.title) }
}
```

- Attach `.task` to the stable outer container, not the temporary empty branch ([View.task](https://developer.apple.com/documentation/swiftui/view/task(name:priority:file:line:_:))). Moving a synchronous constructor into `.task` does not move it off `MainActor`; adding `await` requires explicit cancellation and stale-write handling.
- Decide explicitly what a parent input change means: keep the one-time seed to preserve local edits; reload inside the same identity via [`task(id:)`](https://developer.apple.com/documentation/swiftui/view/task(id:name:priority:file:line:_:)) (restarts cooperatively without resetting state); or replace the entire editing session and discard local edits with [`.id(sessionID)`](https://developer.apple.com/documentation/swiftui/view/id(_:)).

*Verification note*: Construction counts, double-default precedence, and deferred guards were verified on Xcode 27.1 / Swift 6.4 (macOS 27.0.1 host probe); pre-Xcode 27 toolchains may re-run inline defaults on every init.

## `@Observable` Semantics: Granularity, `Equatable`, and Mutations

### Never Put `DynamicProperty` Wrappers Inside `@Observable`

`@AppStorage`, `@SceneStorage`, and `@Query` rely on SwiftUI installing storage in a `View`:
- `@Query` fails to compile inside `@Observable` even with `@ObservationIgnored`.
- `@AppStorage` and `@SceneStorage` compile with `@ObservationIgnored` but silently fail to trigger view updates on writes.

Keep them in `View` and pass bindings down. If a `UserDefaults` key must live on a model, wrap reads/writes with `access(keyPath:)` and `withMutation(keyPath:)` (note: external writes to `UserDefaults` still will not notify views):

```swift
@MainActor @Observable
final class SettingsModel {
    var username: String {
        get {
            access(keyPath: \.username)
            return UserDefaults.standard.string(forKey: "username") ?? ""
        }
        set {
            withMutation(keyPath: \.username) {
                UserDefaults.standard.set(newValue, forKey: "username")
            }
        }
    }
}
```

### Property-Level Dependency Granularity

Observation tracks **stored property** reads, not sub-fields or individual elements:
- **Computed properties track transitively**: Reading `var currentUser: User? { users.first { $0.id == currentID } }` subscribes the view to the entire `users` array. Cache derived values in a `private(set)` stored property updated via `didSet` when updates are noisy.
- **Stored structs & collections track as a whole**: Reading `session.user.name` subscribes to all of `session.user`. Flatten frequently read fields onto the model (syncing in `didSet` if the struct must stay round-trippable) or model rows as persisted per-item `@Observable` objects.
- **Rows must not index into parent collections**: Passing `store` + `index` subscribes every row to the whole collection; pass the element or only the value fields the row reads.
- **Narrow value-type view inputs**: SwiftUI compares value inputs field-by-field; pass `avatarURL: URL` rather than an entire `User` struct when a view only renders the avatar (forwarding a field to a child counts as reading it).

### `Equatable` Whole-Property Writes vs. In-Place `_modify`

- **Whole-property assignment**: For concrete `Equatable` value types (including collections whose elements are `Equatable`), the `@Observable` macro's generated setter compares old and new values and skips notification when equal ([Swift ObservableMacro.swift](https://github.com/swiftlang/swift/blob/7d24f7c0082f614351073e8c359bcb4012083947/lib/Macros/Sources/ObservationMacros/ObservableMacro.swift#L449), [Apple migration guide](https://developer.apple.com/documentation/swiftui/migrating-from-the-observable-object-protocol-to-the-observable-macro)). Give custom structs and enums with associated values explicit `Equatable` conformance when written frequently (polling, streams, snapshots)—without excluding meaningful fields just to silence updates.
- **In-place `_modify` access**: Subscript writes (`stops[i].isComplete = true`) and `inout` helpers notify without comparing before/after (deliberately avoiding extra copy-on-write work). Do not rewrite all mutations as copy-edit-reassign; instead guard known redundant field writes before mutating:

```swift
struct DeliveryStop: Equatable { let id: Int; var isComplete: Bool }

@MainActor @Observable
final class DeliveryModel {
    private(set) var stops: [DeliveryStop] = []

    func applySnapshot(_ incoming: [DeliveryStop]) { stops = incoming } // Equatable short-circuits duplicates

    func setCompleted(_ completed: Bool, for id: Int) {
        guard let index = stops.firstIndex(where: { $0.id == id }),
              stops[index].isComplete != completed else { return }
        stops[index].isComplete = completed
    }
}
```

- **`didSet` still runs**: Skipping Observation notification does not skip writing backing storage, so `didSet` still fires on equal assignments.

*Verification note*: Confirmed across 15 [`withObservationTracking`](https://developer.apple.com/documentation/observation/withobservationtracking(_:onchange:)) cases on Xcode 27.1 / Swift 6.4 (macOS 27.0.1); accessor generation is toolchain-dependent, not OS-gated.

## Bindings & Numeric `TextField` Input

- **Always use `@Binding`, never plain `let x: Binding<T>`**: SwiftUI subscribes only to `DynamicProperty` fields. An undecorated `Binding` property misses external changes—often masked in Debug and failing in Release, especially in `UIViewRepresentable`/`NSViewRepresentable` where `updateUIView` never runs.
- **Prefer KeyPath / subscript bindings over `Binding(get:set:)`**: Closure bindings allocate on every `body` pass and defeat equality comparison. Expose a writable computed property (`$model.distanceInMiles`) for argumentless transforms (avoid marker-enum subscripts like `$model[playback: .isPlaying]`), or a labeled subscript (`$model[quantityFor: product]`) for parameterized lookups.
- **Preserve write-boundary semantics**: A binding setter intercepts every write through that binding (including equal assignments); `.onChange` observes value changes (including programmatic ones). Do not swap one for the other without checking validation/normalization effects.
- **Numeric `TextField`**: Bind directly to `Int`/`Double` with `format: .number` and pair with `.keyboardType(.numberPad)` or `.decimalPad` (the keyboard modifier alone is insufficient).

## `onChange`: Captures, Initial Delivery & Side-Effect Isolation

Use the zero- or two-parameter [`onChange(of:initial:_:)`](https://developer.apple.com/documentation/swiftui/view/onchange(of:initial:_:)) (iOS 17+); the single-parameter [`onChange(of:perform:)`](https://developer.apple.com/documentation/swiftui/view/onchange(of:perform:)) is deprecated.

- **Capture-list migration trap**: The modern overloads execute the *updated* closure after the change, so an explicit capture `[count]` sees the **new** value, not the previous one (the same holds for [`Scene.onChange`](https://developer.apple.com/documentation/swiftui/scene/onchange(of:initial:_:))). Whenever the previous value is needed, use the [two-parameter overload](https://developer.apple.com/documentation/swiftui/view/onchange(of:initial:_:)-4psgg) (`{ oldValue, newValue in }`). Never treat a captured reference object as a snapshot of its prior fields.
- **Initial delivery**: `initial: true` runs on every view appearance/recreation with `oldValue == newValue`—keep it idempotent (not a once-per-app hook). Observed values must be `Equatable`; equal assignments do not fire. Keep synchronous handlers short; creating an unstructured [`Task`](https://developer.apple.com/documentation/swift/task) neither leaves `MainActor` nor cancels with the view.
- **Isolate side-effect-only dependencies**: `.onChange(of:)` reads its value inside the enclosing view's `body`. If a dependency exists solely for a side effect inside an expensive parent, move that dependency and `.onChange` into a focused `ViewModifier` so it gets its own invalidation boundary.

*Verification note*: Legacy vs. modern capture semantics, equal-assignment suppression, and identity recreation were verified via `NSHostingView` on Xcode 27.1 / Swift 6.4 (macOS 27.0.1).

## Concurrency, Isolation & `AsyncSequence` Bridging

- **Isolate the whole class**: Mark UI-bound `@Observable` classes `@MainActor` (omit only when the target enables `MainActor` default isolation). Avoid mixing per-property `@MainActor` annotations inside a non-isolated class.
- **Choosing an isolation strategy**:
  - UI model → `@MainActor @Observable final class`
  - Background model → `@globalActor` on the class; read across boundaries with `await`
  - Mixed heavy compute → `@MainActor` model offloading work to a dedicated `actor` or a `nonisolated` `@concurrent` async method (reserve `Task.detached` only when you must escape inherited isolation)
  - High-contention accumulator → private internal `actor` serializing writes, publishing snapshots to `@MainActor` properties
- **Crossing isolation boundaries**: `@Observable` alone is not `Sendable`, whereas a global-actor-isolated class (`@MainActor`) is implicitly `Sendable` ([SE-0316](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0316-global-actors.md#using-global-actors-on-a-type)). Either read its properties via `await` from another actor or extract a `Sendable` value snapshot. Do not silence warnings with `@unchecked Sendable`.
- **Bridging `@Observable` to `AsyncSequence`**: On iOS 26+ / macOS 26+ / Swift 6.2+, use [`Observations`](https://developer.apple.com/documentation/observation/observations), which batches synchronous mutations transactionally until the next `await` (not back-ported):

```swift
@MainActor @Observable
final class SearchModel {
    var query = ""
    private(set) var results: [Item] = []

    func observeQuery() async {
        let changes = Observations { self.query }
        for await text in changes.debounce(for: .milliseconds(300)) { // AsyncAlgorithms
            guard !Task.isCancelled else { return }
            results = text.isEmpty ? [] : (try? await api.search(text)) ?? []
        }
    }
}
```

  *Pre-iOS 26 fallback*: Re-register `withObservationTracking` inside an `AsyncStream` (dispatching `continuation.yield` on `MainActor` and finishing the continuation on teardown). See [async-streams.md](async-streams.md) for `AsyncAlgorithms` operators.

### Common Swift 6 `@Observable` Diagnostics

| Diagnostic | Cause | Fix |
|---|---|---|
| `Main actor-isolated property 'x' can not be accessed from a nonisolated context` | Reading `@MainActor` property without crossing isolation | Use `await` or isolate caller to `@MainActor` |
| `Capture of non-Sendable type 'Model' in a '@Sendable' closure` | Unisolated `@Observable` captured in `Task` / task group | Isolate the class to `@MainActor` or a custom `@globalActor` |
| `Actor-isolated property 'x' can not be mutated from a Sendable closure` | Mutating inside `Task.detached` | Perform mutation via an `await` call on the owning actor |
| `Sending value of non-Sendable type 'Model' risks causing data races` | Passing unisolated `@Observable` across actors | Pass a `Sendable` value snapshot or isolate the class |

## Sources

- https://nilcoalescing.com/blog/InitializingObservableClassesWithinTheSwiftUIHierarchy/
- https://nilcoalescing.com/blog/InitializingObservableClassesWithTheStateMacroInXcode27/
- https://nilcoalescing.com/blog/EquatablePropertiesInObservableClasses/
- https://nilcoalescing.com/blog/OverviewOfonChangeInSwiftUI/
