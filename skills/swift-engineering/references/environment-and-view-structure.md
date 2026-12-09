# Environment, View Structure & Custom Containers

**Use when**: Defining custom `@Entry` environment/focused values, decomposing views for invalidation boundaries, resolving Xcode 27 `@ContentBuilder` diagnostics, avoiding conditional modifier traps, or building custom `@ViewBuilder` containers (`SubviewsCollection`, `SectionCollection`, `ContainerValues`).
**Skip if**: You need `@State`/`@Observable` ownership or `onChange` → [state-and-observation.md](state-and-observation.md); list/row identity or scroll effects → [lists-scroll-and-drag.md](lists-scroll-and-drag.md); `@Animatable` or rendering → [animations-and-rendering.md](animations-and-rendering.md); custom `Layout` protocol (`LayoutValueKey`) → [layout-geometry-and-margins.md](layout-geometry-and-margins.md); Instruments profiling → [performance-and-profiling.md](performance-and-profiling.md).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## Environment & Focused Values

- **Scope reads narrowly**: Declare `@Environment` in the smallest view that uses it so upstream changes do not invalidate a broad parent.
- **Share `@Observable` by type**: Inject via `.environment(appState)` and read via `@Environment(AppState.self)`; Observation tracks only properties read during `body`. Create `@Bindable var state = appState` locally when controls need bindings. *(Pre-iOS 17 legacy: `@EnvironmentObject` + `.environmentObject(_:)`.)*
- **Prefer `@Entry` over manual keys**: Use [`@Entry`](https://developer.apple.com/documentation/swiftui/entry()) for custom `EnvironmentValues`, `FocusedValues`, `Transaction`, and `ContainerValues` (back-deploys via Xcode 16+). Focused-value entries must be optional with an implicit `nil` default. On review, flag legacy manual `EnvironmentKey`/`FocusedValueKey` as informational without rewriting unprompted.

```swift
extension EnvironmentValues {
    @Entry var accentTheme: Theme = .default
    @Entry var editingSession: EditingSession? // Prefer nil over sentinel instances
}

extension FocusedValues {
    @Entry var selectedDocument: Document?
}
```

- **Never store closures in custom keys**: SwiftUI cannot compare closures, so every environment propagation invalidates every reader (Xcode 27 warns: *"Storing a closure in '@Entry var ...' may invalidate dependents on every update"*). Wrapping a closure inside a struct does not fix comparison. Framework actions (`\.dismiss`, `\.openURL`, `\.refresh`) are exempt. Replace custom closures with a value struct implementing `callAsFunction`, a protocol + concrete handler, or a shared `@Observable` model.
- **Keep `@Entry` defaults stable across reads**: Default expressions re-evaluate on every fallback read. Inline `Model()`, `Date()`, `UUID()`, or structs allocating fresh references create a new value every time and invalidate fallback readers on unrelated environment writes (Xcode 27 diagnoses class-typed defaults, but misses changing value types like `.now` or `UUID()`). `Equatable` does not stabilize an allocating expression. Fix with an optional `nil` default or a `private static let`:

```swift
extension EnvironmentValues {
    @Entry var model = defaultModel
    private static let defaultModel = Model()
}
```

  Literals, parameterless enum cases, `nil`, and deterministic value structs are already stable—leave them alone. A manual `EnvironmentKey` `static let defaultValue` is stable, whereas `static var defaultValue: T { Model() }` repeats the same bug. Note whether an unstable default is *live* (readers currently fall back) or *latent* (currently shadowed by `.environment`, still worth guarding).
- **Avoid high-frequency environment writes**: Every environment write walks the descendant tree. Never inject scroll offsets, drag coordinates, geometry, timer ticks, or animation progress into custom keys. Use `scrollTransition`/`visualEffect` for visual effects, or expose a coarsened stored property (e.g., `private(set) var isWide = false` updated in `didSet`) on an `@Observable` model. For per-row visibility, persist per-item `@Observable` instances rather than a shared `Set` of visible IDs (reading the `Set` still subscribes every row).
- **Remove unused reads**: Unused key-path declarations (`@Environment(\.theme)`, `@FocusedValue(\.doc)`) still subscribe the view to updates. Type-based `@Environment(Model.self)` incurs no live dependency if no property is read, but dead declarations should still be pruned. `@FocusedValue` obeys the exact same comparison, closure, default, and unused-read rules as `@Environment`.

## View Decomposition, `init`/`body` Hygiene & SDK 27 `@ContentBuilder`

### Extract Real `View` Structs, Not Computed Properties

A `View` struct is SwiftUI's unit of invalidation. Computed properties and `@ViewBuilder` methods are inlined into the parent's `body` and share its invalidation boundary—they reorganize code without skipping work.
- **Use a dedicated `View` struct** for distinct screen sections (e.g., `ProductHeader`, `ProductGallery`, `ProductDescription`, `ProductReviews`), views owning state/environment, and per-item `ForEach` rows—passing narrow inputs so SwiftUI skips unchanged subtrees.
- **Use a small private method or computed property** only for tiny leaf fragments reused within the same `body` with no independent invalidation story.
- `@ViewBuilder` is only required when branching between different concrete return types; skip it if every branch returns the same type.
- **Store built views, not escaping closures, in containers**: `let content: () -> Content` cannot be compared, forcing re-renders on every parent update. Prefer `@ViewBuilder let content: Content` (or `@ContentBuilder let content: Content` on Xcode 27+).

### Keep `init` and `body` Cheap

- **`init` runs on every parent `body` pass**: Treat `init` as a constant-time copy of stored inputs. Never decode JSON, instantiate `DateFormatter`, filter collections, or touch disk in `init`. Prepare derived data in the model or `.task`, and format lazily with `Text(date, format: .dateTime.day().month().year())`.
- **Keep `body` side-effect- and allocation-free**: Pre-filter/sort collections outside `body`; use `LazyVStack`/`LazyHStack`/`LazyVGrid`/`LazyHGrid` inside `ScrollView` for large collections.
- **Drop single-child `Group`**: `Group { Text(status) }` adds an extra wrapper type-checked across every chained modifier for zero visual effect. Keep `Group` only for multiple siblings, `ForEach`, or conditional branches (inside `List` rows, use `VStack` instead—see [lists-scroll-and-drag.md](lists-scroll-and-drag.md)).
- **Avoid `AnyView`**: Type erasure destroys structural identity and optimization; use generics, `@ViewBuilder`, or extracted structs.
- **Use `Equatable` views selectively**: Do not conform views to `Equatable` as a blanket rule; reserve it for small, well-defined inputs where custom comparison avoids measurable redundant work.

### SDK 27 `@ContentBuilder` Compatibility

Xcode 27 unifies many SwiftUI result builders under `@ContentBuilder` (no minimum OS; `@ViewBuilder` remains valid—do not churn working code). Because block contents are no longer constrained to `View`, resolve new compiler ambiguities with the matching narrow fix:

| Diagnostic / Symptom | Narrow Fix |
|---|---|
| Ambiguous `ShapeStyle.opacity` or `blendMode` passed to `overlay`/`background` | Switch to trailing builder closure: `.overlay { Color.blue.opacity(0.3).blendMode(.overlay) }` |
| Shadowed SwiftUI symbol | Fully qualify, e.g. `SwiftUI.Color.clear` |
| Concrete `TupleView` mismatch | Prefer `some View`; SDK 27 builders yield `TupleContent` (construct `TupleView((...))` explicitly only when back-deploying an unavoidable concrete constraint below OS 27) |
| Ambiguous empty nested builder (incl. empty `#if` or indirect MapKit dependency without member-import visibility) | Insert `EmptyContent()` or `EmptyView()` |
| Type-checker timeout on deeply branching Charts (10+ branches) when back-deploying | Extract branches into an `@ChartContentBuilder` helper |

### Practical View Composition Patterns

- **`overlay`/`background` vs `ZStack`**: Prefer `overlay`/`background` for decorations anchored to a primary view (children inherit the parent's proposed size); use `ZStack` when layered peers jointly determine layout size or reserve space.
- **`.compositingGroup()` before `.clipShape()`**: When clipping layered `.overlay`/`.background` views to rounded shapes, insert `.compositingGroup()` first so layers composite into one buffer and antialias once—eliminating colored corner fringes.
- **Reusable styling**: Extract repeated modifier stacks into `ViewModifier` + `View` extension; use `ButtonStyle` (or `PrimitiveButtonStyle` for custom gestures) and expose styles via static member lookup (`extension ButtonStyle where Self == PrimaryButtonStyle { static var primary: Self { .init() } }`).
- **Component choices**: Prefer `TextField(..., axis: .vertical)` with `.lineLimit(5...)` over `TextEditor` when placeholder text or inline growth is needed; bind `TabView(selection:)` to an enum rather than `Int`/`String`; use `ImageRenderer` over `UIGraphicsImageRenderer`; use `.redacted(reason: .placeholder)` with `.unredacted()` for skeleton states.
- **`UIViewRepresentable` / `NSViewRepresentable`**: The struct recreates on every redraw (keep `init` cheap); `makeUIView` runs once; `updateUIView` runs on every state sync; use `Coordinator` for delegates.
- **Debugging & type-checker timeouts**: Use `let _ = Self._printChanges()` or `Self._logChanges()` temporarily to inspect invalidation causes (see [performance-and-profiling.md](performance-and-profiling.md)). On *"unable to type-check this expression in reasonable time"*, extract subviews and split long modifier chains.

## Conditional Modifiers & Structural Identity

Never write a conditional `View.if(_:transform:)` helper: switching between `transform(self)` and `self` produces `_ConditionalContent`, destroying structural identity, resetting state, and breaking animations whenever the condition flips. Report existing `.if` helpers as focused identity risks without silently rewriting them during unrelated work.

- **Vary modifier values in place** when both states describe the same view:

```swift
DetailsView()
    .foregroundStyle(isActive ? AnyShapeStyle(.primary) : AnyShapeStyle(.tint))
    .opacity(isVisible ? 1 : 0)
```

- **Use `AnyShapeStyle` only when style types fail to unify** in a ternary (value-type erasure without `AnyView`'s identity penalty). Note that `.opacity(0)` keeps the view in layout, hit testing, and accessibility; use `if` when hidden content must be removed from layout or accessibility.

## Custom Containers (`SubviewsCollection`, `SectionCollection`, `ContainerValues`)

Requires iOS 18 / macOS 15+. For child metadata in a custom `Layout` implementation, use `LayoutValueKey` instead of `ContainerValues` (see [layout-geometry-and-margins.md](layout-geometry-and-margins.md)).

| API | Exposes | Preserves `Section`? | Choose When |
|---|---|---|---|
| [`ForEach(subviews:content:)`](https://developer.apple.com/documentation/swiftui/foreach/init(subviews:content:)) | Single [`Subview`](https://developer.apple.com/documentation/swiftui/subview) | No (flattens) | Per-child wrapping independent of count or neighbors |
| [`Group(subviews:transform:)`](https://developer.apple.com/documentation/swiftui/group/init(subviews:transform:)) | [`SubviewsCollection`](https://developer.apple.com/documentation/swiftui/subviewscollection) | No (flattens) | Layout depends on count, slicing, offsets, or first/last |
| [`ForEach(sections:content:)`](https://developer.apple.com/documentation/swiftui/foreach/init(sections:content:)) / [`Group(sections:transform:)`](https://developer.apple.com/documentation/swiftui/group/init(sections:transform:)) | [`SectionConfiguration`](https://developer.apple.com/documentation/swiftui/sectionconfiguration) / [`SectionCollection`](https://developer.apple.com/documentation/swiftui/sectioncollection) | Yes (`header`, `content`, `footer`) | Callers may group items in `Section` views |

### Key Structural & Propagation Boundaries

- **Subview APIs flatten `Section`**: Passing a `Section` into `ForEach(subviews:)` or `Group(subviews:)` drops section boundaries and emits header, body, and footer as sibling subviews.
- **Empty inputs & section headers/footers**: Although `SectionCollection` docs state a minimum of one section, `EmptyView()` yielded `0` sections on macOS 27.2—handle empty collections safely. `section.header`, `content`, and `footer` are collections, not single views: wrap multi-view headers in `HStack` for horizontal layout, and guard wrappers with `if !section.header.isEmpty` (an unguarded `HStack { section.header }.padding(...)` inserts phantom spacing).
- **Indexing & OS 26 trap**: Both collections are lazy; avoid quadratic per-row prefix scans. `ForEach(subviews.enumerated(), id: \.element.id)` requires **iOS 26 / macOS 26+** (`EnumeratedSequence` gained `RandomAccessCollection` in OS 26). On iOS 18–25 / macOS 15 targets, use `ForEach(subviews)` directly or map into `(subview, metadata)` pairs keyed by `\.subview.id` in one linear pass (never `subviews.indices` for dynamic children).
- **`ContainerValues` nearest-container rule**: Declare custom keys with `@Entry` on [`ContainerValues`](https://developer.apple.com/documentation/swiftui/containervalues), write via [`containerValue(_:_:)`](https://developer.apple.com/documentation/swiftui/view/containervalue(_:_:)), and inspect tags via `containerValues.tag(for:)` / `hasTag(_:)`. Unlike `PreferenceKey`, container values propagate only to the nearest container: they pass through `Group`, `ForEach`, `Section` (inner child overrides section), and layout-free custom `View` structs, but **stop at concrete layout containers (`VStack`, `HStack`, `ZStack`)—even single-child ones**.
- **`Subview` proxy limits**: Caller modifiers take precedence over modifiers attached to `subview`. On macOS 27.2, `.environment(...)` attached to a `Subview` proxy did **not** reach a direct custom `View` child (only descendants nested inside a `VStack`). Set container-wide environment values and control styles outside `Group(subviews:)` / `ForEach(sections:)`.

```swift
extension ContainerValues {
    @Entry var isStepNote = false
}

struct SectionedStepList<Content: View>: View {
    @ViewBuilder var content: Content

    var body: some View {
        VStack(alignment: .leading, spacing: 24) {
            ForEach(sections: content) { section in
                let rows = Self.numberedRows(for: section.content)
                VStack(alignment: .leading, spacing: 12) {
                    if !section.header.isEmpty {
                        HStack { section.header }.font(.headline)
                    }
                    VStack(alignment: .leading, spacing: 8) {
                        ForEach(rows, id: \.subview.id) { row in
                            HStack(alignment: .firstTextBaseline, spacing: 8) {
                                if let n = row.stepNumber {
                                    Text("\(n).").monospacedDigit().foregroundStyle(.secondary)
                                } else {
                                    Image(systemName: "info.circle")
                                        .foregroundStyle(.secondary)
                                        .accessibilityHidden(true)
                                }
                                row.subview
                                    .font(row.stepNumber == nil ? .callout : nil)
                                    .foregroundStyle(row.stepNumber == nil ? .secondary : .primary)
                            }
                        }
                    }
                }
            }
        }
    }

    private static func numberedRows(for subviews: SubviewsCollection) -> [(subview: Subview, stepNumber: Int?)] {
        var next = 0
        return subviews.map { subview in
            if subview.containerValues.isStepNote { return (subview, nil) }
            next += 1
            return (subview, next)
        }
    }
}
```

*Verification note*: Flattening, `0`-section `EmptyView`, `VStack` propagation stop, `Subview` `.environment` boundary, phantom header height, and OS 26 `enumerated()` gating were verified on Xcode 27.2 / Swift 6.4.2 (macOS 27.2 `NSHostingView`/`ImageRenderer` probes; iOS runtime and lazy virtualization not exercised locally).

## Sources

- [Custom container views in SwiftUI](https://nilcoalescing.com/blog/CustomContainerViewsInSwiftUI) (2026-11-24)
