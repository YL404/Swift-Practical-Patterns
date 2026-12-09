# Modern SwiftUI APIs & Soft-Deprecations

**Use when**: Selecting current SwiftUI APIs for new code, migrating soft-deprecated symbols (`deprecated: 100000.0`), or checking iOS 26 vs. iOS 27 / Xcode 27 / iOS 27.1 availability boundaries.
**Skip if**: You need deep patterns for Liquid Glass & iOS 27 toolbars → [liquid-glass-and-toolbars.md](liquid-glass-and-toolbars.md); state & `@Observable` → [state-and-observation.md](state-and-observation.md); lists, scroll & drag → [lists-scroll-and-drag.md](lists-scroll-and-drag.md); navigation, sheets & focus → [navigation-sheets-and-focus.md](navigation-sheets-and-focus.md); foldable/adaptive layouts → [adaptive-and-foldable-ui.md](adaptive-and-foldable-ui.md); `WebView`/`Document` → [document-and-webkit-apps.md](document-and-webkit-apps.md); `@Animatable` → [animations-and-rendering.md](animations-and-rendering.md); text/assets/`AsyncImage` → [text-symbols-and-assets.md](text-symbols-and-assets.md).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## Soft-Deprecation Policy & Strict Scoping Rule

Many older SwiftUI declarations carry `@available(..., deprecated: 100000.0)` in SDK headers. Xcode suppresses warnings for them, so a clean build does not confirm modern API usage—inspect the source and SDK headers when status is unclear. Because these symbols still compile and work, treat them as **informational**, not urgent.

**Scoping rule (mandatory)**:
- Scope all soft-deprecation notes strictly to the **view(s) you are directly modifying**. Never flag, mention, or offer *"while I'm here, want me to migrate `OtherView`?"* for untouched views in the same file. This takes precedence over general prompts asking for "observations" or "other notes."
- **New code**: Never introduce a soft-deprecated API.
- **Review / refactor / modernize**: Report soft-deprecated APIs in the reviewed scope as informational improvements with their modern replacement.
- **Feature / bugfix**: Keep existing soft-deprecated APIs in the edited view intact to avoid unexpected diffs and behavioral regressions (e.g. swapping `NavigationView` for `NavigationStack` during a search fix). At most add a brief one-line offer to migrate the edited view in a separate follow-up.

## Essential Modern Replacements (Baseline through iOS 18)

