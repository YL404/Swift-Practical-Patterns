# macOS Scenes, Windows, Views, and AppKit Interop

**Use when**: Configuring macOS scenes (`WindowGroup`, `Window`, `UtilityWindow`, `Settings`, `MenuBarExtra`), window sizing/placement/commands, macOS-specific views (`HSplitView`, `VSplitView`, `Table` styles, `CopyButton`, file dialogs), or wrapping AppKit views and managing nested `NSHostingView` teardown.
**Skip if**: Customizing macOS toolbar background/visibility/title removal or Liquid Glass ([liquid-glass-and-toolbars.md](liquid-glass-and-toolbars.md)); building document-based apps or `WebView`/`WebPage` ([document-and-webkit-apps.md](document-and-webkit-apps.md)); configuring general `Table` sorting/selection or drag-and-drop ([lists-scroll-and-drag.md](lists-scroll-and-drag.md)); managing `@FocusedValue` or navigation state ([navigation-sheets-and-focus.md](navigation-sheets-and-focus.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## macOS Scenes

Wrap macOS-only scenes and scene modifiers in `#if os(macOS)` inside multiplatform apps.

| Scene | macOS-Only | Lifecycle & macOS Behavior |
|---|:---:|---|
| `WindowGroup` | No | Primary scene default; multiple windows, tab merging, automatic Window menu, data-driven `WindowGroup("Title", for: ID.self)`, keeps app alive after all windows close. |
| `Window` | No | Singleton window (`openWindow(id:)` brings existing instance to front); adds itself to Window menu; **quits the app on close if sole scene**. |
| `UtilityWindow` (macOS 15+) | Yes | Floating tool palette (`.floating`), hides when app inactive, receives `FocusedValues` from active main window, Escape dismisses, not minimizable by default, auto-adds View menu toggle. |
| `Settings` | Yes | Preferences window (`Cmd+,`); pair with `TabView` + `Tab` + `Form`, `SettingsLink`, and `@Environment(\.openSettings)`. |
| `MenuBarExtra` | Yes | Persistent menu bar item (`.menu` dropdown default or `.window` popover); `isInserted:` `@AppStorage` toggle. As sole scene with `LSUIElement = true` (hides Dock icon), app auto-terminates if removed. |
| `DocumentGroup` | No | Document windows + File menu commands; see [document-and-webkit-apps.md](document-and-webkit-apps.md) for SDK 27 `Document` vs legacy `FileDocument`. |

```swift
@main
struct StudioApp: App {
    var body: some Scene {
        WindowGroup { MainWorkspace() }
        WindowGroup("Item", for: Item.ID.self) { $id in ItemDetail(id: id) }

        #if os(macOS)
        Window("Diagnostics", id: "diagnostics") { DiagnosticsView() }
        UtilityWindow("Inspector", id: "inspector-palette") {
            SelectionInspector() // reads @FocusedValue(...) from active main window
        }
        Settings {
            TabView {
                Tab("General", systemImage: "gear") { GeneralSettings() }
                Tab("Advanced", systemImage: "slider.horizontal.3") { AdvancedSettings() }
            }
            .scenePadding()
            .frame(maxWidth: 380, minHeight: 120)
        }
        MenuBarExtra("Status", systemImage: "bolt") {
            StatusPopover().frame(width: 240)
        }
        .menuBarExtraStyle(.window)
        #endif
    }
}
```

- **UtilityWindow menu toggle**: remove the automatic View menu item with `.commandsRemoved()` and place `WindowVisibilityToggle` elsewhere in `.commands` if custom placement is needed.
- **Opening windows programmatically**: `@Environment(\.openWindow)` accepts `id:` (singletons) or `value:` (type-matched `WindowGroup`).

## Window Styling, Sizing, Placement, and Commands

- **Window & toolbar styles**:
  - `.windowToolbarStyle(_:)` (scene, macOS-only): `.unified`, `.unifiedCompact` (reduced height), `.expanded` (title above toolbar for dense toolbars), `.automatic`, or `.unified(showsTitle: false)`. For toolbar background, color scheme, visibility, and `.toolbar(removing: .title)`, see [liquid-glass-and-toolbars.md](liquid-glass-and-toolbars.md).
  - `.windowStyle(.hiddenTitleBar)` hides the title and titlebar backing for chromeless/media windows (`.titleBar` is default).
- **Sizing & placement**: set `minWidth`/`minHeight` on content, enforce with `.windowResizability(.contentMinSize)` (or `.contentSize` for fixed non-resizable windows where zoom is disabled), and supply `.defaultSize(width:height:)` larger than minimums. Use `.defaultPosition(_:)` for coarse anchoring or `.windowIdealPlacement { context in ... }` (macOS 15+) for display-relative geometry:

```swift
WindowGroup {
    WorkspaceView().frame(minWidth: 600, minHeight: 400)
}
.defaultSize(width: 960, height: 640)
.windowResizability(.contentMinSize)
.windowIdealPlacement { context in
    let area = context.defaultDisplay.visibleArea
    return WindowPlacement(x: area.midX, y: area.midY, width: area.width * 0.6, height: area.height * 0.7)
}
```

- **Navigation & inspectors**:
  - Use `NavigationSplitView` (side-by-side columns with translucent sidebar, `.navigationSplitViewColumnWidth(min:ideal:max:)`, `.navigationSplitViewStyle(.balanced)`) for sidebar-driven navigation — never `HSplitView`.
  - Use `.inspector(isPresented:)` + `.inspectorColumnWidth(min:ideal:max:)` for resizable trailing detail panels integrated with the toolbar.
- **Commands & keyboard shortcuts**: populate the macOS menu bar with `.commands { CommandMenu("Tools") { ... }; CommandGroup(after: .newItem) { ... } }` (`.replacing`, `.before`, `.after` on `.newItem`, `.saveItem`, `.help`, `.toolbar`, `.sidebar`) and attach `.keyboardShortcut("s", modifiers: .command)`.

## macOS Views, File Dialogs, and Drag & Drop

- **`HSplitView` / `VSplitView` (macOS-only)**: reserve for IDE-style equal peer panes with user-draggable dividers (`minWidth`/`minHeight` on each pane).
- **`Table` styling**: apply `.tableStyle(.bordered)` with `.alternatingRowBackgrounds()` as a **separate** modifier (do not pass soft-deprecated `alternatesRowBackgrounds:` to `.bordered`), `.tableStyle(.inset)`, or `.tableColumnHeaders(.hidden)`. See [lists-scroll-and-drag.md](lists-scroll-and-drag.md) for general `Table` sorting and adaptive compact columns.
- **`PasteButton` & `CopyButton`**: `PasteButton(payloadType:)` reads `Transferable` clipboard items — **caveat: unlike iOS, macOS does not auto-validate pasteboard changes**. `CopyButton(item:)` (macOS 15+, macOS-only) copies `Transferable` content.
- **File dialogs**: `fileImporter`, `fileExporter`, and `fileMover` present native `NSOpenPanel`/`NSSavePanel`. Customize macOS dialogs with `.fileDialogMessage(_:)`, `.fileDialogConfirmationLabel(_:)`, and `.fileExporterFilenameLabel(_:)`.
  - **Security-scoped URLs**: always pair `guard url.startAccessingSecurityScopedResource() else { return }` with `defer { url.stopAccessingSecurityScopedResource() }` on URLs returned by `fileImporter`.
- **Cross-app drag & drop**: macOS supports dragging between apps (including Finder). Prefer `Transferable` (`draggable(_:)` / `dropDestination(for:action:)`) over legacy `NSItemProvider` (`onDrag` / `onDrop`).

## AppKit Interop and Nested `NSHostingView` Teardown

Prefer native SwiftUI views first (e.g., use native `WebView` in [document-and-webkit-apps.md](document-and-webkit-apps.md) rather than wrapping `WKWebView`). Reach for `NSViewRepresentable` / `NSViewControllerRepresentable` only when AppKit exposes capabilities SwiftUI lacks, or `NSHostingController` / `NSHostingView` when embedding SwiftUI inside an AppKit host.

- **Layout ownership**: never set `frame` or `bounds` directly on an `NSView` managed by `NSViewRepresentable` — SwiftUI owns its layout. Use a `Coordinator` for AppKit delegate/target-action callbacks (e.g., `NSSearchFieldDelegate`).

```swift
struct AppKitSearchField: NSViewRepresentable {
    @Binding var text: String

    func makeNSView(context: Context) -> NSSearchField {
        let field = NSSearchField()
        field.delegate = context.coordinator
        return field
    }
    func updateNSView(_ nsView: NSSearchField, context: Context) {
        if nsView.stringValue != text { nsView.stringValue = text }
    }
    func makeCoordinator() -> Coordinator { Coordinator(text: $text) }

    final class Coordinator: NSObject, NSSearchFieldDelegate {
        var text: Binding<String>
        init(text: Binding<String>) { self.text = text }
        func controlTextDidChange(_ obj: Notification) {
            if let field = obj.object as? NSSearchField { text.wrappedValue = field.stringValue }
        }
    }
}
```

### Tear Down Owned Nested `NSHostingView`s Explicitly

When an existing `NSViewRepresentable` owns an inner `NSHostingView`:
1. Update `host.rootView` in place inside `updateNSView` instead of recreating the host on each update.
2. Detach the inner host inside [`static func dismantleNSView(_:coordinator:)`](https://developer.apple.com/documentation/swiftui/nsviewrepresentable/dismantlensview(_:coordinator:)) (cleanup **in anticipation of removal**) by calling [`removeFromSuperview()`](https://developer.apple.com/documentation/appkit/nsview/removefromsuperview()) and clearing the reference — do not wait for `deinit`, and never call `removeFromSuperview()` during display.

```swift
@MainActor
struct NestedContentHost<Content: View>: NSViewRepresentable {
    var content: Content

    func makeNSView(context: Context) -> OwnedHostingContainer<Content> { OwnedHostingContainer(frame: .zero) }
    func updateNSView(_ container: OwnedHostingContainer<Content>, context: Context) { container.update(content) }
    static func dismantleNSView(_ container: OwnedHostingContainer<Content>, coordinator: ()) { container.detach() }
}

@MainActor
final class OwnedHostingContainer<Content: View>: NSView {
    private var host: NSHostingView<Content>?

    func update(_ content: Content) {
        if let host { host.rootView = content; return }
        let host = NSHostingView(rootView: content)
        host.translatesAutoresizingMaskIntoConstraints = false
        addSubview(host)
        NSLayoutConstraint.activate([
            host.leadingAnchor.constraint(equalTo: leadingAnchor),
            host.trailingAnchor.constraint(equalTo: trailingAnchor),
            host.topAnchor.constraint(equalTo: topAnchor),
            host.bottomAnchor.constraint(equalTo: bottomAnchor)
        ])
        self.host = host
    }

    func detach() {
        host?.removeFromSuperview()
        host = nil
    }
}
```

- **Teardown boundaries**: `dismantleNSView` cleans up this container's host; it is not a global barrier against queued callbacks, externally retained work, or newly created representable instances. Stop owned observations/tasks separately, and never tear down an external reusable view that already transferred to another owner.
- **Shared-resource ownership (terminal, media player, GPU surface)**: keep the long-lived `NSView`/session lifetime separate from disposable SwiftUI wrappers. Do not unconditionally capture/reparent a shared `NSView` inside every wrapper initializer; define an explicit owner and transfer point, and release on dismantle **only if this wrapper still owns it**.
- **Diagnosing stranded views**: log host identity, the resource's superview/window, make/update/dismantle, and `viewDidMoveToWindow`. [`NSView.window`](https://developer.apple.com/documentation/appkit/nsview/window) `!= nil` proves window membership only — not visibility or rightful ownership across multiple windows/hosts (avoid universal "newest host wins" or "any window host wins" heuristics).
- *Empirical caveat*: a macOS 27.0.1 / Xcode 27.0 reproducer ([NestedHostingViewRepro](https://github.com/onevcat/NestedHostingViewRepro/tree/8c66eb25d5d659ec1eb5305fa058a5e6b3631efd)) demonstrated that a nested inner `NSHostingView` still attached to its window can construct a fresh representable leaf after outer `dismantleNSView`, stealing a shared view if the initializer claims it unconditionally. Reproduce the real entry path before adding workarounds and verify focus, responder chain, and accessibility across repeated transitions.

## Sources

- [A dismantled NSHostingView can still create its view again](https://onevcat.com/2026/10/nested-hosting-view/)
- [Fatbobman's Swift Weekly #159](https://fatbobman.com/en/weekly/issue-159/)
