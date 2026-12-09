# Navigation, Sheets, Inspectors & Focus

**Use when**: Structuring `NavigationStack`/`NavigationSplitView`, presenting sheets/alerts/confirmation dialogs/popovers, protecting unsaved drafts, configuring zoom or iOS 27 runtime navigation transitions, attaching `.inspector`, or managing `@FocusState` and `@FocusedValue`.
**Skip if**: You need `@State`/`@Observable` lifecycle → [state-and-observation.md](state-and-observation.md); custom `@Entry` stability rules → [environment-and-view-structure.md](environment-and-view-structure.md); foldable/iPhone Duo screen-structure rules → [adaptive-and-foldable-ui.md](adaptive-and-foldable-ui.md); toolbar placement & `ToolbarOverflowMenu` → [liquid-glass-and-toolbars.md](liquid-glass-and-toolbars.md).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## `NavigationStack`, `NavigationSplitView` & Adaptive Tabs

### `NavigationStack`

- Use value-based `NavigationLink(value:)` paired with `.navigationDestination(for:)` and `NavigationPath` (or a typed `[Route]` array) for programmatic navigation.
- **Never mix** `navigationDestination(for:)` and legacy `NavigationLink(destination:)` in the same navigation hierarchy.
- Register `.navigationDestination(for:)` **once per data type per stack** (independent stacks, such as separate tabs, may each register the same type).

### `NavigationSplitView`