| Legacy / Soft-Deprecated | Modern Replacement | Notes / Gotchas |
|---|---|---|
| `foregroundColor(_:)` | `foregroundStyle(_:)` | Supports hierarchical/material styles |
| `accentColor(_:)` | `tint(_:)` | Set asset catalog AccentColor for app default |
| `cornerRadius(_:)` | `clipShape(.rect(cornerRadius:))` | On iOS 26+, use `.rect(corners: .concentric)` / `ConcentricRectangle` to match container corners |
| `colorScheme(_:)` | `.environment(\.colorScheme, .light/.dark)` | **Do not blindly use `preferredColorScheme(_:)`**: it affects the entire screen/sheet, whereas `.environment` preserves the view-and-descendants scope |
| `overlay(_:alignment:)` / `background(_:alignment:)` / `mask(_:)` | Trailing-closure `overlay(alignment:content:)` / `background` / `mask` | Style overloads (`.background(.indigo, in:)`) stay current; builder closures also fix Xcode 27 `blendMode` ambiguity |
| `edgesIgnoringSafeArea(_:)` / `frame()` | `ignoresSafeArea(_:edges:)` / explicit `frame(width:height:...)` | — |
| `navigationBarTitle(_:)` / `navigationBarItems(...)` | `navigationTitle(_:)` / `toolbar { ToolbarItem(...) }` | Prefer semantic placements (`.cancellationAction`, `.confirmationAction`, `.primaryAction`), or `.topBarLeading`/`.topBarTrailing` over `.navigationBarLeading`/`.navigationBarTrailing` |
| `navigationBarHidden(_:)` / `toolbar(_:for:)` visibility | `toolbarVisibility(_:for:)` | iOS 18+; keep old modifier in pre-iOS 18 fallback |
| `toolbarBackground(_:for:)` visibility overload | `toolbarBackgroundVisibility(_:for:)` | iOS 18+; keep `toolbarBackground` when supplying a style |
| `navigationBarTitleDisplayMode(_:)` | `toolbarTitleDisplayMode(_:)` | Cross-platform + `.inlineLarge` (old API not deprecated; `.large` n/a macOS/tvOS, `.inlineLarge` n/a tvOS/watchOS) |
| `NavigationView` / `navigationViewStyle(_:)` | `NavigationStack` / `NavigationSplitView` | Pair with `NavigationLink(value:)` + `navigationDestination(for:)` |
| Eager `NavigationLink(destination:)` | Value-based or closure destination | SDK 27 soft-deprecated |
| `actionSheet` / `alert(isPresented:content:)` / `alert(item:content:)` | `confirmationDialog(_:isPresented:actions:message:)` / `alert(_:isPresented:presenting:actions:message:)` | Prefer Xcode 27 `alert(_:item:)` / `confirmationDialog(_:item:)` (back-deploys to iOS 15+) → [navigation-sheets-and-focus.md](navigation-sheets-and-focus.md) |
| `PresentationMode` / `\.presentationMode` | `@Environment(\.dismiss)` / `\.isPresented` | — |
| `ContentSizeCategory` / `\.sizeCategory` | `DynamicTypeSize` / `\.dynamicTypeSize` | See [accessibility-and-hig.md](accessibility-and-hig.md) |
| `autocapitalization(_:)` / `disableAutocorrection(_:)` | `textInputAutocapitalization(_:)` (`.never`) / `autocorrectionDisabled(_:)` | — |
| `TextField` `onEditingChanged`/`onCommit`, `SecureField(onCommit:)` | `focused(_:equals:)` + `onSubmit(of:_:)` | — |
| `Section(header:footer:content:)` positional | `Section { } header: { } footer: { }` | Single-title `Section("Title") { }` remains current |
| `accessibility(label:)` etc. | `.accessibilityLabel()`, `.accessibilityHint()`, etc. | Dedicated modifiers |
| `animation(_:)` (no value) | `animation(_:value:)` | Back-deploys to iOS 13 |
| `AnimatableModifier` | Direct `Animatable` conformance or `@Animatable` (iOS 26+) | See [animations-and-rendering.md](animations-and-rendering.md) |
| `PreviewProvider` / `previewLayout` / `previewDevice` | `#Preview` + traits (`.sizeThatFitsLayout`) + `@Previewable` (iOS 18+) | Pick device in Xcode canvas → [previews-and-xcode-workflows.md](previews-and-xcode-workflows.md) |
| `onTapGesture()` | `Button` | Keep `onTapGesture` only when tap count or location is needed |
| `ScrollView(..., showsIndicators:)` | `ScrollView { }` + `.scrollIndicators(_:axes:)` | — |
| `searchable(..., suggestions:)` inline | `searchable(...)` + `.searchSuggestions { }` | — |
| `UIPasteboard.general` (user paste UI) | `PasteButton` | Avoids system paste prompts; keep `UIPasteboard` only for programmatic/non-`Transferable` access |
| `ObservableObject` / `@StateObject` / `@ObservedObject` | `@Observable` + `@State` / `@Bindable` | Add explicit `import Combine` if `ObservableObject` is unavoidable |
| `onChange(of:perform:)` (1-param) | `onChange(of:initial:_:)` (0- or 2-param) | Capture lists see the *new* value → [state-and-observation.md](state-and-observation.md) |
| `UIImpactFeedbackGenerator` / `UISelectionFeedbackGenerator` / `UINotificationFeedbackGenerator` | `sensoryFeedback(_:trigger:)` | Supports conditional `{ old, new in }` transition closure |
| `MagnificationGesture` / `RotationGesture` | `MagnifyGesture` / `RotateGesture` | Read `value.magnification` / `value.rotation` |
| `focusable(_:onFocusChange:)` | `focusable(_:)` / `focusable(_:interactions:)` | — |
| `coordinateSpace(name:)` / `CoordinateSpace` overloads | `.coordinateSpace(.named(...))` / `CoordinateSpaceProtocol` | Applies to `SpatialTapGesture`, `onTapGesture`, `onContinuousHover`, `frame(in:)` |
| `Color.cgColor` / `Color(_:)` UIKit/AppKit/CG | `color.resolve(in: env).cgColor` / `Color(uiColor:)` / `Color(nsColor:)` / `Color(cgColor:)` | `Color.cgColor` returns `nil` for dynamic/asset colors |
| `tabItem(_:)` / legacy `TabView(selection:content:)` | `Tab` API (`TabContentBuilder`) | Cannot mix `Tab(role:)` with `.tabItem()`; iOS 18.4+ uses typed `TabViewCustomization` (`customization[section:].tabOrder`, `[tab:].sidebarVisibility`, `.resetTabOrder()`) |
| Manual `EnvironmentKey` / `FocusedValueKey` | `@Entry` macro | Back-deploys via Xcode 16+; keep defaults stable & closure-free → [environment-and-view-structure.md](environment-and-view-structure.md) |
| `Text + Text` / `"Prefix " + str` | `Text("\(styled1)\(styled2)")` / `Text("Folder: \(name)")` | Preserves localization keys; use `^[\(n) person](inflect: true)` for automatic grammar agreement |

