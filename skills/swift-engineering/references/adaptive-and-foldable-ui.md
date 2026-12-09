# Adaptive, Resizable, and Foldable UI (iPad & iPhone Duo)

**Use when**: Designing resizable iPad/macOS windows, adapting apps for iPhone Duo (outer/inner displays, folds, cameras), building two-column card reflows, tuning `ArrangementView` splits/overlays, querying `reservedRegions`, or choosing Duo sheet placements.
**Skip if**: Sizing individual cards, fixing truncation, alignment guides, or system margins ([layout-geometry-and-margins.md](layout-geometry-and-margins.md)); configuring vertical toolbars, overflow menus, or Liquid Glass ([liquid-glass-and-toolbars.md](liquid-glass-and-toolbars.md)); configuring `NavigationSplitView` or `TabView` navigation ([navigation-sheets-and-focus.md](navigation-sheets-and-focus.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

> **SDK & Beta Boundary**: On iPhone Duo, Xcode 26 builds run in a conventional iPhone-shaped compatibility area; Xcode 27.0 expands inner-display support; Xcode 27.1 enables the full display, vertical bars, `ArrangementView`, `reservedRegions`, and `onHingeChange`. Rebuilding with the 27.1 SDK is required — runtime `#available` alone does not opt an older-SDK binary into Duo vertical-bar adaptation. Keep deployment targets unchanged, gate iOS 27.0 / 27.1 APIs behind `#available`, and preserve equivalent earlier-OS fallbacks. [Preparing your app for iPhone Duo](https://developer.apple.com/documentation/technologyoverviews/preparing-your-app-for-iphone-duo)

## Size Classes, Resizability, and Continuity

Treat window dimensions as continuously variable. Opening, closing, rotating, partially folding, Split View multitasking, and pinned video all resize the same scene without relaunching the app or changing `scenePhase`. With two windows open, closing Duo keeps the most recently used window active and backgrounds the other (background-save logic must handle that transition).

- **Read size classes near the layout decision**: use `@Environment(\.horizontalSizeClass)` and `verticalSizeClass` in the consuming `View`/`ViewModifier` (or `context.environment.horizontalSizeClass` inside `UIViewRepresentable` / `UIViewControllerRepresentable`). Never cache size classes in `App`, `Scene`, or models.
- **Test `== .regular` for expanded layouts**: size classes are optional; `!= .compact` misclassifies `nil` as spacious.
- **Flag forced overrides**: `.environment(\.verticalSizeClass, .regular)` blocks descendants from adapting to real window changes; review before keeping.
- **Do not rely on orientation or idiom for layout**: iPhone Duo identifies as `.phone`, yet its inner display supplies regular width and height and ignores portrait-only orientation locks (so portrait-only apps still get regular width and landscape on the inner display). Replace idiom checks with size classes **only** when the question is available space — preserve genuine platform or product-capability checks (SwiftUI exposes no idiom environment value).
- **Preserve identity and state across resizes**: do not swap self-adapting containers (`TabView`, `NavigationSplitView`) across a size-class branch. When branching between genuinely different hierarchies, keep selections and navigation paths above the branch, or switch `AnyLayout` (`VStackLayout` / `HStackLayout`) to keep child `@State` alive. Observe `onChange(of: horizontalSizeClass)` rather than every `geometry.size` step for breakpoint transitions.
- **Account for short, wide, and asymmetric spaces**: iPhone Duo's outer display is broader and considerably shorter than conventional iPhones — wrap fixed-fit screens (onboarding, paywalls, account setup) in scrolling or `ViewThatFits`. At wide sizes, cap long-form prose with `.frame(maxWidth:)`. Never assume opposite safe-area or margin values are symmetric (cameras and vertical bars are asymmetric).

## Choose the Duo Technique by Screen Structure

Classify the screen before reaching for `ArrangementView` or `reservedRegions`. Check in order:

1. **Rows push further screens** (settings, mailboxes, folders): use `NavigationSplitView` — needs no Duo-specific code and scales to iPad/macOS. See [navigation-sheets-and-focus.md](navigation-sheets-and-focus.md).
2. **Cards or feed in one `ScrollView`** (dashboards, collections): reflow into two columns when width allows, placing the gutter over a vertical fold (do not split at a horizontal fold).
3. **Two peer regions without navigation** (media + controls, canvas + notes): use `ArrangementView` with `.split` (or `.overlay` for foreground/background) on iOS 27.1+, outside any scroll view.
4. **Content + supplementary queue or panel**: keep a compact persistent bar that pushes the full view (mini-player pattern), or use `.inspector(isPresented:)` (trailing column at regular width, sheet at compact width). Attach `.inspector` **around** `NavigationStack`, never on a pushed screen (in Xcode 27.1 that broke pushes and placed full-bleed content under the inspector).
5. **Custom edge-to-edge chrome only**: query `GeometryProxy.reservedRegions(kind:)` directly.

System containers (`NavigationStack`, `NavigationSplitView`, `TabView`, sheets, alerts, menus, `List`, `ScrollView`) already adapt around folds and cameras. Never displace continuously scrolling articles, feeds, documents, or lists merely because a fold exists.

For `TabView` sidebar conversion on wide iPhone / Duo inner displays (iOS 27+), combine `.tabViewStyle(.sidebarAdaptable)` with `.defaultTabBarPlacement(.sidebar)` (conversion is not automatic on iPhone). For vertical bars and `toolbarVerticalEdge`, see [liquid-glass-and-toolbars.md](liquid-glass-and-toolbars.md).

## Two-Column Reflow for Card Screens

Do not simply stretch a single-column compact layout on wide screens ([HIG: Designing for iPhone Duo](https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo)). For a scrolling card screen, build a custom `Layout` reading each child's column from a `LayoutValueKey` (exposed via a small `.column(_:)` modifier); children without a column span full width.

- Switch between the custom layout and `VStackLayout` via `AnyLayout` when cards own `@State` so state survives resizing; a plain branch is fine when state lives above cards and preserves a compact `LazyVStack`.
- Use explicit column assignment (masonry) for variable-height cards, or a row-major grid proposing the row's tallest height to both cells for uniform cards (opt-in via `frame(maxHeight: .infinity)` before the card background).
- Keep reading and VoiceOver order equal to single-column order, keep accessibility Dynamic Type sizes in a single column, and reduce column counts in nested grids (each column is narrower than a compact screen).
- Under Swift 6 default `MainActor` isolation, mark `LayoutValueKey` types and helpers called from `Layout` methods `nonisolated`.

## Two-Region Arrangements (`ArrangementView`, iOS 27.1+)

Use [`ArrangementView`](https://developer.apple.com/documentation/swiftui/arrangementview) for a custom primary/secondary pair when system navigation/presentation containers do not fit (not as a general replacement for stacks).

- [`.arrangementViewStyle(.split)`](https://developer.apple.com/documentation/swiftui/splitarrangementviewstyle): side-by-side or stacked peer regions without obscuring either. Use `.split.axes(.horizontal)` / `.vertical` only when content requires restricting direction; if the allowed axis cannot fit (e.g., closed Duo landscape), only the primary view is shown — **always keep an alternate route to essential secondary content**. [Allowed axes](https://developer.apple.com/documentation/swiftui/splitarrangementviewstyle/axes(_:))
- `.arrangementViewStyle(.overlay)`: layers primary above secondary and separates them across a partial fold.
- **Nesting rules**: keep `NavigationStack` and `TabView` **outside** `ArrangementView`; each region owns its own scrolling. Never place `ArrangementView` inside `List` or `ScrollView`. Treat combining `ArrangementView` with `NavigationSplitView` in either direction conservatively (avoid nesting them in Xcode 27.1 beta; prefer `NavigationSplitView` alone when navigation columns suffice).
- **State stability**: prefer keeping one arranged branch on the flat inner display and varying only the split axis rather than swapping `ArrangementView` for another container (which drops playback/slider state). Own persistent state above the branch, and set accessibility sort priorities when visual order differs from logical order.

### Split Sizing Inputs and Priority

Choose **one** sizing strategy per tuned region (do not layer modifiers and rely on undocumented precedence). Size against the arrangement's container area, not physical screen percentages.

| Need | Modifier | Behavior & Priority Rule |
|---|---|---|
| Share of available space | [`splitArrangementLayoutRatio(_:)`](https://developer.apple.com/documentation/swiftui/view/splitarrangementlayoutratio(_:)) or [axis-specific overload](https://developer.apple.com/documentation/swiftui/view/splitarrangementlayoutratio(minhorizontal:idealhorizontal:maxhorizontal:minvertical:idealvertical:maxvertical:)) | Highest `layoutPriority` region takes its ratio first (clamped to remainder); if ratios under-fill the container, highest priority grows to fill. |
| Point range on active axis | [`splitArrangementLayoutSize(minWidth:idealWidth:maxWidth:minHeight:idealHeight:maxHeight:)`](https://developer.apple.com/documentation/swiftui/view/splitarrangementlayoutsize(minwidth:idealwidth:maxwidth:minheight:idealheight:maxheight:)) | Width bounds apply only to horizontal splits; height bounds only to vertical splits. Higher priority gets clamped ideal size first. |
| Prefer content ideal size | [`splitArrangementFixedLayoutSize(horizontal:vertical:)`](https://developer.apple.com/documentation/swiftui/view/splitarrangementfixedlayoutsize(horizontal:vertical:)) | Preference (not unshrinkable); arrangement may still compress based on `layoutPriority`. |

Give the region whose preference should lead an explicit higher `layoutPriority(_:)` instead of assuming equal-priority tie-breaking. Inside regions, read [`@Environment(\.splitArrangementAxis)`](https://developer.apple.com/documentation/swiftui/environmentvalues/splitarrangementaxis) (`nil` outside a split) or `@Environment(\.overlayArrangementZIndex)` (`1` overlaid, `0` separated across fold); neither indicates whether the other child is hidden. Use `overlayArrangementEdge` to tune overlay placement.

```swift
struct SplitSizingEditor: View {
    @State private var text = ""

    var body: some View {
        NavigationStack {
            Group {
                if #available(iOS 27.1, *) {
                    ArrangementView {
                        editor
                    } secondary: {
                        details
                            .splitArrangementLayoutRatio(idealHorizontal: 0.3, idealVertical: 0.25)
                            .layoutPriority(1)
                    }
                    .arrangementViewStyle(.split)
                } else {
                    editor
                }
            }
            .navigationTitle("Draft")
        }
    }

    private var editor: some View {
        VStack(alignment: .leading) {
            TextEditor(text: $text).accessibilityLabel("Draft text")
            NavigationLink("Document details") { details.navigationTitle("Document details") }
        }
        .padding()
    }

    private var details: some View {
        ScrollView {
            VStack(alignment: .leading, spacing: 12) {
                Text("Document details").font(.headline)
                Text("Characters: \(text.count)")
            }
            .frame(maxWidth: .infinity, alignment: .leading)
            .padding()
        }
    }
}
```

## Reserved Regions, Displacement, and Hinge Effects (iOS 27.1+)

Query `GeometryProxy.reservedRegions(kind:options:layoutDirectionBehavior:)` only for custom edge-to-edge UI or manually placed controls that system containers cannot handle.

- **`.division`**: separates bounds into usable areas (active inner fold). Move or resize a coherent element into one area rather than spanning the divider.
- **`.occlusion`**: smaller obstructed frame where touches are suppressed (outer camera is always active; inner FaceTime camera is active only during use). Keep visible/interactive controls clear.
- **`isActive` and `.includeInactive`**: Apple's docs disagree on whether a default query includes inactive regions — **never rely on the default**. Always inspect `isActive` before displacing content, and pass `options: .includeInactive` when anticipating a region (note: inactive divisions can have a zero-sized frame).
- **Custom layout fold gutter**: call `onGeometryChange` on the laid-out view so region frames share its coordinate space (transform is `@Sendable`, return `Equatable & Sendable`, `nonisolated` under default `MainActor` isolation). Keep only vertical divisions (`height > width`) for column layouts; query `.includeInactive` so columns don't jump while folding (fall back to even split for zero-sized frame, widen gutter only while `isActive`). For grids, prefer an even column count whenever a division exists (even inactive) and size each side separately while active since margins can be asymmetric.
- **RTL mirroring**: `layoutDirectionBehavior` defaults to `.mirrors` — keep the default for UI content; override only when coordinates represent physical hardware placement and document why.
- **Displacement heuristics**: move the smallest coherent group, keep related controls together, and avoid large jumps. In book pose, trailing placement aids closing continuity; in tabletop pose, upper suits viewing and lower suits touch controls. Treat these as heuristics, not pose-specific feature gates.
- **`onHingeChange` is for optional effects, never layout**: `DeviceHingeContext.hinge` is optional (reset effect state when `nil` or `.partiallyOpen` ends). Angles run from `180` (open) to `0` (closed), currently 1° granularity (system policy may change).
- **Scene accessories**: the outer display cannot host simultaneous app content while open except during camera capture. Sync enablement with `onAvailabilityChange`, disable unavailable controls, and handle failed requests instead of inferring availability from pose.

## Sheet Placement on Wide Displays and Duo (iOS 27.0+)

Prefer system sheets with `presentationDetents()`, popovers, and alerts — they automatically avoid folds (custom `ZStack` sheets do not). Use [`presentationPlacement(_:)`](https://developer.apple.com/documentation/swiftui/view/presentationplacement(_:)) (iOS 27.0+, sheets only) **inside the sheet's content closure** when keeping presenting content visible matters (`.automatic`, `.center`, `.leading`, `.trailing`).

| Duo Sheet Context | Default Bar Direction |
|---|---|
| Outer display (with toolbar content) | Vertical |
| Inner display, `.center` or `.leading` | Horizontal |
| Inner display, `.trailing` | Vertical |

```swift
.sheet(isPresented: $isGuidePresented) {
    if #available(iOS 27.0, *) {
        ReadingGuideSheet().presentationPlacement(.trailing)
    } else {
        ReadingGuideSheet()
    }
}
```

Do not hardcode `.presentationDetents([.large])` as a default workaround (that was a beta-specific observation, not a documented placement requirement), and do not compute sheet offsets from hinge angles. Keep semantic toolbar actions (e.g., `.cancellationAction`) and opt out of vertical sheet bars via `.toolbarVerticalBehavior(.disabled)` (iOS 27.1+) only when a single close control would waste more width than a horizontal bar (see [liquid-glass-and-toolbars.md](liquid-glass-and-toolbars.md)).

## Verifying Resizable and Foldable Layouts

`simctl` cannot fold or rotate the iPhone Duo simulator. Use Xcode's Device Hub manually, [RocketSim](https://www.rocketsim.app) CLI (`rocketsim duo pose closed|book|open`, `rocketsim duo hinge`), and Xcode Previews. Verify:

- Both displays (outer + inner), fully open and partially folded (book & tabletop), all rotations, Split View on both sides, and RTL.
- Continuous extremes: narrowest, widest, shortest, tallest, and roughly square windows — check for clipped controls, sprawling text, and reachable dismiss actions.
- State explicitly which poses/rotations were not exercised if automated tooling is unavailable.

## Sources

- [Get ready for iPhone Duo](https://developer.apple.com/iphone-duo/) · [Preparing your app](https://developer.apple.com/documentation/technologyoverviews/preparing-your-app-for-iphone-duo) · [HIG: Designing for iPhone Duo](https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo)
- Apple Tech Talks: [Prepare your app (111461)](https://developer.apple.com/videos/play/tech-talks/111461/), [Raise the bar (111462)](https://developer.apple.com/videos/play/tech-talks/111462/), [Strike a pose (111463)](https://developer.apple.com/videos/play/tech-talks/111463/), [Multiple displays & scenes (111464)](https://developer.apple.com/videos/play/tech-talks/111464/), [Sheet behavior & fold avoidance (111466)](https://developer.apple.com/videos/play/tech-talks/111466/?time=516)
- [ArrangementView split & overlay](https://nilcoalescing.com/blog/ArrangementViewInSwiftUISplitAndOverlayLayoutsForIPhoneDuo) · [splitArrangementLayoutRatio](https://sarunw.com/posts/splitarrangementlayoutratio/) · [Presentation placement](https://sarunw.com/posts/presentation-placement-on-iphone-duo/) · [Sheets on Duo](https://nilcoalescing.com/blog/PresentingSwiftUISheetsOnIPhoneDuo/) · [Sheets & fold avoidance](https://sarunw.com/posts/sheets-and-fold-avoidance-on-iphone-duo)
