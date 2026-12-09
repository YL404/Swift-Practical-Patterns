# Localization and In-App Translation

**Use when**: Localizing SwiftUI views, models, packages/frameworks, formatting locale-sensitive values, working with String Catalogs (`.xcstrings`), or translating runtime user content with Apple's `Translation` framework.
**Skip if**: Choosing `Text(verbatim:)` vs rich `AttributedString` editing or custom Markdown ([text-symbols-and-assets.md](text-symbols-and-assets.md)), or Dynamic Type / VoiceOver rules ([accessibility-and-hig.md](accessibility-and-hig.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## SwiftUI App Localization

### Direct Literals and String Catalog Workflows

- **Pass literals directly**: SwiftUI APIs accepting `LocalizedStringKey` (`Text`, `Button`, `Label`, `.navigationTitle`, alerts) localize string literals automatically. Never wrap literals in `NSLocalizedString`, `String(localized:)`, or `LocalizedStringResource`—eagerly resolving to `String` duplicates work and ignores `@Environment(\.locale)` overrides.
- **Respect existing catalog setup**: Keep existing `.strings` / `.stringsdict` files unless migration to `.xcstrings` is explicitly requested. String Catalogs (`.xcstrings`) auto-sync keys on build only when the catalog file already exists; route subsets with `tableName:`.
- **Generated string symbols**: When `Localizable.xcstrings` has generated string symbols enabled, add new user-facing keys with `extractionState: "manual"`, reference them via generated symbols (e.g., `Text(.libraryEmpty)`), and keep translator comments in the catalog.

### Packages and Frameworks (`#bundle`)

Apps, app extensions, and XPC services default to their own main bundle. Frameworks and Swift packages **must** pass `bundle: #bundle`; omitting `bundle:` searches `Bundle.main` and silently displays untranslated strings at runtime. Prefer `#bundle` over `Bundle.module` (works in both packages and frameworks) and `Bundle(for:)`.

```swift
Text("Save to Favorites", bundle: #bundle, comment: "Button to bookmark a recipe.")
```

### Variables, Models, and `LocalizedStringResource`

- A plain `String` variable calls `Text`'s `StringProtocol` overload and skips localization. Wrapping a runtime `String` in `LocalizedStringKey(_:)` does **not** let Xcode extract keys into the catalog.
- **Prefer `LocalizedStringResource`** for new properties, parameters, enum payloads, and non-view types (models, tips, queued notifications). It defers resolution to display time so it honors the rendering view's locale and preserves bundle context. (Keep existing `LocalizedStringKey` view parameters intact, and don't churn unrelated `String` properties.)
- *Pre-iOS 26 caveat*: Before iOS 26, `LabeledContent` and plain `TextField(_:text:)` did not accept `LocalizedStringResource` titles directly—wrap in `Text(resource)` when supporting older targets (`TextField` with `prompt:`/`axis:`/`value:format:`, `SecureField`, `Text`, `Button`, `Label`, `Toggle`, `Section`, `Picker`, and `navigationTitle` accept it from iOS 16).
- **Outside SwiftUI views**: Use `String(localized:comment:)` instead of `NSLocalizedString` or `String(format:)` (`String(format:)` forces ASCII `0–9` digits regardless of locale; `NSLocalizedString` cannot extract interpolated literals).

### Interpolation, Casing, Formatting, and Environment

- **Interpolate, never concatenate**: `Text("Created by \(authorName)")` produces a reorderable catalog entry (`"Created by %@"`). Concatenating with `+` creates an unlocalized `String`, and gluing translated fragments breaks languages with different word order.
- **Bake casing into strings**: Write `Text("SECTION HEADER")` rather than `.textCase(.uppercase)` so translators can adapt casing per language. If runtime casing on dynamic text is unavoidable, use `.localizedUppercase` / `.localizedCapitalized`.
- **Locale-aware formatting**: Use `Text(date, format: .dateTime.month().day().year())`, `Text(price, format: .currency(code: code))`, and `items.formatted()` for lists instead of hardcoded `DateFormatter` / `NumberFormatter` strings. When `DateFormatter` is unavoidable, use `setLocalizedDateFormatFromTemplate(_:)`.
- **Read from environment**: Use `@Environment(\.locale)`, `@Environment(\.calendar)`, and `@Environment(\.timeZone)` in views—never `.current`, which ignores preview and per-view overrides.
- **Translator comments**: Always supply `comment:` for ambiguous terms (e.g., `"Edit"`, `"Record"`) and explain every interpolated placeholder by position (translators do not see Swift variable names).
- **RTL & layout resilience**: Use `.leading`/`.trailing` (never `.left`/`.right`), avoid fixed text frames, and use `ViewThatFits` for long translations (see [accessibility-and-hig.md](accessibility-and-hig.md)).

## In-App Runtime Translation (`Translation` Framework)

Use `import Translation` for translating runtime user content on-device (distinct from app UI localization).

### Choosing the Integration

| Need | API | Platform / Version |
|---|---|---|
| System popover/sheet for short text (~a few sentences) | [`translationPresentation(isPresented:text:attachmentAnchor:arrowEdge:replacementAction:)`](https://developer.apple.com/documentation/swiftui/view/translationpresentation(ispresented:text:attachmentanchor:arrowedge:replacementaction:)) | iOS 17.4+, macOS 14.4+ (unavailable on Mac Catalyst) |
| Custom UI, language checks, or batch translation | [`translationTask(_:action:)`](https://developer.apple.com/documentation/swiftui/view/translationtask(_:action:)), [`TranslationSession`](https://developer.apple.com/documentation/translation/translationsession), `LanguageAvailability` | iOS 18+, macOS 15+, Mac Catalyst 26+ |
| Non-view translation with pre-installed languages | [`TranslationSession(installedSource:target:)`](https://developer.apple.com/documentation/translation/translationsession/init(installedsource:target:)) | iOS 26+, macOS 26+ |

- **`translationPresentation` nuances**: Providing `replacementAction` adds a "Replace with Translation" button and fires only when the user taps it (not an automatic completion callback). Mutating `text` after presentation does not update the displayed translation; iOS ignores `arrowEdge`.
- **Direct initializer (`installedSource:target:`)**: Requires an explicit non-`nil` source language and cannot trigger download UI; translating throws if required language assets are missing.

### Custom Sessions, Lifecycle, and Repeat Requests

Keep an optional `TranslationSession.Configuration` in `@State`:

- **Triggering**: A non-`nil` initial configuration runs on appear; changing the language pair by assigning a new configuration re-runs the task. To translate new text with the **same language pair**, call [`configuration?.invalidate()`](https://developer.apple.com/documentation/translation/translationsession/configuration/invalidate()) (changing input text alone does not trigger `translationTask`).
- **Never retain a view-provided `TranslationSession`**: Await translation inside the `translationTask` closure and retain only the configuration. Apple documents a **`fatalError`** if a view-provided session is used after its view disappears or after its configuration changes.
- **Guard stale responses & cancellation**: Re-running `translationTask` is not documented to immediately halt prior engine work—snapshot inputs and check a request ID before writing results back. On iOS/macOS 26+, [`TranslationSession.cancel()`](https://developer.apple.com/documentation/translation/translationsession/cancel()) attempts to cancel ongoing work (future requests on that cancelled session fail).

```swift
import SwiftUI
import Translation

struct CustomTranslationView: View {
    @State private var sourceText = "Hallo, Welt!"
    @State private var targetText: String?
    @State private var errorMessage: String?
    @State private var isTranslating = false
    @State private var requestID = 0
    @State private var configuration: TranslationSession.Configuration?

    var body: some View {
        VStack {
            TextField("German text", text: $sourceText)
                .disabled(isTranslating)
            Button("Translate to English") {
                requestID += 1
                isTranslating = true
                targetText = nil
                errorMessage = nil
                if configuration == nil {
                    configuration = .init(
                        source: Locale.Language(identifier: "de"),
                        target: Locale.Language(identifier: "en")
                    )
                } else {
                    configuration?.invalidate()
                }
            }
            .disabled(isTranslating || sourceText.isEmpty)
            if let targetText { Text(verbatim: targetText) }
            if let errorMessage { Text(verbatim: errorMessage) }
        }
        .translationTask(configuration) { session in
            let id = requestID
            let input = sourceText
            do {
                try Task.checkCancellation()
                let response = try await session.translate(input)
                try Task.checkCancellation()
                await MainActor.run {
                    guard id == requestID else { return }
                    targetText = response.targetText
                    isTranslating = false
                }
            } catch {
                await MainActor.run {
                    guard id == requestID else { return }
                    isTranslating = false
                    if !Task.isCancelled { errorMessage = error.localizedDescription }
                }
            }
        }
        .onDisappear {
            requestID += 1
            isTranslating = false
            configuration = nil
        }
    }
}
```

### Language Availability, Downloads, and Batches

- **Check pairs, not individual languages**: Use [`LanguageAvailability.supportedLanguages`](https://developer.apple.com/documentation/translation/languageavailability/supportedlanguages) for pickers (prefer its returned `Locale.Language` values) and [`await status(from:to:)`](https://developer.apple.com/documentation/translation/languageavailability/status(from:to:)) for a pair: `.installed` (ready), `.supported` (requires download), `.unsupported` (do not offer; same-language variants like `en-GB` -> `en-US` are unsupported). [`status(for:to:)`](https://developer.apple.com/documentation/translation/languageavailability/status(for:to:)) throws on unidentified text and recommends >= 20 characters.
- **`nil` source/target**: `nil` source enables auto-detection (prompting the user if ambiguous); `nil` target picks from user's preferred languages.
- **On-device downloads & errors**: A view-provided session prompts to download missing models during [`translate(_:)`](https://developer.apple.com/documentation/translation/translationsession/translate(_:)-4m20l) (can take minutes). Dismissing the download sheet throws `CocoaError.userCancelled` while downloading continues in the background.
- **`prepareTranslation()`**: Optional pre-download prompt ([docs](https://developer.apple.com/documentation/translation/translationsession/preparetranslation())). Requires a non-`nil` source (throws `unableToIdentifyLanguage` if `nil`) and returns without prompting if assets are already installed **or currently downloading**—always keep error handling on `translate`.
- **Batch ordering**: All strings in a batch must share one source language. [`translations(from:)`](https://developer.apple.com/documentation/translation/translationsession/translations(from:)) returns responses in request order. [`translate(batch:)`](https://developer.apple.com/documentation/translation/translationsession/translate(batch:)) streams responses incrementally and may arrive out of order—assign a durable `clientIdentifier` on each `TranslationSession.Request` and correlate by ID, never by live array index.

*Verification notes*: Translation view definitions were Swift 6 typechecked against iOS/macOS 27 SDKs; Apple's [translation sample](https://developer.apple.com/documentation/translation/translating-text-within-your-app) requires macOS or a physical iOS device (does not translate in iOS/iPadOS Simulator), so test language downloads, refusals, repeat requests, and batch correlation on real hardware or macOS.

## Sources

- https://levelup.gitconnected.com/swiftui-in-app-translation-from-simple-one-liner-to-beyond-a5ddb9158396
