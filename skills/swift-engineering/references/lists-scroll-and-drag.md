# Lists, Scrolling, Selection & Reordering

**Use when**: Building `List`, `Table`, `ForEach`, or `ScrollView` screens; fixing slow list updates or row identity bugs; styling selected rows; implementing programmatic scrolling or scroll-driven effects; or adding iOS 27 reordering, drag selection, and swipe actions outside `List`.
**Skip if**: You need `@Observable` granularity or `@State` ownership → [state-and-observation.md](state-and-observation.md); custom `SubviewsCollection` containers → [environment-and-view-structure.md](environment-and-view-structure.md); `containerRelativeFrame` or layout margins → [layout-geometry-and-margins.md](layout-geometry-and-margins.md); Instruments profiling → [performance-and-profiling.md](performance-and-profiling.md).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## Collection Identity, Unary Rows & Performance

These identity rules apply to `ForEach`, collection-driven `List` (including selection overloads), `Table`, `OutlineGroup`, `Picker`, and `DisclosureGroup`:

- **Stable, unique, immutable, cheap IDs**: Prefer `Identifiable` with a persisted `UUID`, integer, or server key. Never use `.indices` or `enumerated()` keyed by `\.offset` for mutable collections (inserts/reorders reset row state and crash or break animations). Never derive `id` from an editable field (editing replaces the row and drops focus/selection). Never synthesize `UUID()` inline inside `body` (`items.map { Item($0) }`). Avoid `id: \.self` on large structs (hashing walks every field). Classes conforming to `Identifiable` default to `ObjectIdentifier`, which can recycle after deallocation. Do not force `Identifiable` onto a type with no intrinsic identity—use an explicit `id:` key path.
- **`.enumerated()` rule**: `ForEach(items.enumerated(), id: \.element.id)` compiles directly on **iOS 26 / macOS 26+** (`EnumeratedSequence` gained `RandomAccessCollection` in OS 26). On pre-OS 26 deployment targets, wrap with `Array(items.enumerated())`.
- **Keep lazy-container rows unary**: In `List` and lazy containers, every `ForEach` element must emit the **same count and kind of top-level views** (normally one). A bare top-level `if`, `if`/`else`, `switch`, or `AnyView` prevents SwiftUI from templating row IDs from element IDs alone, forcing it to evaluate every row's `body` up front (`O(N)`). Wrap branching content in a single-root container (`VStack`, `HStack`, `ZStack`)—`Group` is a passthrough and does **not** make a row unary. Filter omitted elements *before* `ForEach` rather than emitting zero-view rows. Launch with `-LogForEachSlowPath YES` to detect non-constant row builders.
- **Row data flow & laziness**: Pass each row its element (or only the fields it reads), never the parent store plus an index/ID (which subscribes every row to the whole collection). Persist per-row `@Observable` models once instead of instantiating them inside `ForEach`/`body`. Pre-filter/sort collections outside `body`, and use `LazyVStack`/`LazyHStack` for large datasets inside `ScrollView`.

## `List`, `Table` & Selection Appearance

### `List` Styling & Empty States

- **Custom background**: Pair `.scrollContentBackground(.hidden)` with `.background(...)` (without `.scrollContentBackground(.hidden)`, custom backgrounds are invisible on `List`). Conversely, for a `ScrollView` with a static, opaque solid background, prefer `.scrollContentBackground(.visible)` for scroll-edge rendering efficiency.
- **Row customization & states**: Use `.listStyle(.plain)`, `.listRowInsets(...)`, `.listRowSeparator(.hidden)`, `.environment(\.defaultMinListRowHeight, 1)`, `.refreshable { await load() }`, and `ContentUnavailableView` / `ContentUnavailableView.search(text:)` overlaid for empty states.

### `Table` (iOS 16+ / macOS 13+)

