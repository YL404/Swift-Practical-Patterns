# Layout, Geometry, and System Margins

**Use when**: Sizing views relative to containers, responding to geometric breakpoints, applying `fixedSize()`, `layoutPriority(_:)`, or custom `alignmentGuide`s, managing safe areas, aligning to system margins (SwiftUI or UIKit), or fixing layout thrash.
**Skip if**: Designing foldable/iPhone Duo screen structures, `ArrangementView`, or `reservedRegions` ([adaptive-and-foldable-ui.md](adaptive-and-foldable-ui.md)); styling Liquid Glass or toolbars ([liquid-glass-and-toolbars.md](liquid-glass-and-toolbars.md)); building lists, grids, or scroll offsets ([lists-scroll-and-drag.md](lists-scroll-and-drag.md)); managing `@Observable` state ([state-and-observation.md](state-and-observation.md)) or view identity ([environment-and-view-structure.md](environment-and-view-structure.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## Decide Whether to Size, Select, or Observe

Size views from the proposed size rather than hard-coded constants, device-sized frames (`.frame(width: 390, height: 844)`), or `UIScreen.main.bounds`. Views should stay context-agnostic so they work as full screens, sheets, popovers, split columns, or embedded cards.

| Goal | Prefer | Avoid |
|---|---|---|
| Size relative to scroll view, nav stack, split column, tab, or window | [`containerRelativeFrame`](https://developer.apple.com/documentation/swiftui/view/containerrelativeframe(_:alignment:_:)) | Round-tripping measured size through `@State` or `GeometryReader` |
| Pick first layout variant whose ideal size fits | [`ViewThatFits`](https://developer.apple.com/documentation/swiftui/viewthatfits) | Manual width math or orientation checks |
| Measure and place children together | Custom [`Layout`](https://developer.apple.com/documentation/swiftui/layout) | Nested `GeometryReader` + preference chains |
| React to a geometric breakpoint size classes cannot express | [`onGeometryChange(for:of:action:)`](https://developer.apple.com/documentation/swiftui/view/ongeometrychange(for:of:action:)) | Storing raw `CGSize` on every frame |
| Full-width single view | `.frame(maxWidth: .infinity, alignment: .leading)` | `HStack { Text(...); Spacer() }` |

## Container-Relative Sizing and Geometry Breakpoints

### `containerRelativeFrame`

`containerRelativeFrame` measures the nearest supported ancestor (scroll view, navigation stack, split-view column, tab, or presenting window) — an ordinary `HStack` or `VStack` does **not** establish that container. The provided length already accounts for the container's safe-area insets; only requested axes receive the relative frame. [Container contract](https://developer.apple.com/documentation/swiftui/view/containerrelativeframe(_:alignment:_:))

- **Axes-only**: matches the container dimension on those axes.
- **Length closure**: computes a custom dimension from `(length, axis)` (e.g., `length * 0.6` on `.vertical`).
- **Count and span**: `count` ($n$) is equal portions in the container (not record count); `span` ($k$) is how many portions one item occupies; `spacing` ($s$) participates in `(L - s * (n - 1)) / n * k + s * (k - 1)` and does **not** insert gaps between siblings — pass the same `spacing` to the arranging stack and check narrow proposals where gaps can consume available length. [Count/span overload](https://developer.apple.com/documentation/swiftui/view/containerrelativeframe(_:count:span:spacing:alignment:))

```swift
struct RelativeCards: View {
    private let spacing: CGFloat = 12

    var body: some View {
        ScrollView(.horizontal) {
            LazyHStack(spacing: spacing) {
                ForEach(0..<5) { day in
                    Text("Day \(day + 1)")
                        .padding()
                        .frame(maxWidth: .infinity)
                        .background(.blue.opacity(0.15), in: .rect(cornerRadius: 12))
                        .containerRelativeFrame(.horizontal, count: 3, span: 2, spacing: spacing)
                }
            }
        }
        .contentMargins(.horizontal, 20, for: .scrollContent)
    }
}
```

`contentMargins(_:_:for: .scrollContent)` insets resting content separately from the viewport and scroll indicators without double-subtracting safe areas. Sizing does not configure snapping or paging; add scroll target behavior separately when needed. [Content margins](https://developer.apple.com/documentation/swiftui/view/contentmargins(_:_:for:)), [WWDC23 10159](https://developer.apple.com/videos/play/wwdc2023/10159/)

### `onGeometryChange` Breakpoints

Return the smallest derived value needed (such as a `Bool`) rather than storing every `CGSize`. SwiftUI may re-evaluate the transform on geometry changes and calls `action` when the transformed value changes. The transform closure is `@Sendable` and returns `Equatable & Sendable`; capture immutable inputs rather than reading mutable actor-isolated state. [Transform contract](https://developer.apple.com/documentation/swiftui/view/ongeometrychange(for:of:action:))

```swift
struct GeometryAdaptiveCard: View {
    let title: String
    let detail: String
    let widthThreshold: CGFloat
    @State private var usesVerticalLayout = true

    var body: some View {
        ScrollView {
            let layout = usesVerticalLayout
                ? AnyLayout(VStackLayout(alignment: .leading))
                : AnyLayout(HStackLayout(alignment: .top))
            layout {
                Text(verbatim: title).font(.headline)
                Text(verbatim: detail)
            }
            .padding()
        }
        .frame(maxWidth: .infinity, maxHeight: .infinity)
        .onGeometryChange(for: Bool.self) { [widthThreshold] geometry in
            let size = geometry.size
            return size.height > size.width && size.width < widthThreshold
        } action: { newValue in
            usesVerticalLayout = newValue
        }
    }
}
```

- **Avoid measurement-state-layout feedback loops**: attach `onGeometryChange` to the externally constrained viewport, not the child whose own size changes when layout switches. Even a `Bool` can oscillate if the state change pushes measured geometry back across the threshold; verify the enclosing hierarchy.
- **Overload availability (older targets)**: single-value `onGeometryChange` supports iOS 16 / macOS 13 with a current SDK; the two-value `(oldValue, newValue)` overload requires iOS 18 / macOS 15. [Two-value overload](https://developer.apple.com/documentation/swiftui/view/ongeometrychange(for:of:action:)-36gt0)
- For scroll offsets or scroll-content metrics, prefer `onScrollGeometryChange`. When observing preference changes continuously, gate updates by a meaningful delta threshold.

## Fixing Ideal Size with `fixedSize()`

[`fixedSize(horizontal:vertical:)`](https://developer.apple.com/documentation/swiftui/view/fixedsize(horizontal:vertical:)) intercepts the parent's [`ProposedViewSize`](https://developer.apple.com/documentation/swiftui/proposedviewsize): each `true` axis sends `nil` (unspecified) so the child adopts its ideal size; each `false` axis forwards the parent proposal unchanged. Bare `fixedSize()` sets both axes to `true`.

- **Multiline text without vertical truncation**: use `.fixedSize(horizontal: false, vertical: true)` inside a container that can accommodate the full height. Never put bare `.fixedSize()` on prose — it requests single-line ideal width and overflows narrow containers horizontally. Vertical fixing still overflows a parent with an explicit fixed height.
- **Intrinsic ideal sizes vary by view**: non-resizable `Image` is unaffected; `.resizable()` `Image` reverts to natural size; flexible views without intrinsic content (`Shape`, `Color`) collapse to **10×10 pt**. Place `.frame(idealWidth:idealHeight:)` **inside (before)** `.fixedSize()`, never outside (outside leaves the inner shape at 10×10 pt).
- **Match flexible sibling height without `GeometryReader`**: apply `.fixedSize(horizontal: false, vertical: true)` to an `HStack` so the stack adopts the tallest child's wrapped ideal height and proposes it to flexible siblings (such as an accent bar or `Divider`):

```swift
struct CalloutRow: View {
    let message: String

    var body: some View {
        HStack(spacing: 12) {
            RoundedRectangle(cornerRadius: 3)
                .fill(Color.accentColor)
                .frame(width: 6)
                .accessibilityHidden(true)
            Text(verbatim: message)
                .frame(maxWidth: .infinity, alignment: .leading)
        }
        .fixedSize(horizontal: false, vertical: true)
    }
}
```

- **Unclipped overflow & sibling starvation**: SwiftUI does not clip fixed-size overflow (`.center` overflows symmetrically; `.leading` overflows trailing only). Fixing a child along an `HStack`/`VStack` primary axis makes it inflexible and can collapse flexible siblings to zero width. Prefer `layoutPriority(_:)`, `ViewThatFits`, or scrolling inside bounded containers; add `.clipped()` only when visual clipping is intentional.

## Space Allocation with `layoutPriority(_:)`

[`layoutPriority(_:)`](https://developer.apple.com/documentation/swiftui/view/layoutpriority(_:)) attaches a `Double` trait (default `0`; negative values valid; only relative order matters in built-in stacks). Each container applies its own policy:

| Container | Policy for `layoutPriority(_:)` |
|---|---|
| `HStack` / `VStack` | Allocates primary-axis space from highest to lowest priority group after reserving spacing and lower-priority minimums |
| `ZStack` | Sizes the stack from the highest-priority child(ren), then proposes that size to lower-priority children |
| Multi-view `overlay` / `background` | Same implicit `ZStack` sizing rule among overlay/background children; modified base view keeps its own size |
| Custom `Layout` | No automatic rule; read [`LayoutSubview.priority`](https://developer.apple.com/documentation/swiftui/layoutsubview/priority) explicitly (`sorted(by:)` is stable) |
| `LazyHStack` / `LazyVStack` | No primary-axis effect (children receive unspecified proposal and use ideal size) |
| `List` / `Form` | No cross-row allocation effect |
| `ViewThatFits` | Ignored; evaluates candidates strictly in declaration order |

- **Prefer `layoutPriority(_:)` over `fixedSize()` in bounded rows**: a prioritized `Text` resists truncation ahead of lower-priority siblings while respecting container bounds and sibling minimums. A prioritized flexible view (`Shape`, `Color`, `Spacer`, `.frame(maxWidth: .infinity)`) consumes all remaining space and clamps lower-priority flexible siblings to their minimums (or `0`).
- **Multi-view overlay/background**: raising priority on a badge label inside `.overlay { Capsule().fill(.tint); Text(badge).padding(...).layoutPriority(1) }` shrinks the `Capsule` to hug the label without changing the base view's size. For a single view with a backing shape, attach `.background(...)` directly instead of wrapping both in a `ZStack` with `layoutPriority`.
- **Custom `Layout`**: guard against empty `subviews` and sort by `subview.priority > other.priority` (preserving declaration order on ties). Under default `MainActor` isolation, mark helper types called from `Layout` methods `nonisolated` if needed.

## Alignment Guides Across Nested Views

Set the container's alignment to the guide you override (`HStack` uses vertical guides, `VStack` horizontal, `ZStack` both) — overriding an inactive guide does nothing. The closure returns a coordinate in the **modified view's own `ViewDimensions`**, not a translation offset. [Stack alignment](https://developer.apple.com/documentation/swiftui/aligning-views-within-a-stack), [ViewDimensions](https://developer.apple.com/documentation/swiftui/viewdimensions)

- Use `.firstTextBaseline` / `.lastTextBaseline` for mixed-size text (textless views fall back to their bottom). Preserve SF Symbols' built-in typographic guides rather than applying magic-number offsets.
- For horizontal guides, use leading/trailing semantics; SwiftUI mirrors coordinates automatically in RTL — do not manually flip signs.
- Define a custom [`AlignmentID`](https://developer.apple.com/documentation/swiftui/alignmentid) when aligning a sibling with a specific descendant inside a nested stack. Mark `defaultValue` and the static guide `nonisolated` for Swift 6 default `MainActor` compatibility. Attach the explicit `.alignmentGuide` only to the single target descendant (never the wrapper); if multiple descendants supply explicit values, SwiftUI combines them ([`combineExplicit(_:)`](https://developer.apple.com/documentation/swiftui/verticalalignment/combineexplicit(_:))). [Cross-stack alignment](https://developer.apple.com/documentation/swiftui/aligning-views-across-stacks)

```swift
private struct EventTitleID: AlignmentID {
    nonisolated static func defaultValue(in d: ViewDimensions) -> CGFloat {
        d[VerticalAlignment.firstTextBaseline]
    }
}

extension VerticalAlignment {
    nonisolated static let eventTitle = VerticalAlignment(EventTitleID.self)
}

struct EventRow: View {
    let time: String, category: String, title: String, detail: String

    var body: some View {
        HStack(alignment: .eventTitle) {
            Text(verbatim: time)
            Circle().fill(.blue).frame(width: 10, height: 10).accessibilityHidden(true)
            VStack(alignment: .leading) {
                Text(verbatim: category).font(.caption)
                Text(verbatim: title).font(.headline)
                    .alignmentGuide(.eventTitle) { $0[VerticalAlignment.firstTextBaseline] }
                Text(verbatim: detail)
            }
        }
    }
}
```

## Adaptive Safe Areas

`GeometryProxy.size` already reflects the offered content region — never subtract `GeometryProxy.safeAreaInsets` from `size` or reapply those insets as padding inside the reporting view (double-counting). Avoid `GeometryReader` whose sole job is reapplying safe-area insets.

- **`safeAreaBar(edge:)`**: use for interactive bar content (reserves space + supplies bar appearance and scroll-edge behavior; move bars out of `ZStack`/overlay into `safeAreaBar`). Fall back to `safeAreaInset(edge:)` only on pre-iOS 26 targets.
- **`safeAreaInset(edge:)`**: use for non-bar pinned controls or notices that should occupy an inset region.
- **`safeAreaPadding(_:)`**: use **only** for an intentional fixed design margin measured inward from the safe area. It does not track dynamic bar or device insets; never use it as a stand-in for a missing safe area.
- **`ignoresSafeArea(_:edges:)`**: scope to specific edges for readable/interactive content; unqualified `ignoresSafeArea()` is appropriate only for full-bleed backgrounds, gradients, artwork, or scrims.
- **`backgroundExtensionEffect()`**: extend imagery behind sidebars, inspectors, or vertical bars via mirrored blur without hiding part of the original image under the bar (recommend at most one per screen).

## System Margins (SwiftUI iOS 27.1+ & UIKit)

System margins do not replace safe areas or fold avoidance. On iPhone Duo, leading and trailing margins can be asymmetric next to a vertical bar — never hardcode constants, mirror one edge to the other, or cache a root measurement for nested views.

| Need | API | Min iOS |
|---|---|---|
| Align content with current container margins | `contentMargins(for: .container, edges: .horizontal)` | 27.1 (Xcode 27.1 SDK) |
| Read numeric container margins (e.g., for scroll content) | `GeometryProxy.contentMargins(for:edges:)` | 27.1 (Xcode 27.1 SDK) |
| Set explicit scroll content / indicator margins | `contentMargins(_:_:for:)` with `ContentMarginPlacement` | 17 |
| Constrain UIKit content to view margins | `UIView.layoutMarginsGuide` | 9 (see 27.1+ change below) |

- [`ContentMarginGuide.container`](https://developer.apple.com/documentation/swiftui/contentmarginguide/container) is a **source** of system metrics, not a `ContentMarginPlacement`. [`contentMargins(for:edges:alignment:)`](https://developer.apple.com/documentation/swiftui/view/contentmargins(for:edges:alignment:)) insets content at placement time without changing the proposed size. Provide an ordinary `.padding(.horizontal)` fallback under `#available(iOS 27.1, *)` for earlier targets (note: approximate, not identical).
- **Edge-to-edge carousel resting at system margins (iOS 27.1+)**: reading `proxy.contentMargins(for: .container, edges: .horizontal)` inside a `GeometryReader` wrapping `ScrollView(.horizontal)` and passing it to `.contentMargins(.horizontal, ..., for: .scrollContent)` keeps the viewport full-bleed while aligning resting items. Scroll content margins add to safe areas automatically and do not alter indicator insets; nested scroll-margin modifiers for the same placement override ancestors. [GeometryProxy reader](https://developer.apple.com/documentation/swiftui/geometryproxy/contentmargins(for:edges:))

### UIKit `UIView` Zero-Default Margins (iOS 27.1+)

Starting in iOS 27.1, plain non-root `UIView`s (and `UITableViewCell`/`UICollectionViewCell` `contentView`s) default to **zero** `layoutMargins` instead of UIKit's historical 8 pt, while a view controller's root view still receives [`systemMinimumLayoutMargins`](https://developer.apple.com/documentation/uikit/uiviewcontroller/systemminimumlayoutmargins). [iOS 27.2 Release Notes (186294594)](https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27_2-release-notes)

- **Edge-aligned container inside root view**: set [`preservesSuperviewLayoutMargins`](https://developer.apple.com/documentation/uikit/uiview/preservessuperviewlayoutmargins) `= true` or constrain directly to `view.layoutMarginsGuide`.
- **Inset card, custom container, or cell `contentView` needing internal padding**: set [`directionalLayoutMargins`](https://developer.apple.com/documentation/uikit/uiview/directionallayoutmargins) explicitly (e.g., `NSDirectionalEdgeInsets(top: 8, leading: 8, bottom: 8, trailing: 8)`). `preservesSuperviewLayoutMargins = true` does **not** restore internal padding on an inset subview whose edges already lie inside superview margins.
- Keep `insetsLayoutMarginsFromSafeArea` (default `true`) and `viewRespectsSystemMinimumLayoutMargins` (default `true`) untouched unless implementing an intentional custom layout.
- *Verification caveat*: in Xcode 27.2, standard non-Duo iPhone simulators can still report legacy 8 pt defaults — audit UIKit subview `layoutMarginsGuide` usage on the iPhone Duo simulator or physical iOS 27.1+ hardware.

## Container Ownership, Performance, and Testable Structure

- **Own static containers, not lazy ones**: a custom `HeaderView` should own its `HStack`; a caller should own `LazyVStack`/`List` around repeated rows.
- **Avoid layout thrash**: flatten redundant nested stacks and avoid nested `GeometryReader`s.
- **Keep business logic out of views**: put validation, networking, and domain rules in `@Observable` services/models and pass method references to `Button` actions (`Button("Publish", action: service.publish)`) rather than multi-line inline closures. See [state-and-observation.md](state-and-observation.md) and [environment-and-view-structure.md](environment-and-view-structure.md).

*Verification notes*: `fixedSize` (10×10 shapes, modifier order, sibling height matching, overflow alignment) and `layoutPriority` (stack tiers, `ZStack`/multi-view overlay sizing, `LazyHStack`/`ViewThatFits` non-participation) were verified empirically in macOS `NSHostingView` probes on Xcode 27.2; iOS runtime, Dynamic Type, RTL, and VoiceOver still require target-device testing.

## Sources

- [Building adaptive SwiftUI layouts with containerRelativeFrame()](https://nilcoalescing.com/blog/BuildingAdaptiveSwiftUILayoutsWithContainerRelativeFrame/)
- [Responding to geometry changes in SwiftUI](https://nilcoalescing.com/blog/RespondingToGeometryChangesInSwiftUI/)
- [The effect of fixedSize() on view sizing and layout in SwiftUI](https://nilcoalescing.com/blog/TheEffectOfFixedSizeOnViewSizingAndLayoutInSwiftUI)
- [The role of layout priority in SwiftUI containers](https://nilcoalescing.com/blog/TheRoleOfLayoutPriorityInSwiftUIContainers)
- [Alignment guides in SwiftUI](https://nilcoalescing.com/blog/AlignmentGuidesInSwiftUI/)
- [How to use layoutMarginsGuide in SwiftUI](https://sarunw.com/posts/swiftui-content-margin-guide/)
- [How to use layoutMarginsGuide in UIKit](https://sarunw.com/posts/uikit-layoutmarginsguide/)
- [iOS Code Review Issue #93 — iOS 27.2 UIView margins](https://ioscodereview.com/issues/issue-93-ios-27-2-is-out-uiview-margins-went-to-zero-and-the-duo-is-in-peoples-hands/)
