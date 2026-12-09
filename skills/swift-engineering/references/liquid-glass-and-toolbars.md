# Liquid Glass, Control Shapes, and Toolbars

**Use when**: Implementing Liquid Glass surfaces/containers/buttons when explicitly requested, shaping system buttons or concentric corners, building customizable/adaptive toolbars (including iPhone Duo vertical bars and SDK 27 overflow/minimization), or styling macOS window toolbars.
**Skip if**: Designing overall foldable screen structures or `ArrangementView` ([adaptive-and-foldable-ui.md](adaptive-and-foldable-ui.md)); configuring macOS scenes, window sizing, or menu commands ([macos-and-appkit-interop.md](macos-and-appkit-interop.md)); managing navigation stacks or tab bars ([navigation-sheets-and-focus.md](navigation-sheets-and-focus.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

> **Opt-in Policy**: **Only adopt Liquid Glass when explicitly requested by the user.** Do not proactively convert existing UI to glass effects. Liquid Glass APIs (`glassEffect`, `GlassEffectContainer`, `glassEffectUnion`, `glassEffectID`, `glassEffectTransition`) are available on iOS 26+, macOS 26+, tvOS 26+, and watchOS 26+, and are **unavailable on visionOS**. For apps supporting pre-26 targets, gate with `#available` and fall back to `.ultraThinMaterial` (surfaces) or `.buttonStyle(.bordered)` (buttons).

## Liquid Glass Core APIs

### `glassEffect(_:in:)` and `Glass` Variants

[`glassEffect(_:in:)`](https://developer.apple.com/documentation/swiftui/view/glasseffect(_:in:)) applies a translucent, refractive surface (default `.regular`, capsule shape). `Glass` has exactly three base styles — there is **no `.prominent`**:

- `.regular` — standard glass (most common)
- `.clear` — nearly invisible glass surface
- `.identity` — pass-through / no-op

Chain `.tint(_:)` (adjusting opacity for visual emphasis rather than looking for `.prominent`) and `.interactive()` **only** on controls that actually respond to touch, click, or focus — never on static content.

**Critical modifier order**: apply typography, foreground style, padding, and frame **before** `.glassEffect()`, and attach `.glassEffectUnion` / `.glassEffectID` / `.glassEffectTransition` **after** `.glassEffect()`.

```swift
Text("Label")
    .font(.headline)
    .foregroundStyle(.primary)
    .padding(.horizontal, 16)
    .padding(.vertical, 10)
    .glassEffect(.regular.tint(.blue.opacity(0.3)), in: .capsule)
```

### Design System Interactions (WWDC25 323)

- **System toolbars & buttons**: buttons in system toolbars already receive Liquid Glass; do not stack another `.glassEffect()` on them. Toolbar icons render monochrome by default — use `tint(_:)` only to convey semantic meaning.
- **Sheets & scroll edges**: partial-height sheets use a Liquid Glass background by default (remove custom `presentationBackground(_:)` when adopting), and system toolbars apply an automatic scroll-edge blur/fade (remove custom darkening scrims behind bars).

## `GlassEffectContainer`, Unions, and Transitions

Glass cannot sample other glass across separate containers. [`GlassEffectContainer`](https://developer.apple.com/documentation/swiftui/glasseffectcontainer) renders grouped descendant glass shapes in a shared sampling region so they blend and morph cleanly while avoiding redundant per-view passes. [Applying Liquid Glass to custom views](https://developer.apple.com/documentation/swiftui/applying-liquid-glass-to-custom-views)

- **Scope deliberately**: skip `GlassEffectContainer` for system chrome (toolbars/tab bars already group internally) and for unrelated far-apart standalone glass views. Keep container count and onscreen uncontained glass views bounded for GPU performance.
- **`spacing` is a proximity threshold, not layout spacing**: `GlassEffectContainer` does not lay out children — put an `HStack`/`VStack` inside it. `spacing:` sets the distance at which glass shapes begin to pull/blend and match during transitions. A container `spacing` larger than the inner stack's spacing blends shapes at rest; smaller or `nil` keeps resting shapes separate until they approach. Verify visually; do not assume a fixed multiplier.
- **Explicit merging with `glassEffectUnion(id:namespace:)`**: to unify separate views (e.g., `ForEach` items or spaced buttons) into one glass shape at rest, keep them in the same `GlassEffectContainer`, give them the **same shape and `Glass` variant**, and apply [`.glassEffectUnion(id:namespace:)`](https://developer.apple.com/documentation/swiftui/view/glasseffectunion(id:namespace:)) after `.glassEffect(_:in:)`. Use `.buttonStyle(.plain)` when styling custom `Button`s directly with `.glassEffect` so macOS doesn't draw a push-button bezel.

```swift
struct GlassFormatBar: View {
    let onBold: () -> Void, onItalic: () -> Void, onDelete: () -> Void
    @Namespace private var glassNS

    var body: some View {
        GlassEffectContainer(spacing: 16) {
            HStack(spacing: 28) {
                Button(action: onBold) {
                    Label("Bold", systemImage: "bold").labelStyle(.iconOnly)
                        .frame(width: 44, height: 44).contentShape(.capsule)
                }
                .buttonStyle(.plain)
                .glassEffect(.regular.interactive(), in: .capsule)
                .glassEffectUnion(id: "format", namespace: glassNS)

                Button(action: onItalic) {
                    Label("Italic", systemImage: "italic").labelStyle(.iconOnly)
                        .frame(width: 44, height: 44).contentShape(.capsule)
                }
                .buttonStyle(.plain)
                .glassEffect(.regular.interactive(), in: .capsule)
                .glassEffectUnion(id: "format", namespace: glassNS)

                Button(role: .destructive, action: onDelete) {
                    Label("Delete", systemImage: "trash").labelStyle(.iconOnly)
                        .frame(width: 44, height: 44).contentShape(.capsule)
                }
                .buttonStyle(.plain)
                .glassEffect(.regular.interactive(), in: .capsule)
            }
        }
    }
}
```

### Transitions and `glassEffectID`

Inside a `GlassEffectContainer`, choose [`glassEffectTransition(_:)`](https://developer.apple.com/documentation/swiftui/view/glasseffecttransition(_:)) explicitly during animated insertions/removals (`withAnimation`):

- **`.matchedGeometry` (default)**: grows from / shrinks into a nearby shape within container `spacing`. (Provide an explicit animation like `.spring` to opt out of default extra scale/offset motion on content changes.)
- **`.materialize`**: fades content and animates glass in place — use when the view is farther than container `spacing` or should appear independently.
- **`.identity`**: disables glass transition animation.

Assign each simultaneously visible glass view a unique `(Hashable & Sendable)?` [`glassEffectID(_:in:)`](https://developer.apple.com/documentation/swiftui/view/glasseffectid(_:in:)) in a shared `@Namespace` (or share one ID across two mutually exclusive swapped branches). Do not assume `glassEffectID` produces smooth long-distance flight across opposite screen corners — use `.materialize` for distant appearances and verify on the target OS.

*SDK concurrency note*: `GlassEffectContainer`, `glassEffectUnion`, and `glassEffectTransition` are `@MainActor @preconcurrency`; `glassEffect` and `glassEffectID` are `nonisolated`.

## Button Shapes and Concentric Corners

- **System glass buttons**: prefer `.buttonStyle(.glass)` or `.buttonStyle(.glassProminent)` combined with [`buttonBorderShape(_:)`](https://developer.apple.com/documentation/swiftui/view/buttonbordershape(_:)) (e.g., `.buttonBorderShape(.circle)`) instead of raw `.glassEffect` on standard buttons ([WWDC26 Group Lab](https://developer.apple.com/videos/play/wwdc2026/8120/?time=441)). `buttonBorderShape` configures the system platter; `clipShape` clips rendered content — they are not substitutes. (On older targets: `.circle` requires iOS 17 / macOS 14, and on macOS 15 and earlier some border shapes apply only in widgets.)
- **Concentric corners**: [`ConcentricRectangle`](https://developer.apple.com/documentation/swiftui/concentricrectangle) and `.rect(corners: .concentric)` derive radii from a system container (screen/sheet) or a custom [`containerShape(_:)`](https://developer.apple.com/documentation/swiftui/view/containershape(_:)-3br47) conforming to `RoundedRectangularShape`. Non-conforming containers fall back to an inset shape like `ContainerRelativeShape`.
  - Default corners resolve independently (a corner far from its container edge can become square). Use `isUniform: true` to apply the largest resolved radius to all four corners, and [`.concentric(minimum: 8)`](https://developer.apple.com/documentation/swiftui/edge/corner/style/concentric(minimum:)) when a floor radius is desired.
  - Do **not** write `.rect(cornerRadius: 12, style: .concentric)` — `style:` takes `RoundedCornerStyle` (`.circular` / `.continuous`), whereas `.concentric` is an `Edge.Corner.Style`.
  - `containerShape` provides geometry only; draw backgrounds or clip separately, and never add `ignoresSafeArea()` merely to force round corners.

```swift
VStack(alignment: .leading, spacing: 12) {
    Rectangle().fill(.indigo.gradient).frame(height: 120)
        .clipShape(.rect(corners: .concentric(minimum: 8), isUniform: true))
    Text(title)
}
.padding(12)
.background(.background, in: .rect(cornerRadius: 24))
.containerShape(.rect(cornerRadius: 24))
```

## Modern Toolbar Patterns

- **Semantic placements first**: use `.cancellationAction`, `.confirmationAction`, and `.primaryAction` over positional placements; fall back to `.topBarLeading` / `.topBarTrailing` when no role fits. Never use deprecated `.navigationBarLeading` / `.navigationBarTrailing`.
- **Group related controls**: use `ToolbarItemGroup` (e.g., previous/next) instead of separate items separated by fixed spacers — it adapts spacing and shares one visibility priority.
- **Customizable toolbars**: `.toolbar(id:)` requires stable, meaningful string IDs on every `ToolbarItem`. Use `defaultCustomization(_:options:)` instead of soft-deprecated `showsByDefault:`.
- **Spacers & system items**:
  - `ToolbarSpacer(.fixed | .flexible)` (iOS 26+ / macOS 26+; unavailable on tvOS, watchOS, visionOS) separates toolbar groups.
  - `DefaultToolbarItem(kind:placement:)`: `.sidebarToggle` (all 26+ platforms); `.search` (iOS, macOS, visionOS 26+ only).
  - `.largeSubtitle` placement (iOS 26+ only) overrides `navigationSubtitle(_:)`.
  - `.sharedBackgroundVisibility(.hidden)` (iOS 26+ / macOS 26+ only) excludes an individual `ToolbarItem` (such as an avatar) from shared glass and places it in its own logical group; `.badge(_:)` adds an indicator to the item's view.
  - `.searchToolbarBehavior(.minimize)`: `.minimize` is iOS and visionOS 26+ only; use `.automatic` elsewhere.
- **Zoom transition from toolbar**: attach `.matchedTransitionSource(id:in:)` to the `ToolbarItem` (toolbar form is **iOS 26+ only**; view form is iOS 18+ / macOS 15+) and `.navigationTransition(.zoom(sourceID:in:))` to the presented destination.
- **Visibility renames**: use `toolbarVisibility(_:for:)` (replaces soft-deprecated `toolbar(_:for:)` / `navigationBarHidden()`) and `toolbarBackgroundVisibility(_:for:)` (replaces visibility overload of `toolbarBackground(_:for:)`). Keep `toolbarBackground(_:for:)` for `ShapeStyle`. On iOS 27+, `.toolbarVisibility(.hidden, for: .statusBar)` replaces soft-deprecated `statusBarHidden(_:)` (iOS-only; visionOS has no status bar).
- **Dynamic toolbar items**: with Xcode 27+, `ForEach` conforms to `ToolbarContent` and back-deploys to iOS 16 / macOS 13 (stable element IDs required); `EmptyView` as toolbar content requires 27+. On **Xcode 27.2+ and iOS 26.4+**, toggle `.hidden(!canExport)` on `ToolbarItem` instead of conditionally creating it (unavailable on Xcode 27.1).

## SDK 27 Overflow, Margins, and Minimization

Gate all SDK 27 APIs behind `#available(iOS 27, *)` (prefer a single `#available` block inside `.toolbar { ... }`) when supporting iOS 26 targets.

- **Visibility priority**: `visibilityPriority(_:)` (`.automatic` all 27+; `.low`/`.high` iOS 27+ / macOS 26.1+; `ToolbarItemVisibilityPriority(higherThan:)/(lowerThan:)` iOS/macOS 27+). Assign `.high` to frequent/status items and `.low` to expendable ones so overflow doesn't drop items strictly from the trailing edge.
- **System overflow menu**: use `ToolbarOverflowMenu` (inside `.toolbar`) or `.toolbarOverflowMenu { ... }` (iOS 27+ / visionOS 27+) so secondary actions merge directly into the system overflow menu rather than becoming a nested ellipsis submenu. Keep single-purpose menus (e.g., Filter) as a `Menu` with a descriptive SF Symbol + `.visibilityPriority(.high)`.
- **Pinned trailing action**: reserve `.topBarPinnedTrailing` (iOS/visionOS 27+) for **at most one** indispensable action; it stays past overflow and moves to overflow only when search is active and room runs out.
- **Tight custom imagery**: apply `contentMarginsRemoved(_:)` (all 27+ platforms) to a `ToolbarItem` containing custom imagery so glass hugs the image instead of drawing an oversized pill; keep default margins on ordinary buttons.
- **Navigation-bar minimization (iOS-only explicit cases)**:
  - `.toolbarMinimizationBehavior(.onScrollDown, for: .navigationBar)` shrinks horizontal navigation bars (and integrated top tab bars) on downward scroll. Vertical Duo bars do not shrink. (Tab bar equivalent on iOS 26+: `.tabBarMinimizeBehavior(.onScrollDown)`.) [Minimization contract](https://developer.apple.com/documentation/swiftui/view/toolbarminimizationbehavior(_:for:))
  - `.toolbarMinimizationSafeAreaAdjustment(.disabled, for: .navigationBar)` keeps safe-area layout stable during minimization (e.g., media beneath the bar); default `.automatic` lets content reflow. [Safe-area contract](https://developer.apple.com/documentation/swiftui/view/toolbarminimizationsafeareaadjustment(_:for:))
  - `.toolbarMinimizationRestoration(.atScrollEdge, for: .navigationBar)` restores only at the scroll edge instead of on reverse scroll — **honored only for `.navigationBar` + `.onScrollDown`**, not `.onScrollUp` or other bars. [Restoration contract](https://developer.apple.com/documentation/swiftui/view/toolbarminimizationrestoration(_:for:))

## Adaptive Vertical Bars on iPhone Duo (iOS 27.1+)

Attach `.toolbar` to system containers (`NavigationStack`, `NavigationSplitView`, `TabView`) built with the iOS 27.1 SDK. In `NavigationSplitView`, only detail-column toolbar items migrate to the vertical bar; sidebar/content items stay above their columns.

- **Provide both title and icon** (`Button("Share", systemImage: "square.and.arrow.up", action: share)`): vertical bars show icons while overflow/accessibility use titles. Title-only and complex custom views stay horizontal by default.
- **Axis & compression policies**:
  - `.axisBehavior(.horizontalOnly)` sparingly when states must stay horizontal (retaining a top bar consumes height); `.axisBehavior(.verticalPreferred)` only when a custom view has a usable fixed-width vertical layout.
  - `.toolbarVerticalCompressionBehavior(.prefersToolbarItems)` keeps actions visible longer over tabs (default `.automatic` compresses actions first); use only when requested or when focused workflows require action visibility.
  - `.toolbarVerticalBehavior(.disabled)` — narrow opt-out only (e.g., single-Close sheet, bottom-heavy dialer/calculator, full-screen video player). Keep fixed; never toggle on transient state.
- **Do not confuse `@Environment(\.toolbarVerticalEdge)` with visibility**: it reports the system's **preferred edge in the current context** (follows device orientation, does **not** mirror in RTL) regardless of whether a vertical bar is currently shown. `nil` means vertical bars never appear in that context; non-`nil` is **not** an `isVerticalBarVisible` flag. [toolbarVerticalEdge](https://developer.apple.com/documentation/swiftui/environmentvalues/toolbarverticaledge)
- **Custom vertical toolbar item checklist** ([Tech Talk 111462](https://developer.apple.com/videos/play/tech-talks/111462/?time=607)):
  1. Fit a **fixed width** (flexible height) without losing essential label/accessible action semantics.
  2. Verify legibility over both the transparent default (no scroll-edge effect) and the **Reduce Transparency** accessibility background in light and dark modes.
  3. Remove fake horizontal spacing: flexible `ToolbarSpacer`s collapse to zero vertically, whereas fixed spacers retain minimum size and consume scarce vertical height.

## macOS Window Toolbar Appearance

Scene modifiers configure the window; toolbar view preferences propagate up to the nearest rendering container (place window-wide preferences on the root content of `WindowGroup`). Wrap macOS-only modifiers in `#if os(macOS)` for multiplatform targets.

| Requested Change | Modifier | Min macOS & Scope |
|---|---|---|
| Remove default title & subtitle without changing layout | `.toolbar(removing: .title)` | 15 (`.title` needs 15; `toolbar(removing:)` is 14); root view |
| Hide title while choosing unified layout | `.windowToolbarStyle(.unified(showsTitle: false))` | 11; scene |
| Hide title and titlebar backing (expose content) | `.windowStyle(.hiddenTitleBar)` | 11; scene |
| Hide bar background, keep title/actions | `.toolbarBackgroundVisibility(.hidden, for: .windowToolbar)` | 15; root view |
| Set custom bar background style | `.toolbarBackground(.black, for: .windowToolbar)` | 13; root view |
| Hide entire titlebar (may remove window controls!) | `.toolbarVisibility(.hidden, for: .windowToolbar)` | 15; root view |
| Reveal toolbar on full-screen hover | `.windowToolbarFullScreenVisibility(.onHover)` | 15 (`.onHover`/`.windowToolbar` macOS-only); root view |

- **Keep bar background and color scheme paired**: [`toolbarColorScheme(_:for:)`](https://developer.apple.com/documentation/swiftui/view/toolbarcolorscheme(_:for:)) applies **only while the bar's background is visible** — pair `.toolbarBackground(.black, for: .windowToolbar)`, `.toolbarBackgroundVisibility(.visible, for: .windowToolbar)`, and `.toolbarColorScheme(.dark, for: .windowToolbar)` together.
- **Separate bar background from item glass**: use `.sharedBackgroundVisibility(.hidden)` on an individual `ToolbarItem` to remove its glass pill without hiding the window titlebar backing; do not confuse `.toolbarBackgroundVisibility(.hidden, ...)` with a `.clear` style.
- Forcing non-automatic `.toolbarVisibility` disables the visibility toggle provided by `ToolbarCommands`. [toolbarVisibility contract](https://developer.apple.com/documentation/swiftui/view/toolbarvisibility(_:for:))

## Sources

- [Changing the shape of glass buttons in SwiftUI](https://livsycode.com/swiftui/changing-the-shape-of-glass-buttons-in-swiftui/)
- [ConcentricRectangle in SwiftUI](https://nilcoalescing.com/blog/ConcentricRectangleInSwiftUI/)
- [SwiftUI GlassEffectContainer](https://sarunw.com/posts/swiftui-glasseffectcontainer/)
- [Adaptive SwiftUI toolbars in iOS 27](https://nilcoalescing.com/blog/AdaptiveSwiftUIToolbarsInIOS27/)
- [Adapt custom toolbar views for iPhone Duo](https://sarunw.com/posts/adapt-custom-toolbar-views-for-iphone-duo/)
- [A guide to macOS window toolbar styles in SwiftUI](https://nilcoalescing.com/blog/AGuideToMacOSToolbarStylesInSwiftUI)