**Layout & geometry notes**:
- Prefer `containerRelativeFrame()`, `visualEffect()`, `onGeometryChange(for:of:action:)`, or `Layout` over `GeometryReader` for sizing and scroll effects; rely on SwiftUI's safe areas and `safeAreaInset()` / `safeAreaBar()` (iOS 26+) / `safeAreaPadding()`. `GeometryReader` is **not** deprecated and remains required for measurement-driven layouts and iOS 27.1+ `reservedRegions` (do not flag that usage).
- Shapes support chained `.fill(...).stroke(...)` directly (iOS 17+); no `.overlay` workaround needed.
- Prefer generated asset symbols (`Image(.avatar)`) when enabled in the project.

## iOS 26 / macOS 26 Additions

- **Liquid Glass, Toolbars & Edges**: `glassEffect`, `GlassEffectContainer`, `ToolbarSpacer`, `searchToolbarBehavior(.minimize)` → [liquid-glass-and-toolbars.md](liquid-glass-and-toolbars.md). Use `scrollEdgeEffectStyle(_:for:)` instead of custom toolbar background hacks, `backgroundExtensionEffect()` for edge-extending blurred artwork behind sidebars, and default Liquid Glass sheet material instead of `presentationBackground(_:)`.
- **Tab Bar**: `tabBarMinimizeBehavior(.onScrollDown)`, `tabViewBottomAccessory` (adapting via `@Environment(\.tabViewBottomAccessoryPlacement)`), and `Tab(role: .search)` (separates and morphs into a search field).
- **Zoom Presentations**: Attach `.matchedTransitionSource(id:in:)` directly on buttons or `ToolbarItem`/`ToolbarContent` and `.navigationTransition(.zoom(sourceID:in:))` on the presented sheet root (verified against Xcode SDK headers).
- **Controls**: `.controlSize(.extraLarge)`, concentric shapes (`ConcentricRectangle` / `.clipShape(.rect(corners: .concentric))`), and `Slider` with `ticks:` (`SliderTick`) + `neutralValue:` / `enabledBounds:` initializer parameters (verified against Xcode SDK headers).
- **Rich Text & WebKit**: `TextEditor(text: $attributedString)` for `AttributedString` editing → [text-symbols-and-assets.md](text-symbols-and-assets.md); native `WebView` + `WebPage` (`import WebKit`) replacing hand-wrapped `WKWebView` → [document-and-webkit-apps.md](document-and-webkit-apps.md).
- **Animations**: `@Animatable` + `@AnimatableIgnored` (keep manual `AnimatableValues` when clamping/normalization is needed) → [animations-and-rendering.md](animations-and-rendering.md).
- **Collections & Drag/Drop**: Direct `ForEach(items.enumerated(), id: \.element.id)` (OS 26+ `RandomAccessCollection` conformance; keep `Array(...)` on pre-OS 26 deployment targets). Migrate location/`isTargeted` `dropDestination` to `dropDestination(for:isEnabled:action:)` receiving `DropSession` and returning `Void` (iOS/macOS/visionOS 26+); use `dragContainer` / `onDragSessionUpdated` → [lists-scroll-and-drag.md](lists-scroll-and-drag.md).
- **Image Playground (26.4+)**: `imagePlaygroundOptions(_:)` with `ImagePlaygroundOptions.Personalization` replaces `imagePlaygroundPersonalizationPolicy(_:)`.
- **Scene Bridging**: UIKit/AppKit lifecycle apps can request SwiftUI scenes (`MenuBarExtra`, `ImmersiveSpace`) via `UIApplication.shared.activateSceneSession(for:errorHandler:)`.

## iOS 27 / Xcode 27 & iOS 27.1+ Additions and Soft-Deprecations

### Toolchain-Level Features (Xcode 27+, Back-Deployed)

- **`@State` macro**: Private inline defaults defer allocation across Observation-era OSes → [state-and-observation.md](state-and-observation.md).
- **`@ContentBuilder`**: Unified builder name (no minimum OS; `@ViewBuilder` remains valid) → [environment-and-view-structure.md](environment-and-view-structure.md).
- **`ForEach` inside `toolbar()`**: Generates toolbar items directly (works back to iOS 16 without `#available`).
- **Item-driven alerts/dialogs**: `alert(_:item:actions:message:)` and `confirmationDialog(_:item:titleVisibility:actions:message:)` (back-deploys to iOS 15+, or iOS 16+ for `LocalizedStringResource`) → [navigation-sheets-and-focus.md](navigation-sheets-and-focus.md).
- **`ToolbarItem.hidden(_:)`**: Requires **Xcode 27.2+ and iOS 26.4+** (unavailable in Xcode 27.1; do not recommend there).

