# Accessibility, Human Interface Guidelines, and Assistive Access

**Use when**: Auditing or implementing VoiceOver, Voice Control, Dynamic Type, Reduce Motion, Differentiate Without Color, custom accessible controls, HIG-compliant SwiftUI layout/styling, or iOS/iPadOS Assistive Access scenes.
**Skip if**: Chart-specific accessibility or pattern fills ([charts-and-maps.md](charts-and-maps.md)), localization and RTL copy ([localization-and-translation.md](localization-and-translation.md)), or multi-display/foldable layout APIs ([adaptive-and-foldable-ui.md](adaptive-and-foldable-ui.md), [layout-geometry-and-margins.md](layout-geometry-and-margins.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## Interactive Controls, Tap Targets, and Voice Control

- **Use `Button`, not `onTapGesture`**: `Button` supplies VoiceOver traits, focus, and keyboard activation automatically. Reserve `onTapGesture` strictly for cases requiring tap location or tap count, and attach `.accessibilityAddTraits(.isButton)` when used.
- **Minimum hit target**: Enforce at least **44 × 44 pt** tap areas on iOS (expand small visuals with `.contentShape` / minimum frame).
- **Icon-only `Button` and `Menu`**: Always supply a text title alongside the icon (`Button("Add", systemImage: "plus", action: add)`, `Menu("Options", systemImage: "ellipsis.circle") { ... }`) so VoiceOver reads a meaningful name. Contexts like iOS toolbars hide text automatically; when a button or menu must stay visually icon-only elsewhere, apply `.labelStyle(.iconOnly)` rather than omitting the title.
- **Voice Control labels**: For controls with dynamic or verbose titles (e.g., `"AAPL $271.68"`), add `.accessibilityInputLabels(["Apple", "AAPL"])` so Voice Control users can activate them with short spoken names.

## Dynamic Type and Spatial Scaling

- **Prefer system text styles**: Use `.largeTitle`, `.title`, `.title2`, `.title3`, `.headline`, `.subheadline`, `.body`, `.callout`, `.footnote`, `.caption`, `.caption2` so typography scales automatically.
- **Dynamic Type-aware custom fonts**: Use `Font.custom(_:size:relativeTo:)` or `Font.custom(_:size:)` (scales relative to `.body`); avoid fixed-size fonts for readable content. On iOS 26+, `.font(.body.scaled(by:))` scales built-in styles proportionally without losing Dynamic Type.
- **Scale custom metrics**: Use `@ScaledMetric` (with `relativeTo:` when tracking a specific style) for custom icon sizes, avatar frames, or padding that should grow with text.
- **Read `@Environment(\.dynamicTypeSize)`** (not soft-deprecated `sizeCategory` / `ContentSizeCategory`) and check `dynamicTypeSize.isAccessibilitySize` to switch horizontal layouts to vertical arrangements at accessibility text sizes.

## Motion, Color, and System Environment Settings

- **Reduce Motion**: Read `@Environment(\.accessibilityReduceMotion)`. Replace large spatial motion, phase loops, or parallax transitions with opacity fades or static state indicators (see [animations-and-rendering.md](animations-and-rendering.md)).
- **Differentiate Without Color**: Read `@Environment(\.accessibilityDifferentiateWithoutColor)`. Never rely on color alone for status or categories—pair with icons, text, strokes, or patterns (for Swift Charts patterns, see [charts-and-maps.md](charts-and-maps.md)).

## Images, Traits, Grouping, and Custom Controls

### Images

- **Purely decorative assets**: Use `Image(decorative: "confetti")` so they are omitted from the accessibility tree.
- **Purely decorative SF Symbols or shapes**: Attach `.accessibilityHidden(true)`.
- **Informative images**: Attach a clear `.accessibilityLabel("Receipt")`—flag raw asset identifiers like `Image(.newBanner2026)` that produce unhelpful VoiceOver announcements.

### Traits and Disabled State

- Use `.accessibilityAddTraits` / `.accessibilityRemoveTraits` for dynamic state (e.g., `.isSelected`, `.isHeader`).
- Use `.disabled(true)` on non-interactive controls so VoiceOver announces "Dimmed" and disables activation.

### Element Grouping (`accessibilityElement(children:)`)

| Behavior | When to Use |
|---|---|
| `.combine` | Auto-join child labels into one VoiceOver stop (separated by commas), e.g. icon + title + count row. |
| `.ignore` | Replace children with a single hand-crafted `.accessibilityLabel(...)` / `.accessibilityValue(...)` for clean phrasing. |
| `.contain` | Semantic container (e.g., custom tab bar) whose label is announced when focus enters/exits while children remain individually navigable. |

### Custom Controls

- **Increment/decrement controls** (custom steppers, page controls): Combine `.accessibilityElement()`, `.accessibilityValue(...)`, and `.accessibilityAdjustableAction { direction in ... }`.
- **Native-equivalent wrappers**: Use `.accessibilityRepresentation { Toggle(label, isOn: $isOn) }` when a custom view mirrors a standard control's semantics.
- **Label-content pairing**: Link separated labels and controls via `.accessibilityLabeledPair(role: .label | .content, id:in:)` with a shared `@Namespace`.

## HIG-Aligned Adaptive Design and Standard Styling

- **Never rely on `UIScreen.main`**: Deprecated in iOS 26 and invalid on multi-display/foldable devices (such as iPhone Duo). Use `containerRelativeFrame()`, `visualEffect()`, or `GeometryReader` for available space, and `@Environment(\.displayScale)` for pixel scale.
- **Flexible frames & `ViewThatFits`**: Avoid fixed widths/heights that clip longer translations, large Dynamic Type, or narrow windows. Offer ordered layouts with `ViewThatFits` (e.g., horizontal row falling back to vertical stack).
- **Concentric corners (iOS 26+)**: Use `ConcentricRectangle()` for shapes flush against screen or sheet boundaries so corners match device/container geometry (including asymmetric corners on foldable outer displays); keep `.rect(cornerRadius:)` for interior elements.
- **Feature parity across size classes**: Never remove features or controls in compact size classes (folding a device must not drop capabilities—adapt presentation instead; see [adaptive-and-foldable-ui.md](adaptive-and-foldable-ui.md)).
- **Adaptive defaults vs design tokens**: Prefer SwiftUI's adaptive system defaults for padding and stack spacing rather than scattering hard-coded magic numbers. When an app defines custom design tokens (spacing, radii, brand colors, timings), centralize them in a shared namespace/enum and scale text-adjacent metrics with `@ScaledMetric`.
- **System components & styles**:
  - Use `ContentUnavailableView` for empty/error states, and bare `ContentUnavailableView.search` inside `searchable()` (automatically includes the active search query).
  - Prefer `Label` over `HStack` for icon-and-text pairs.
  - Wrap `Form` controls like `Slider` in `LabeledContent` (and use `LabeledContent` with a custom `LabeledContentStyle` for consistent title-value rows).
  - Prefer hierarchical foreground styles (`.secondary`, `.tertiary`) over manual `.opacity(...)`, and SwiftUI `Color` / asset colors over `UIColor`.

## Assistive Access (iOS / iPadOS)

Assistive Access provides a streamlined experience for people with cognitive disabilities; enlarging fonts alone is insufficient ([Apple integration guide](https://developer.apple.com/documentation/accessibility/optimizing-your-app-for-assistive-access), [WWDC25 238](https://developer.apple.com/videos/play/wwdc2025/238/)).

| Goal | Configuration & Minimum Version |
|---|---|
| Dedicated, focused UI with Assistive Access control styling | iOS/iPadOS 26+: Set Info.plist [`UISupportsAssistiveAccess`](https://developer.apple.com/documentation/bundleresources/information-property-list/uisupportsassistiveaccess) = `YES` and add an [`AssistiveAccess`](https://developer.apple.com/documentation/swiftui/assistiveaccess) scene alongside `WindowGroup`. |
| Expand existing suitable UI to full available space | iOS/iPadOS 17+: Set Info.plist [`UISupportsFullScreenInAssistiveAccess`](https://developer.apple.com/documentation/bundleresources/information-property-list/uisupportsfullscreeninassistiveaccess) = `YES`. Runs normal UI above the system Back button (preserve safe areas). |
| Small contextual UI adjustment | iOS/iPadOS 18+: Read [`@Environment(\.accessibilityAssistiveAccessEnabled)`](https://developer.apple.com/documentation/swiftui/environmentvalues/accessibilityassistiveaccessenabled) (introduced in iOS 18, after the iOS 17 feature). |

### Scene Structure and Previewing

`AssistiveAccess` is active only on iOS/iPadOS (its declaration elsewhere does not provide this mode). Pass models and environment dependencies explicitly to the `AssistiveAccess` root—modifiers attached to `WindowGroup`'s content do **not** propagate across scenes.

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView(showsDetails: true)
        }
        AssistiveAccess {
            ContentView(showsDetails: false)
        }
    }
}

#Preview(traits: .assistiveAccess) {
    ContentView(showsDetails: false)
}
```

- [`PreviewTrait.assistiveAccess`](https://developer.apple.com/documentation/developertoolssupport/previewtrait/assistiveaccess) (Xcode 26+ / iOS 26+; no-op on other platforms) previews Assistive Access control styling only—it does not verify Info.plist keys, scene activation, or the system Back button.
- Design the focused scene around a small set of core tasks, visible controls (avoid hidden gestures), and interactions without time pressure.

*Verification notes*: `AssistiveAccess` scene, `PreviewTrait.assistiveAccess`, and `accessibilityAssistiveAccessEnabled` availability gates were verified by Swift 6 typechecking on Xcode 27.1 / iPhoneOS 27.1 SDK; actual scene activation, VoiceOver focus order, and cognitive usability require simulator/device testing.

## Sources

- https://fatbobman.com/en/weekly/issue-158/