- Supports 2-column (`sidebar` / `detail`) and 3-column (`sidebar` / `content` / `detail`) layouts with `columnVisibility:` (`NavigationSplitViewVisibility`), `preferredCompactColumn:`, `.navigationSplitViewColumnWidth(min:ideal:max:)`, and `.navigationSplitViewStyle(.balanced / .prominentDetail)`.
- **Respond to available space, not device family**: An iPhone can provide regular width (such as iPhone Duo's unfolded inner display) and dynamically collapse to compact width. Keep selection and navigation state coherent across live expand/collapse transitions:
  - Keep the sidebar visible with `.all` + `toolbar(removing: .sidebarToggle)` when hiding it would strand users.
  - Omit `max:` on `navigationSplitViewColumnWidth(min:ideal:)` so fold-aligned poses can widen the sidebar to the fold (see [adaptive-and-foldable-ui.md](adaptive-and-foldable-ui.md)).
  - Split views can reset selection to `nil` on expand: re-fill a sensible default on regular width (e.g., an overview page rather than blindly selecting row 0), and clear regular-only selections on collapse so compact width returns to the list.
  - Nest a `NavigationStack` inside the detail column for deeper pushes.
  - *Xcode 27.1 note*: A selectable `List` rendered `Link` and `Button` rows in primary color rather than tint.

### Adaptive Tab Bar & Sidebar (iOS 27+)

On iPadOS, `.tabViewStyle(.sidebarAdaptable)` morphs between tab bar and sidebar (`defaultAdaptableTabBarPlacement(_:)`). On iPhone, the bar cannot morph; on iOS 27+, opt into a sidebar with `.defaultTabBarPlacement(.sidebar)` (no-op on iPadOS). Read `@Environment(\.isTabViewSidebarAvailable)` inside tab content—not size classes—to detect whether a sidebar is available (`false` outside sidebar-capable tab content) and ensure nested-tab content stays reachable when no sidebar is shown. Keep a plain `TabView` fallback for earlier OS targets.

## Sheets, Alerts, Dialogs & Unsaved Drafts

### Sheets & Presentation Modifiers

- **Prefer `.sheet(item:)` over `.sheet(isPresented:)`** for model-driven sheets (use `.sheet(item: $item, content: ItemDetailSheet.init)` when the view takes only the item). For multiple distinct sheets on one screen, bind a single `Identifiable` enum to one `.sheet(item:)` modifier instead of multiple Booleans.
- **Sheets own their actions and dismissal**: Read [`@Environment(\.dismiss)`](https://developer.apple.com/documentation/swiftui/dismissaction) *inside* the sheet content (the presenter's `dismiss` can target a different container). Avoid prop-drilling `onSave`/`onCancel` closures from the parent.
- Use `.fullScreenCover` for immersive modals and `.popover` with `.presentationCompactAdaptation(.popover)` when compact width should stay a popover rather than adapting to a sheet.

### Protecting Unsaved Sheet Edits

Separate gesture blocking, confirmation, and isolated draft state:

- [`interactiveDismissDisabled(hasUnsavedChanges)`](https://developer.apple.com/documentation/swiftui/view/interactivedismissdisabled(_:)) blocks non-programmatic dismissal gestures only—it does not ask for confirmation or prevent code from calling `dismiss()` or clearing the presentation binding. Apply it inside the sheet hierarchy and route every close action through the draft policy.
- Keep edits in local draft state compared against the saved baseline rather than mutating a live model or autosaved context before Save succeeds ([Apple editor sample](https://developer.apple.com/documentation/swiftdata/adding-and-editing-persistent-data-in-your-app)).

```swift
struct NewDraftSheet: View {
    @Environment(\.dismiss) private var dismiss
    @State private var text = ""
    @State private var confirmDiscard = false

    private var hasUnsavedChanges: Bool { !text.isEmpty }

    var body: some View {
        VStack {
            TextField("Draft", text: $text)
            Button("Cancel") {
                if hasUnsavedChanges { confirmDiscard = true } else { dismiss() }
            }
            .confirmationDialog("Discard draft?", isPresented: $confirmDiscard, titleVisibility: .visible) {
                Button("Discard", role: .destructive) { dismiss() }
                Button("Keep Editing", role: .cancel) { }
            }
        }
        .interactiveDismissDisabled(hasUnsavedChanges)
    }
}
```

- **A selected detent is not a dismissal-attempt event**: [`presentationDetents(_:selection:)`](https://developer.apple.com/documentation/swiftui/view/presentationdetents(_:selection:)) reports detent resizes within the supplied set; do not rely on a tiny snap-back detent hack as a reliable universal dismissal interceptor (selected/default detents can coincide, programmatic changes hit it, and blocked drags need not change detent). UIKit's [`presentationControllerDidAttemptToDismiss`](https://developer.apple.com/documentation/uikit/uiadaptivepresentationcontrollerdelegate/presentationcontrollerdidattempttodismiss(_:)) defines the refused-dismissal event, but safely replacing a SwiftUI-owned delegate is unsupported.

*Verification note*: `NewDraftSheet` typechecked for iOS 15+ / macOS 12+ on Xcode 27.1 / Swift 6.4; gesture blocking and dialog timing require runtime testing.

### Alerts & Confirmation Dialogs

- **Item-driven overloads (Xcode 27+, back-deploys to iOS 15+ / iOS 16+ for `LocalizedStringResource` without `#available`)**: Prefer `alert(_:item:actions:message:)` and `confirmationDialog(_:item:titleVisibility:actions:message:)` when tied to an optional value—no `Identifiable` required, unwrapped value passed to closures, and dismissal resets the binding to `nil`.
- Omit the action button entirely for OK-only dismiss alerts: `.alert("Notice", isPresented: $show) { }`.
- **Liquid Glass placement for `confirmationDialog`**: Attach `.confirmationDialog` directly to its triggering control so Liquid Glass animates from the source—**except inside `ToolbarOverflowMenu`**, where the system owns the menu and a dialog attached to an inner button silently never appears. Attach the dialog outside the menu and drive it with state.

## Navigation Transitions (Zoom & iOS 27 Runtime Choice)

- **Zoom transitions (iOS 18+, toolbar item sources iOS 26+)**: Tag the source view or `ToolbarItem` with `.matchedTransitionSource(id: "detail", in: namespace)` and apply `.navigationTransition(.zoom(sourceID: "detail", in: namespace))` to the presented root.
- **Runtime conditional transitions (iOS 27+)**: Apply [`navigationTransition(_:)`](https://developer.apple.com/documentation/swiftui/view/navigationtransition(_:)) to the root view inside `.sheet` (outside internal layout containers). When runtime branches produce different `NavigationTransition` types (e.g. [`.crossFade`](https://developer.apple.com/documentation/swiftui/navigationtransition/crossfade) vs. [`.automatic`](https://developer.apple.com/documentation/swiftui/navigationtransition/automatic)), erase the transition with [`AnyNavigationTransition`](https://developer.apple.com/documentation/swiftui/anynavigationtransition)—never wrap the view in `AnyView` or change `.id`. `.crossFade` requires no matched source view, and controls presentation rather than subview insertion (`transition(_:)`).

```swift
.sheet(isPresented: $showDetails) {
    if #available(iOS 27.0, *) {
        let transition = useCrossFade
            ? AnyNavigationTransition(.crossFade)
            : AnyNavigationTransition(.automatic)
        DetailsView().navigationTransition(transition)
    } else {
        DetailsView()
    }
}
```

- **Platform caveat**: `AnyNavigationTransition` exists on macOS 27, but [`CrossFadeNavigationTransition`](https://developer.apple.com/documentation/swiftui/crossfadenavigationtransition) is unavailable on macOS—type erasure does not add platform support.

*Verification note*: Typechecked with Xcode 27.1 / Swift 6.4 (confirmed `.crossFade` rejected on macOS 27); runtime visuals and Reduce Motion untested locally.

## Inspector Presentation, Sizing & Sheet Boundaries

[`inspector(isPresented:content:)`](https://developer.apple.com/documentation/swiftui/view/inspector(ispresented:content:)) (iOS 17+ / macOS 14+, unavailable on visionOS) presents a trailing column on regular width (resizable on macOS; pair with `InspectorCommands` for default shortcut) and adapts to a sheet on compact width.

- **Attach `.inspector` outside navigation containers**: Placing `.inspector` outside `NavigationStack`/`NavigationSplitView` gives a full-height trailing column (iPad Pro 13" iOS 27.2 measured `1,319` pt tall outside vs. `1,213` pt below the nav bar when attached inside).
- **Wrap inspector content in its own `NavigationStack` & provide explicit close**: Per Apple's [iOS & iPadOS 26 Release Notes](https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-26-release-notes) (`145686228`), iOS 26 may require an inner `NavigationStack` to display inspector toolbar items, and iOS 26 did not present inspector columns without a `NavigationSplitView` in the hierarchy (iOS 27.2 presented columns with `NavigationStack` alone; verify on iOS 26 if targeting it). On macOS, a fixed [`inspectorColumnWidth(_:)`](https://developer.apple.com/documentation/swiftui/view/inspectorcolumnwidth(_:)) does not prevent user collapse—add `interactiveDismissDisabled` when collapse must be prevented.
- **Treat `inspectorColumnWidth` as a preference**: Both fixed and [`min:ideal:max:`](https://developer.apple.com/documentation/swiftui/view/inspectorcolumnwidth(min:ideal:max:)) widths are hints. On iOS/iPadOS 26, Known Issue `145162377` caused `inspector` to ignore `inspectorColumnWidth` (verified fixed on iOS 27.2 iPad Pro 13", widening default `280` pt to `450` pt). Keep layouts flexible.
- **Compact `.inspector` programmatic detent limitation**: On compact width, [`presentationDetents(_:)`](https://developer.apple.com/documentation/swiftui/view/presentationdetents(_:)) supports user dragging, **but programmatic `presentationDetents(_:selection:)` updates did not resize compact `.inspector` sheets on iOS 27.2 simulators** (stayed `402 × 436` pt while an identical `.sheet` resized to `402 × 778` pt). If code-driven detent resizing is required on compact width, present a `.sheet` instead. *(Note: swipe-down dismissal reset `isPresented` and reopened cleanly in Xcode 27.2 iPhone 18 Pro and iPhone Duo outer-display tests, contradicting earlier reports; still test across live fold/unfold transitions.)*

```swift
NavigationStack {
    EditorCanvas()
        .navigationTitle("Document")
        .toolbar {
            Button { isInspectorPresented.toggle() } label: {
                Label("Inspector", systemImage: "sidebar.trailing")
            }
        }
}
.inspector(isPresented: $isInspectorPresented) {
    NavigationStack {
        Form { Text("Formatting options") }
            .navigationTitle("Inspector")
            .toolbar {
                ToolbarItem(placement: .cancellationAction) {
                    Button("Close") { isInspectorPresented = false }
                }
            }
    }
    .inspectorColumnWidth(min: 220, ideal: 280, max: 400)
    .presentationDetents([.medium, .large])
}
```

*Verification note*: Typechecked on Xcode 27.2 / Swift 6.4.2; measurements verified via XCUITest on iOS 27.2 simulators (iPhone 18 Pro, iPhone Duo outer, iPad Pro 13"); iOS 26 runtime, macOS, and fold/unfold transitions were not executed locally.

## Focus Management (`@FocusState`, `@FocusedValue`, Default & Search Focus)

- **`@FocusState` (always `private`)**: Use `Bool` for a single field or an optional `Hashable` enum for multiple fields (`focusedField = nil` dismisses the keyboard). `.focused($bool)` is `true` when the view *or any focusable descendant* has focus; `.focused($enum, equals:)` matches only that exact view (allowing a container to distinguish holding focus itself vs. containing a focused child). Non-focusable descendants can read `@Environment(\.isFocused)` for styling.
- **Custom focusable views**: Non-text views require `.focusable(_:interactions:)` (`.activate` for button-like keyboard-navigation-only focus, `.edit` for keyboard/Digital Crown input, `.automatic` for platform default) before `.focused()`, `onKeyPress`, or `onDeleteCommand` work. Suppress default system focus rings with `.focusEffectDisabled(_:)` (read via `\.isFocusEffectEnabled`).
- **Focused values for commands & menus**: Declare optional `@Entry` properties on `FocusedValues`, publish with `.focusedValue(_:_:)` (view-scoped) or `.focusedSceneValue(_:_:)` (scene-scoped), and consume in `App`/`Scene`/`.commands` with `@FocusedValue` or `@FocusedBinding` (unwraps a `Binding` automatically). *(Legacy `ObservableObject`: `@FocusedObject` + `.focusedObject` / `.focusedSceneObject`.)* Apply the same stability, no-closure, and no-unused-read rules as `EnvironmentValues` (see [environment-and-view-structure.md](environment-and-view-structure.md)).
- **Default focus, scopes & search**:
  - Prefer `.defaultFocus($focusedField, .email, priority: .automatic)` (or `.userInitiated`) over mutating `@FocusState` in `.onAppear`.
  - On macOS/tvOS/watchOS, combine `.focusScope(namespace)` + `prefersDefaultFocus` + `@Environment(\.resetFocus)` for scoped resets, and `.focusSection()` to guide directional navigation across spatially separated controls.
  - Use `.searchFocused($isSearchFocused)` / `.searchFocused($focus, equals: .search)` with `.searchable` to track or trigger search-bar focus.
- **Common pitfalls**:
  1. **Redundant tap-gesture focus writes**: Never add `.onTapGesture { isFocused = true }` alongside `.focusable().focused($isFocused)`—it causes a double body evaluation that revokes focus and breaks `onDeleteCommand`.
  2. **Ambiguous enum bindings**: Never bind the same enum case to two views (emits a runtime warning and picks the first).
  3. **`.onAppear` timing races**: Setting `@FocusState` in `.onAppear` can fail before layout settles; use `.defaultFocus`.
  4. **Missing `.focusable()`**: Custom stacks/shapes/images ignore `.focused()` and key handlers without `.focusable()`.

## Sources

- https://nilcoalescing.com/blog/SwiftUINavigationTransitionUpdatesIniOS27/
- https://livsycode.com/swiftui/intercepting-swiftui-sheet-dismissal/
- https://tanaschita.com/swiftui-inspector
