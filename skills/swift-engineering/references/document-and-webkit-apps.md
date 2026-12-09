# Document-Based Apps and Native WebKit Integration

**Use when**: Building document-based apps (`Document` protocol on SDK 27+ or `FileDocument`/`ReferenceFileDocument` on iOS/macOS 26 and earlier), reporting document progress, handling package documents, or embedding web content with SwiftUI's native `WebView` and `WebPage`.
**Skip if**: Managing general macOS scenes/windows or `fileImporter` dialogs outside document apps ([macos-and-appkit-interop.md](macos-and-appkit-interop.md)); choosing modern vs soft-deprecated SwiftUI APIs ([modern-apis-and-deprecations.md](modern-apis-and-deprecations.md)); writing structured concurrency or async streams ([concurrency-core.md](concurrency-core.md), [async-streams.md](async-streams.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

---

## Part 1: Document-Based Apps

> **Availability Boundary**: The `Document` protocol family (`ReadableDocument`, `WritableDocument`, `Document`, `DocumentReader`, `DocumentWriter`, closure-based `DocumentGroup`) requires **iOS 27+, macOS 27+, or visionOS 27+** and is **unavailable on watchOS and tvOS**. For iOS 26 / macOS 26 and earlier deployment targets, use `FileDocument` / `ReferenceFileDocument` (see [Legacy Targets & Migration](#legacy-targets-and-migration-filedocument)).

### SDK 27+ `Document` Protocol Map

| Symbol | Role |
|---|---|
| `ReadableDocument` | Read-only: `readableContentTypes`, `reader(configuration:)`, `apply(snapshot:previous:)`. |
| `WritableDocument` | Saving: `writer(configuration:)`, `snapshot(contentType:)`; `writableContentTypes` defaults to `readableContentTypes` when both adopted. |
| `Document` | `ReadableDocument & WritableDocument` (`AnyObject`-constrained — always a class, mark `@Observable`). |
| `DocumentReader` | `@concurrent func read(from:progress:) async throws -> sending Snapshot` |
| `DocumentWriter` | `@concurrent func write(snapshot:to:previous:progress:) async throws` |
| `FileWrapperDocumentReader<Snapshot>` / `Writer` | Convenience wrappers handling file coordination for `FileWrapper`-based documents. |
| `URLDocumentConfiguration` | `@MainActor @Observable` (`fileURL`, `lastContentModificationDate`, `makeFileCoordinator()`). |
| `DocumentCreationContext` | Exposes `creationSource: DocumentCreationSource?`. |

- **Visibility rule**: keep snapshot, reader, and writer types at least `internal` (protocol requirements expose them; `private`/`fileprivate` fails to compile). Read and write may use different snapshot types.
- **Lifecycle**:
  - **Open**: `reader(configuration:)` -> background `read(from:progress:)` -> `@MainActor apply(snapshot:previous:)`.
  - **Save**: `@MainActor snapshot(contentType:)` -> `writer(configuration:)` -> background `write(snapshot:to:previous:progress:)` with coordinated access.
  - Keep `@MainActor` `snapshot`/`apply` cheap; do serialization inside `read`/`write`, and always read/write the `source`/`destination` parameter rather than `configuration.fileURL` (which may differ from the operation URL).

### Flat-File Document and Required Undo Registration

```swift
@available(iOS 27, macOS 27, visionOS 27, *)
@Observable
final class TextDocument: Document {
    static let readableContentTypes = [UTType.plainText]
    var text = ""

    func reader(configuration: sending ReadConfiguration) -> sending FileWrapperDocumentReader<String> {
        FileWrapperDocumentReader(configuration) { wrapper in
            guard let data = wrapper.regularFileContents else { throw CocoaError(.fileReadCorruptFile) }
            return String(decoding: data, as: UTF8.self)
        }
    }

    func writer(configuration: sending WriteConfiguration) -> sending FileWrapperDocumentWriter<String> {
        FileWrapperDocumentWriter(configuration) { snapshot, _ in
            FileWrapper(regularFileWithContents: Data(snapshot.utf8))
        }
    }

    @MainActor func snapshot(contentType: UTType) async throws -> sending String { text }
    @MainActor func apply(snapshot: sending String, previous: sending String?) async throws { text = snapshot }
}
```

**Critical: Undo registration is required for autosave.** SwiftUI detects unsaved changes through the undo stack — without registered undo actions, **autosave never runs**. Register via `@Environment(\.undoManager)` using `withTarget: document` (gives redo for free):

```swift
TextEditor(text: $document.text)
    .onChange(of: document.text) { oldValue, _ in
        undoManager?.registerUndo(withTarget: document) { $0.text = oldValue }
    }
```

### `DocumentGroup`, Launch Scenes, and Export

- `DocumentGroup` (or `DocumentGroupLaunchScene`) must be the app's **first scene** to opt into autosave, file coordination, dialogs, undo, and conflict resolution. On iOS, set `UISupportsDocumentBrowser = YES`.
- Read-only apps conform only to `ReadableDocument`, use `DocumentGroup(viewer:makeReadableDocument:)`, and set `CFBundleTypeRole` to `Viewer`.
- `makeDocument` is `@MainActor async` — suspend it for template pickers/import previews and throw `CancellationError` to cancel (macOS/visionOS: drive via a `Window` scene + `CheckedContinuation`; iOS: present a `.sheet` from `NewDocumentButton`).
- `DocumentGroupLaunchScene` (iOS/visionOS) hosts `NewDocumentButton("New Note", source: .note)` carrying a `DocumentCreationSource` read via `context.creationSource` in `makeDocument`.
- Export to another location/format with `fileExporter(isPresented:document:contentType:defaultFilename:onCompletion:)`, passing the `WritableDocument` directly.

### Custom Readers/Writers, Packages, Progress, and Coordination

- **Direct URL access**: implement `DocumentReader`/`DocumentWriter` directly (`Source`/`Destination` default to `URL`) for streaming or frameworks like Core Graphics, AVFoundation, or PDFKit. Ignoring `previous` and rewriting everything is the simplest correct writer.
- **Package documents**: read `directory.fileWrappers` (handle missing-child errors because `FileWrapper` loads on demand) and write a fresh `FileWrapper(directoryWithFileWrappers:)` with `preferredFilename` on each child. Rewrite the full package by default; add incremental writes (per-child `isChanged` flags reusing the `previous` `FileWrapper` and clearing flags in `snapshot(contentType:)`) only against a measured bottleneck.
- **Progress (`Subprogress`)**: custom readers/writers receive a `~Copyable` Foundation `Subprogress` (`FileWrapper` convenience closures do not). Start with a coarse `totalCount` (chunks/files, not bytes) and call `complete(count:)`; unconsumed units auto-complete.
- **Disk access outside read/write**: retain `URLDocumentConfiguration` from `makeDocument`, call `makeFileCoordinator()` per operation, use `coordinate(readingItemAt:options:error:)` (or writing variant), and check the `NSError` out-parameter to avoid cross-process corruption.
- **Content types**: use `static let` for `UTType(exportedAs:)` and `static var` for `UTType(importedAs:)`, lowercase reverse-DNS IDs; flat files conform to `public.data`, packages to `com.apple.package`.

### Legacy Targets and Migration (`FileDocument`)

For deployment targets below iOS 27 / macOS 27 (including iOS 26 / macOS 26), conform to `FileDocument` (value type) or `ReferenceFileDocument` (reference type) with `DocumentGroup(newDocument: TextFile()) { config in Editor(document: config.$document) }` (or `DocumentGroup(viewing:)` for read-only). Both are soft-deprecated in the SDK 27 toolchain.

| `FileDocument` / `ReferenceFileDocument` | SDK 27+ `Document` |
|---|---|
| `FileDocument` struct / `ReferenceFileDocument` class | `@Observable final class` conforming to `Document` (drop `ObservableObject`/`@Published` when migrating) |
| `init(configuration:)` / `fileWrapper(configuration:)` | `DocumentReader` + `apply` / `DocumentWriter` + `snapshot` |
| `DocumentGroup(newDocument:editor:)` | `DocumentGroup { doc in ... } makeDocument: { config, ctx in ... }` |
| Value-comparison dirty tracking | Explicit `undoManager` registration required |

---

## Part 2: Native WebKit Integration (`WebView` & `WebPage`)

> **Availability**: `WebView` and `WebPage` (`import WebKit`) are available on **iOS 26+, macOS 26+, and visionOS 26+** and **unavailable on watchOS and tvOS**. Both are `@MainActor`. They replace almost all hand-wrapped `WKWebView` representables.

### `WebView` and `WebPage`

- Use `WebView(url: URL(...))` for simple read-only display (reloads when URL changes).
- Use `WebView(page)` with `@State private var page = WebPage()` when you need title, progress, back-forward navigation, JavaScript, policy decisions, or exports.
- Observable properties: `url`, `title` (**non-optional `String`** — never write `if let title = page.title`), `isLoading`, `estimatedProgress`, `backForwardList`, `serverTrust`, `customUserAgent` (set on `page`, not on `Configuration`).

```swift
import SwiftUI
import WebKit

struct BrowserView: View {
    @State private var page = WebPage()
    @State private var isFinding = false

    var body: some View {
        NavigationStack {
            WebView(page)
                .navigationTitle(page.title)
                .findNavigator(isPresented: $isFinding)
                .overlay(alignment: .top) {
                    ProgressView(value: page.estimatedProgress)
                        .opacity(page.isLoading ? 1 : 0)
                }
        }
        .onAppear { _ = page.load(URL(string: "https://www.apple.com")) }
    }
}
```

### Configuration, Loading, and Navigation Events

- **`WebPage.Configuration`** is a value type applied at init time only (mutating later has no effect): configure `loadsSubresources`, `defaultNavigationPreferences` (`allowsContentJavaScript`, `ContentMode`), `websiteDataStore` (`WKWebsiteDataStore.default()` shared vs `.nonPersistent()` private), and `urlSchemeHandlers`.
- **Loading**: `load(URLRequest)`, `load(html:baseURL:)`, `load(data:mimeType:characterEncoding:baseURL:)`, `load(simulatedRequest:responseHTML:)`, `reload(fromOrigin:)`, `stopLoading()`, and `load(backForwardItem)`. `baseURL` resolves relative links and origin.
- **Navigation streams**: every `load` returns an `AsyncSequence` of `WebPage.NavigationEvent` (bind to `_` if unused); `page.navigations` streams all navigations. Events: `.startedProvisionalNavigation`, `.receivedServerRedirect`, `.committed`, `.finished`; failures throw `WebPage.NavigationError` (`.failedProvisionalNavigation`, `.pageClosed`, `.webContentProcessTerminated`, `.invalidURL`). Prefer `page.isLoading` / `page.estimatedProgress` for simple UI indicators.

### Navigation Policy, Dialogs, and JavaScript

- Pass a `WebPage.NavigationDeciding` type to `WebPage(navigationDecider:)` (all requirements have defaults):
  - `decidePolicy(for action: WebPage.NavigationAction, preferences: inout WebPage.NavigationPreferences) async -> WKNavigationActionPolicy`
  - `decidePolicy(for response: WebPage.NavigationResponse) async -> WKNavigationResponsePolicy`
  - `decideAuthenticationChallengeDisposition(for:)` (`URLAuthenticationChallenge`)
  - `willSubmit(formInfo:)` (**iOS/macOS/visionOS 27+**)
- Pass `dialogPresenter:` (`WebPage.DialogPresenting`) for JS alerts, confirms, and prompts.
- **Calling JavaScript**: `callJavaScript(_:arguments:in:contentWorld:)` takes a **function body** (use `return`). Pass dynamic values via `arguments: [String: Any]` (keys become in-scope variables) instead of string interpolation. Use `in:` (`WebPage.FrameInfo`) and `contentWorld:` (`WKContentWorld`: `.page`, `.defaultClient`, or custom) to isolate globals.

```swift
let result = try await page.callJavaScript(
    "const el = document.querySelector(selector); return el ? el.textContent : '';",
    arguments: ["selector": "h1"]
) as? String
```

### `WebView` Modifiers, Export, and Custom URL Schemes

| Modifier | Behavior |
|---|---|
| `webViewBackForwardNavigationGestures(_:)` / `webViewMagnificationGestures(_:)` | `.automatic` / `.enabled` / `.disabled` swipe & pinch gestures |
| `webViewLinkPreviews(_:)` / `webViewTextSelection(_:)` / `webViewElementFullscreenBehavior(_:)` | Link previews, `TextSelectability`, HTML element fullscreen |
| `webViewContentBackground(_:)` | Pass `.hidden` to reveal SwiftUI `.background(...)` behind transparent pages |
| `webViewContextMenu(menu:)` | **macOS-only**; receives `WebView.ActivatedElementInfo` (e.g., `element.linkURL`) |
| `webViewScrollPosition(_:)` / `webViewOnScrollGeometryChange(for:of:action:)` / `webViewScrollInputBehavior(_:for:)` | Scroll position binding, geometry observation, and `ScrollInputKind` control |

- **Exporting PDF & images**: `WebPage` conforms to `Transferable`. For explicit `Data` export, call `try await page.exported(as: .pdf(region: .contents))` or `.image(region: .rect(bounds), snapshotWidth: 1024)` (both support `allowTransparentBackground`).
  - **Web-archive boundary**: `WebPage` has **no** `.webarchive` API — wrap `WKWebView` (`createWebArchiveData`) in a representable only when `.webarchive` export is specifically required.
- **Custom URL schemes**: conform to `URLSchemeHandler` and return an `AsyncSequence` of `URLSchemeTaskResult` (yield `.response(URLResponse)` first, then one or more `.data(Data)` chunks), registered under `configuration.urlSchemeHandlers[scheme]`. `URLScheme(_:)` is failable and rejects reserved schemes (`http`, `https`). Cancellation is signaled by terminating the returned sequence — honor `Task` cancellation inside it.