- Requires `Identifiable` rows; bind `selection:` to `ID?` (single) or `Set<ID>` (multi).
- **Sorting**: Bind `sortOrder: $sortOrder` (`[KeyPathComparator]`) and **re-sort the data in `.onChange(of: sortOrder)`**—`Table` does not sort its collection automatically.
- **Compact adaptation**: On iPhone and iPad Slide Over (compact width), only column 1 renders and headers hide. Read `@Environment(\.horizontalSizeClass)` and combine secondary fields inside the first `TableColumn`.
- Use `Table(of:columns:rows:)` for static rows and `TableColumnForEach` (iOS 17.4+ / macOS 14.4+) for runtime-determined columns.

### Selection Foregrounds & Custom Row Backgrounds

Resolve [`backgroundProminence`](https://developer.apple.com/documentation/swiftui/environmentvalues/backgroundprominence) (iOS 17+ / macOS 14+) inside the row or via `ShapeStyle.resolve(in:)` so custom icons adapt when selected without invalidating the enclosing list. Keep the selected ID(s) as the source of truth—prominence is a styling input, not a selection Boolean.

- Inside native `List`/`Table`, rely on the built-in selection fill and prominence first.
- In custom selectable containers, apply [`.selection`](https://developer.apple.com/documentation/swiftui/shapestyle/selection) on selected items: on macOS/iPadOS it automatically adapts to key window and nearest focusable element; on iPhone it uses the accent color and supplies `.increased` prominence to foreground content.
- With a fully custom background fill, explicitly set `.environment(\.backgroundProminence, .increased)` or `.standard` on the foreground subtree to match what you drew.

```swift
struct SelectionRow: View {
    let title: String
    let isSelected: Bool

    var body: some View {
        HStack {
            Image(systemName: "bookmark.fill").foregroundStyle(BookmarkStyle())
            Text(title)
            Spacer()
        }
        .padding(8)
        .background(isSelected ? AnyShapeStyle(.selection) : AnyShapeStyle(.clear), in: .rect(cornerRadius: 6))
    }
}

private struct BookmarkStyle: ShapeStyle {
    func resolve(in environment: EnvironmentValues) -> some ShapeStyle {
        environment.backgroundProminence == .increased ? AnyShapeStyle(.secondary) : AnyShapeStyle(.orange)
    }
}
```

*Verification note*: Typechecked for iOS 17+ / macOS 14+ on Xcode 27.1 / Swift 6.4; focus transfer, inactive-window appearance, and contrast must be verified at runtime.

## Scroll Anchors, Position & Programmatic Scrolling

- **Separate default placement from scroll commands**: [`defaultScrollAnchor(_:)`](https://developer.apple.com/documentation/swiftui/view/defaultscrollanchor(_:)) affects both initial placement and size changes. On iOS 18+ / macOS 15+, split roles with [`defaultScrollAnchor(_:for:)`](https://developer.apple.com/documentation/swiftui/view/defaultscrollanchor(_:for:)) (`.initialOffset`, `.sizeChanges`, `.alignment`)—e.g. `.defaultScrollAnchor(.bottom)` followed by `.defaultScrollAnchor(.center, for: .alignment)` starts long content at the bottom while centering short content. Do not reset bindings in `onAppear` just to establish default placement.
- **Typed `ScrollPosition` (iOS 18+)**: Initialize [`ScrollPosition(idType:)`](https://developer.apple.com/documentation/swiftui/scrollposition) with the concrete target ID type, mark the repeating layout with `.scrollTargetLayout()`, and bind via [`.scrollPosition($position, anchor:)`](https://developer.apple.com/documentation/swiftui/view/scrollposition(_:anchor:)). SwiftUI reuses `ForEach` IDs without requiring extra `.id(...)`. Always unwrap optionals before calling [`scrollTo(id:anchor:)`](https://developer.apple.com/documentation/swiftui/scrollposition/scrollto(id:anchor:))—`Optional<ID>` (including `nil`) is accepted as a valid generic identity rather than skipped. `anchor:` controls both alignment and which target [`viewID(type:)`](https://developer.apple.com/documentation/swiftui/scrollposition/viewid(type:)) reports (`.bottom` prefers bottommost). `viewID(type:)` is a target identity, not proof that the entire last row is visible or at the content edge.
- **Configured position vs. live offset**: `ScrollPosition.edge`, `.point`, and OS 26+ [`.x`](https://developer.apple.com/documentation/swiftui/scrollposition/x)/[`.y`](https://developer.apple.com/documentation/swiftui/scrollposition/y) describe configured positions, not live gesture offsets; user scrolling clears them ([`isPositionedByUser`](https://developer.apple.com/documentation/swiftui/scrollposition/ispositionedbyuser)). For live geometry or threshold checks, attach [`onScrollGeometryChange(for:of:action:)`](https://developer.apple.com/documentation/swiftui/view/onscrollgeometrychange(for:of:action:)) directly to the intended `ScrollView` (if its subtree has multiple scroll views, only the first reports and SwiftUI logs a runtime issue) and return the smallest `Equatable` needed (e.g., a `Bool` threshold).
- **Target behavior & legacy fallbacks**: Combine `.scrollTargetLayout()` with `.scrollTargetBehavior(.paging)` (with `.containerRelativeFrame(.horizontal)`) or `.scrollTargetBehavior(.viewAligned)` for snapping. Use `scrollPosition(id:)` on iOS 17 or [`ScrollViewReader`](https://developer.apple.com/documentation/swiftui/scrollviewreader) for proxy-based jumps/older targets.

```swift
struct TranscriptLine: Identifiable, Sendable { let id: Int; let text: String }

struct TranscriptView: View {
    let lines: [TranscriptLine]
    @State private var position = ScrollPosition(idType: TranscriptLine.ID.self)

    var body: some View {
        VStack {
            ScrollView {
                LazyVStack(alignment: .leading) {
                    ForEach(lines) { line in
                        Text(verbatim: line.text).frame(maxWidth: .infinity, alignment: .leading)
                    }
                }
                .scrollTargetLayout()
            }
            .defaultScrollAnchor(.bottom)
            .defaultScrollAnchor(.center, for: .alignment)
            .scrollPosition($position, anchor: .bottom)

            Button("Jump to latest") {
                guard let id = lines.last?.id else { return }
                withAnimation { position.scrollTo(id: id, anchor: .bottom) }
            }
            .disabled(lines.isEmpty)
        }
    }
}
```

*Verification note*: Value semantics (typed ID readback, optional-nil trap, OS 26 `x`/`y` availability) verified on Xcode 27.1 / Swift 6.4; gesture-driven readback and tall-row edge behavior require runtime testing.

## Scroll-Driven Effects & Visibility Callbacks

Choose the narrowest API—stateless visual modifiers avoid `body` re-evaluation on every scroll frame:

| Need | Preferred API | Writes State / Layout? |
|---|---|---|
| Per-item enter/exit fade, scale, rotate | [`scrollTransition(_:axis:transition:)`](https://developer.apple.com/documentation/swiftui/view/scrolltransition(_:axis:transition:)) | No / No |
| Continuous per-item parallax/offset in viewport | [`visualEffect(_:)`](https://developer.apple.com/documentation/swiftui/view/visualeffect(_:)) with `.scrollView` geometry | No / No |
| Start/stop playback or animation per view visibility | [`onScrollVisibilityChange(threshold:_:)`](https://developer.apple.com/documentation/swiftui/view/onscrollvisibilitychange(threshold:_:)) | On threshold cross |
| Container summary of visible target IDs | [`onScrollTargetVisibilityChange(idType:threshold:_:)`](https://developer.apple.com/documentation/swiftui/view/onscrolltargetvisibilitychange(idtype:threshold:_:)) + `scrollTargetLayout()` | On threshold cross |
| Update UI *outside* the `ScrollView` from offset/insets | `onScrollGeometryChange(for:of:action:)` | On transformed change |

- **Stateless visual effects**: In `scrollTransition`, leave `.identity` unmodified and use `phase.value` (`-1`, `0`, `1`) for asymmetric leading/trailing motion (`.interactive` tracks continuously; `.animated` triggers at threshold). In `visualEffect`, read [`frame(in: .scrollView)`](https://developer.apple.com/documentation/swiftui/geometryproxy/frame(in:)) / [`bounds(of: .scrollView)`](https://developer.apple.com/documentation/swiftui/geometryproxy/bounds(of:)) and clip parallax overflow explicitly. Both closures are `@Sendable`: capture immutable values and `@Environment(\.accessibilityReduceMotion)` explicitly.
- **Visibility callbacks**: `onScrollVisibilityChange(threshold:)` fires immediately if the threshold is already met on appear (no separate `onAppear` needed). When toggling a `.repeatForever()` animation, switch `.animation(_:value:)` back to `.default` on exit so the property settles cleanly. For `onScrollTargetVisibilityChange`, always pass the SDK label **`idType:`**—Apple's prose docs mistakenly show `for:`, which fails to compile (verified Xcode 27.2).
- **Clamp bounced offsets**: Rubber-banding pushes `contentOffset` past `[0, max]`. When mapping offset to an index in `onScrollGeometryChange`, guard `!pages.isEmpty && stride > 0`, add `geometry.contentInsets.leading`, and clamp `min(max(rawIndex, 0), pages.count - 1)`.

```swift
// Stateless parallax + scroll transition honoring Reduce Motion
let factor = reduceMotion ? 0 : parallaxFactor
cardArtwork
    .visualEffect { [factor] effect, proxy in
        let frame = proxy.frame(in: .scrollView)
        let width = proxy.bounds(of: .scrollView)?.width ?? 0
        return effect.offset(x: (width / 2 - frame.midX) * factor)
    }
    .frame(width: 260, height: 180)
    .clipShape(.rect(cornerRadius: 16))
    .scrollTransition { [reduceMotion] effect, phase in
        effect
            .scaleEffect(reduceMotion || phase.isIdentity ? 1 : 0.92)
            .opacity(phase.isIdentity ? 1 : 0.6)
    }
```

*Verification note*: Typechecked across iOS 17–18 / macOS 14–15 targets on Xcode 27.2 / Swift 6.4.2; `onScrollTargetVisibilityChange(for:)` compiler failure confirmed locally.

## Reordering, Multi-Item Drag Selection & Swipe Actions Outside `List` (iOS 27 / macOS 26–27)

Availability differs across these APIs—check before combining without gates:

| API | iOS | macOS | watchOS | tvOS | visionOS |
|---|---|---|---|---|---|
| `reorderable()` / `reorderContainer(for:)` | 27 | 27 | 27 | n/a | 27 |
| `dragContainer` / `draggable(containerItemID:)` / `dragContainerSelection` | 27 | 26 | n/a | n/a | 27 |
| `DropSession` / `dropDestination(for:isEnabled:action:)` | 26 | 26 | n/a | n/a | 26 |
| `DropSession.reorderDestination(for:)` | 27 | 27 | n/a | n/a | 27 |
| `swipeActionsContainer()` / `swipeActions(..., onPresentationChanged:)` | 27 | 27 | 27 | n/a | 27 |

### Drag Reordering (`reorderable` + `reorderContainer`)

Works in `List`, lazy/eager stacks, grids, and custom layouts (pre-iOS 27 requires `List` + `onMove()`). Attach `.reorderable()` to `ForEach` and `.reorderContainer(for:)` to its enclosing container (use `itemID:` if elements aren't `Identifiable`; for cross-section moves, use `reorderable(collectionID:)` + `reorderContainer(for:in:)` and route by `difference.destination.collectionID`).

**Preserve selection order in `ReorderDifference`**: Per Apple's [`reorderContainer`](https://developer.apple.com/documentation/swiftui/view/reordercontainer(for:isenabled:move:)) contract, `difference.sources` lists moved IDs in the **order the person selected them**, not original collection order. Capture moved elements in `difference.sources` order on a scratch copy before removing, validate the destination (so stale data during a drag never silently drops items), and publish the updated collection:

```swift
@available(iOS 27.0, macOS 27.0, watchOS 27.0, visionOS 27.0, *)
extension ReorderDifference where CollectionID == ReorderableSingleCollectionIdentifier {
    func apply<Items: RangeReplaceableCollection>(to items: inout Items)
    where Items.Element: Identifiable, Items.Element.ID == ItemID {
        var updated = Array(items)
        let moved = sources.compactMap { id in updated.first { $0.id == id } }
        guard moved.count == sources.count else { return } // Reject stale drag
        let movedIDs = Set(sources)
        updated.removeAll { movedIDs.contains($0.id) }
        switch destination.position {
        case .before(let followingID):
            guard let index = updated.firstIndex(where: { $0.id == followingID }) else { return }
            updated.insert(contentsOf: moved, at: index)
        case .end:
            updated.append(contentsOf: moved)
        }
        items = Items(updated)
    }
}
```

### Multi-Item Drag Selection & Drop Integration

- `reorderContainer(for:)` already acts as a drag container and drop destination; standalone `.draggable` on a row has no effect on reordering. Add [`dragContainer(for:)`](https://developer.apple.com/documentation/swiftui/view/dragcontainer(for:in:_:)) (or the [`itemID:` overload](https://developer.apple.com/documentation/swiftui/view/dragcontainer(for:itemid:in:_:))) with `Transferable` items only when items also participate in system drag and drop; return an empty collection to disable dragging an item.
- **Selection-aware drag**: Mark items with `draggable(containerItemID:)`, provide payloads via `dragContainer`, and wrap with [`dragContainerSelection(_:containerNamespace:)`](https://developer.apple.com/documentation/swiftui/view/dragcontainerselection(_:containernamespace:)) using the **exact same ID type**. Lifting a selected item exports the selection; lifting an unselected item exports only that item. Scope selections or pass a matching `Namespace.ID` across `dragContainer(in:)`, `draggable(containerNamespace:)`, and `dragContainerSelection(containerNamespace:)` so nested/adjacent containers do not steal an ancestor's selection. Transfer does not auto-delete sources—handle copy vs. move explicitly.
- **Combining & container drops**: To combine one item onto another, put `.dropDestination(for:isEnabled:action:)` on each child (put the per-item predicate in `isEnabled:`, not inside the closure; do not use the hover-only `isTargeted:` overload). To accept drops at a reorder position on the container, ask `session.reorderDestination(for:)` (`nil` → append).

### Swipe Actions Outside `List` (SDK 27)

Rows inside `ScrollView` + lazy/eager stacks or grids support `.swipeActions` only when the enclosing `ScrollView` has `.swipeActionsContainer()`—omitting it leaves swipe actions silently inactive. `swipeActions(..., onPresentationChanged:)` reports reveal state. (Inside `List`, standard `swipeActions` needs no container modifier and works since iOS 15.)

## Sources

- [Modern SwiftUI APIs for programmatic scrolling](https://nilcoalescing.com/blog/ModernSwiftUIAPIsForProgrammaticScrolling/)
- [Scroll-driven effects in SwiftUI: phases, geometry and scroll state](https://nilcoalescing.com/blog/ScrollDrivenEffectsInSwiftUI)
- [New SwiftUI APIs for reordering and drag and drop on iOS 27](https://nilcoalescing.com/blog/NewSwiftUIAPIsForReorderingAndDragAndDropOniOS27/)
- [A WWDC 26 Update on Building a Mac-assed App with SwiftUI](https://pfandrade.me/blog/swiftui-mac-assed-wwdc27-update/) (2026-06-23)