### iOS 27 / macOS 27 Runtime Additions

- **Status Bar**: `toolbarVisibility(_:for: .statusBar)` replaces `statusBarHidden(_:)` / `statusBar(hidden:)` on iOS 27+ (iOS-only; remove `statusBarHidden` on visionOS; retain old API for pre-iOS 27 targets).
- **Toolbars**: `ToolbarOverflowMenu`, `visibilityPriority`, `.topBarPinnedTrailing`, `toolbarMinimizationBehavior(.onScrollDown, for: .navigationBar)`, `contentMarginsRemoved()` → [liquid-glass-and-toolbars.md](liquid-glass-and-toolbars.md).
- **Collections & Navigation**: `reorderable()` / `reorderContainer` and `swipeActionsContainer()` → [lists-scroll-and-drag.md](lists-scroll-and-drag.md); `AnyNavigationTransition` / `.crossFade` and `defaultTabBarPlacement(_:)` / `\.isTabViewSidebarAvailable` → [navigation-sheets-and-focus.md](navigation-sheets-and-focus.md).
- **Documents & Remote Images**: `Document` (`ReadableDocument` / `WritableDocument`) replacing `FileDocument` / `ReferenceFileDocument` → [document-and-webkit-apps.md](document-and-webkit-apps.md); `AsyncImage` automatic HTTP caching, `AsyncImage(request:)`, `asyncImageURLSession()` → [text-symbols-and-assets.md](text-symbols-and-assets.md).

### Additional SDK 27 Soft-Deprecated Families

| Soft-Deprecated (SDK 27) | Replacement |
|---|---|
| `MenuButton`, `MenuButtonStyle`, legacy pull-down/bordered menu button styles; `PopUpButtonPickerStyle` | `Menu` / `MenuStyle`; `.pickerStyle(.menu)` |
| `ContextMenu` / `contextMenu(_:)` | `contextMenu(menuItems:)` |
| `GroupBox(label:content:)` / `Picker(selection:label:content:)` | `GroupBox(content:label:)` / `Picker(selection:content:label:)` |
| `onLongPressGesture` with `pressing:` | `onLongPressGesture(..., perform:onPressingChanged:)` |
| Legacy `Font.system(_:design:)` / `Font.system(size:weight:design:)` | `system(_:design:weight:)` and current size/weight/design overloads |
| `Slider` / `Stepper` with `onEditingChanged:` before `label:` | Overloads with `label:` before `onEditingChanged:` |
| `Section.collapsible(_:)` | Standard `Section` initializer |
| String-type paste/drop (`PasteButton`, `onPasteCommand`, `onInsert`, `DropInfo.hasItemsConforming`) | `UTType`-based overloads |
| Style initializers with `tint:` | Apply `View.tint(_:)` |
| List/table styles with `alternatesRowBackgrounds:` | Base style + `alternatingRowBackgrounds()` |
| `ToolbarItem(..., showsByDefault:)` | `defaultCustomization(_:options:)` with `.hidden` |
| Platform-specific: `CarouselTabViewStyle` / `listRowPlatterColor(_:)` (watchOS); `ControlActiveState` (macOS); `SurroundingsEffect.systemDark` (visionOS) | `VerticalTabViewStyle` / `listItemTint(_:)`; `appearsActive`; `.dark` |

### iOS 27.1+ Beta SDK Additions

Gate with `#available(iOS 27.1, *)`, provide an earlier-system fallback, and recheck semantics against shipping SDKs:
- `ArrangementView` (`.split`/`.overlay`, `splitArrangementLayoutRatio`), `ReservedRegion`, `GeometryProxy.reservedRegions(...)`, `onHingeChange`, `DeviceHingeContext.hinge` → [adaptive-and-foldable-ui.md](adaptive-and-foldable-ui.md) and [layout-geometry-and-margins.md](layout-geometry-and-margins.md).
- Adaptive vertical toolbars (`ToolbarContent.axisBehavior(_:)`, `toolbarVerticalEdge`, `toolbarVerticalCompressionBehavior(_:)`, `toolbarVerticalBehavior(_:)`) → [liquid-glass-and-toolbars.md](liquid-glass-and-toolbars.md).
