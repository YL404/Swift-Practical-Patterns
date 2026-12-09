# SwiftUI and Concurrency Performance

**Use when**: Diagnosing or preventing SwiftUI update storms, slow lists, main-thread hangs, actor contention, or unnecessary suspension hops—or deciding whether deep structural narrowing is warranted.
**Skip if**: You are recording or parsing an Instruments `.trace` file ([instruments-trace-workflow.md](instruments-trace-workflow.md)), fixing compiler isolation/Sendable errors ([concurrency-core.md](concurrency-core.md), [actors-and-shared-state.md](actors-and-shared-state.md)), or designing general state/view architecture ([state-and-observation.md](state-and-observation.md), [environment-and-view-structure.md](environment-and-view-structure.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## Baseline SwiftUI Performance Rules

Apply these rules in routine development and code reviews:

### View Identity, Branching & Builders

- **Keep conditional values inside modifiers**: Prefer `.opacity(isUnavailable ? 0.4 : 1)` over `if`/`else` view branches, which emit `_ConditionalContent`, reset structural identity/state, and break animations. Never introduce a `View.if()` modifier helper; flag existing ones with this explanation, but leave removal to a requested refactor.
- **Mixed-type style ternaries**: Wrap mismatched `ShapeStyle` branches in `AnyShapeStyle` (e.g., `.background(isHighlighted ? AnyShapeStyle(.thinMaterial) : AnyShapeStyle(.clear))`) instead of branching the view. Unlike `AnyView`, `AnyShapeStyle` is not a performance concern.
- **Avoid `AnyView`**: Use generics, `Group`, extracted `View` structs, or builder parameters.
- **Store built views, not escaping closures**: Use `@ContentBuilder let content: Content` (Xcode 27+, no minimum iOS; `@ViewBuilder` on earlier toolchains—existing `@ViewBuilder` is not a finding) instead of storing `let content: () -> Content`.

```swift
// Preferred: stores built view value; synthesized init invokes the builder once
struct CardView<Content: View>: View {
    @ContentBuilder let content: Content

    var body: some View {
        VStack(alignment: .leading) { content }
            .padding()
            .background(.ultraThinMaterial, in: .rect(cornerRadius: 8))
    }
}
```

### Lean `init()`, Pure `body` & Value Updates

- **Keep `init()` and `body` cheap**: Move async or heavy work out of `init()` into `.task()` (auto-cancelled on disappearance; prefer over `.onAppear()`). Move sorting, filtering, and heavy computation out of `body` and out of inline `List`/`ForEach` initializers.
- **Format with `FormatStyle`, not `DateFormatter` in `body`**: Prefer `Text(date, format: .dateTime.day().month().year())` or `Text(amount, format: .currency(code: "USD"))`. Only use a `static let` formatter if a legacy `Formatter` is strictly required; never allocate formatters in `body`.
- **Guard redundant state writes & hot paths**: Check equality or threshold crossings before assigning state in scroll, gesture, or publisher callbacks. Compute cheap derived values instead of duplicating them in `@State` (cache derived collections in `@State` only when you own explicit invalidation).
- **Off-main-thread `Sendable` closures** (WWDC25 Session 266): SwiftUI may execute `Shape.path(in:)`, `visualEffect`, `Layout` methods, and `onGeometryChange` transforms off the main thread. Capture needed values explicitly instead of accessing `@MainActor` properties directly:

```swift
// Good: capture value explicitly for off-main Sendable execution
.visualEffect { [pulse] content, _ in
    content.blur(radius: pulse ? 5 : 0)
}
```

### Lists, Scrolling & Frequent Measurements

- **Lazy containers**: Use `LazyVStack` / `LazyHStack` for large datasets inside `ScrollView`. On **iOS 26+**, nested scroll views containing lazy stacks automatically defer loading children until near appearance (WWDC25 Session 256). For opaque, static, solid scroll backgrounds, set `.scrollContentBackground(.visible)`.
- **Pass row elements directly**: Pass `BookmarkRow(bookmark: bookmark)`—not `(store, index)` or `(store, id)`, which creates a dependency on the whole collection. If rows own separate `@Observable` models, create and retain them once in the parent, never inside `body` or a `ForEach` closure.
- **Constant view shape per `ForEach` element**: In `List` and lazy containers, every `ForEach` element must yield the same number and kind of top-level views (normally one). A bare `if`, `if`/`else`, or `switch` at the top of a row forces SwiftUI to evaluate every row's body on updates (`O(N)`). Wrap conditional row content in a container like `VStack` (`Group` does not count), and filter collections before `ForEach`. Diagnose affected instances with launch argument `-LogForEachSlowPath YES`.
- **Keep rapid measurements out of `@Environment`**: Scroll offsets, geometry, drag coordinates, animation progress, and timer ticks in `@Environment` make SwiftUI inspect the entire descendant subtree on every tick. Store them in an `@Observable` object and expose separately stored coarsened properties (e.g., `hasReachedEnd`); converting a raw measurement to a `Bool` inside `body` still subscribes the view to every raw tick. Prefer `scrollTransition()` / `visualEffect()` for scroll-driven visual effects without re-running `body`.
- **Remove unread key-path environment/focus wrappers**: Unused key-path `@Environment(\.foo)` and `@FocusedValue` declarations still subscribe the view even if never read in `body`. (Unused type-based `@Environment(Store.self)` has no runtime overhead but should still be cleaned up.)
- **Remote image caching (iOS 27)**: `AsyncImage` honors HTTP caching headers automatically on iOS 27 (including for apps with older deployment targets). Do not add a custom image cache or third-party dependency solely for HTTP caching; on iOS 27+ targets, use `AsyncImage(request:)` or `.asyncImageURLSession(_:)` when custom caching policy is needed.
- **Debug unexpected invalidations**: Place `Self._logChanges()` (logs to `com.apple.SwiftUI` / `"Changed Body Properties"`) or `Self._printChanges()` inside `#if DEBUG` in `body`; `@self` means view value changed, `@identity` means persistent identity was recycled.

## Deep Structural Narrowing (Opt-In Only)

> **Boundary**: Apply the techniques in this section **only during an explicitly requested deep performance review or when profiling/tracing has diagnosed excessive view updates or a hot-path bottleneck**. They increase code complexity and do not belong in routine reviews.
>
> Reading multiple properties from one `@Observable` object is **not** by itself a reason to split a view or model—Observation already tracks each stored property individually.

- **Struct field slicing (≤3 vs ≥4 rule)**: When a view needs 1–3 fields of a value struct, pass those fields individually (`TrackTitle(title: track.title)`) so unrelated struct mutations don't invalidate the view. When it needs 4+ fields, pass the whole struct. (Does not apply to `@Observable` objects.)
- **Avoid passing giant structs down deep trees**: Nested collections or dozens of fields make whole-value diffing costly on every parent update. Pass a smaller input struct or the owning `@Observable`; do **not** turn a value struct into a class solely to dodge diffing.
- **Split hot fields out of observed structs**: Because a stored struct on an `@Observable` object is one dependency, reading `player.track.title` also updates when `player.track.playCount` changes. Move the hot field into its own stored property on the `@Observable` object.
- **Cache expensive computed observable properties sparingly**: A computed getter subscribes readers to every stored property it touches. For a measured bottleneck, store the derived value and update it from `didSet` on every input—maintain every write path rigorously to prevent stale UI.
- **Extract sub-observables or per-row `@Observable` models**: Only when many independent views still update excessively (e.g., list rows reading `model.favorites.contains(item)`—WWDC25 Session 306), extract the hot slice into a smaller `@Observable` or retain one `@Observable` per row (also useful for per-row scroll visibility). Avoid wholesale conversion of value models:

```swift
// Opt-in hot-path fix: each row observes only its own state holder
@Observable
final class LandmarkRowState { var isFavorite = false }

struct LandmarkRow: View {
    let landmark: Landmark
    let rowState: LandmarkRowState // Created once and retained by parent

    var body: some View {
        HStack {
            Text(landmark.name)
            if rowState.isFavorite { Image(systemName: "heart.fill") }
        }
    }
}
```

- **Isolate `onChange`-only reads**: If an expensive `body` reads a property solely to pass it to `.onChange(of:)`, move both the observation and `.onChange` into a tiny `ViewModifier` so changes don't re-evaluate the expensive `body`.
- **`Equatable` views & POD wrappers**: For verified expensive bodies, conform the view to `Equatable` and apply `.equatable()` (remember to update `==` whenever dependencies change), or wrap a stateful non-POD view in a Plain Old Data (`let`-only, no property wrappers) parent struct so SwiftUI can fast-diff via `memcmp`.

```swift
// POD outer wrapper uses memcmp diffing; inner stateful view only diffs when `value` changes
struct ExpensiveView: View {
    let value: Int
    var body: some View { ExpensiveViewInternal(value: value) }
}
```

## Swift Concurrency Performance & Profiling

Measure first and escalate strictly along `Synchronous → Asynchronous → Parallel`—move right only when at least two conditions hold: blocks main actor visibly (>16 ms), scales with input size `N`, involves I/O, benefits from batching, or runs frequently.

### Profiling with Instruments (Swift Concurrency Template)

Profile (`Cmd+I` → **Swift Concurrency**) on **real hardware** (simulators hide scheduling/thermal behavior). Name tasks (`Task(name: "Image \(i)")`) to make traces readable. Inspect:

- **Main Thread**: Hangs or blocked stretches >16 ms.
- **Swift Actors**: Queue size stuck at 1 under load indicates serialization bottleneck / actor contention.
- **Swift Tasks**: Task states (Creating, Running, Suspended, Ending), excessive suspension counts, or task explosions (1000+ trivial tasks).

### Eliminating Contention & Unnecessary Suspensions

1. **Remove unnecessary actors for stateless CPU work**: Funneling independent heavy computation through an `actor` serializes execution (queue size 1). Use `@concurrent` static/free functions so work runs in parallel.
2. **Keep non-suspending helpers synchronous**: Don't mark pure transformations `async`.
3. **Shrink suspension surface area**: Finish actor state mutations *before* calling `await` to avoid reentrancy bugs and redundant executor hops. Use `nonisolated(nonsending)` when an `async` helper should inherit the caller's isolation without hopping executors.
4. **Use synchronous cancellation checks**: Check `Task.isCancelled` (or `try Task.checkCancellation()`, both synchronous) inside loops rather than adding unnecessary `await` hops.
5. **Match unstructured `Task` entry isolation to its synchronous prefix**: Inspect what runs *before the first `await`*.
   - Prefix mutates `@MainActor` state → keep inherited `@MainActor` (`Task { ... }`; trivial non-main lines like `print` ride along).
   - Prefix needs no `@MainActor` (empty, logging-only, or delayed retry `Task.sleep`) → start off-main with `Task { @concurrent in ... }` and hop to `MainActor.run` only for the UI write:

```swift
// Good: sleep off-main, hop to MainActor only for UI state mutation
retryTask = Task { @concurrent [weak self] in
    do { try await Task.sleep(for: .milliseconds(100)) }
    catch is CancellationError { return }
    guard let self else { return }
    await MainActor.run {
        self.retryTask = nil
        self.refreshTargetWindow()
    }
}
```

6. **Batch awaits and bound parallelism**: Replace sequential `await` loops across actor boundaries with `async let` or `withTaskGroup`. Never spawn thousands of tasks for trivial work—batch items to avoid scheduling, memory, thermal, and battery overhead.
7. **Smoothness beats raw throughput**: 100 ms off-main with incremental progress feels faster and smoother than an 80 ms main-thread frame drop.

## Sources

- WWDC25 Sessions: [256 (What's new in SwiftUI)](https://developer.apple.com/videos/play/wwdc2025/256/), [266 (Explore concurrency in SwiftUI)](https://developer.apple.com/videos/play/wwdc2025/266/), [306 (Optimize SwiftUI performance with Instruments)](https://developer.apple.com/videos/play/wwdc2025/306/)
