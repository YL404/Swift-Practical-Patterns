# Text, Rich Editing, SF Symbols, Images, and Vector Assets

**Use when**: Choosing verbatim vs localized `Text`, building rich `AttributedString` editors, styling custom fonts/measurements/Markdown/line height, embedding or animating SF Symbols, loading/caching/downsampling images, or configuring vector PDF assets.
**Skip if**: Managing String Catalogs, `LocalizedStringResource`, `#bundle`, or runtime `Translation` ([localization-and-translation.md](localization-and-translation.md)), or Dynamic Type/VoiceOver policy ([accessibility-and-hig.md](accessibility-and-hig.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## `Text` Initialization: Localized vs Verbatim

- **Default to `Text("...")`** for user-facing string literals (uses `LocalizedStringKey` and enables inline Markdown).
- **Pass `String` variables directly** (`Text(filename)`)—the `StringProtocol` overload automatically bypasses localization and Markdown parsing; no `verbatim:` wrapper is needed.
- **Use `Text(verbatim: "...")`** only for string literals that must explicitly skip localization (e.g., debug tokens, fixed identifiers).
- Prefer `.foregroundStyle(_:)` over `.foregroundColor(_:)` on `Text` to support `ShapeStyle` (gradients, materials, hierarchical styles).

## Styled Text Editing (iOS 26+ / macOS 26+ / visionOS 26+)

`TextEditor(text: Binding<AttributedString>, selection: Binding<AttributedTextSelection>? = nil)` provides built-in rich-text editing (bold, italic, standard commands). **`TextEditor` is unavailable on watchOS and tvOS.**

### Inspecting and Transforming Selection

`AttributedTextSelection` is opaque, `Equatable`, and `Sendable`. It can represent discontiguous ranges (`RangeSet`), so never assume a single `Range`:

- **Inspect indices**: `selection.indices(in: text)` returns `.insertionPoint(Index)` or `.ranges(RangeSet<AttributedString.Index>)`; `selection.affinity(in:)` reports caret direction.
- **Read attributes for toolbar state**: Use `selection.typingAttributes(in: text)` (works for both a bare caret and selected ranges). Use `selection.attributes(in: text)[\.underlineStyle]` to detect mixed values across a range.
- **Mutate attributes**: Use `text.transformAttributes(in: &selection) { container in ... }`. Because `selection` is `inout`, transforming at an insertion point updates typing attributes so newly typed characters inherit the change.
- **Edit text safely**: Use `text.replaceSelection(&selection, with:)` or `replaceSelection(&selection, withCharacters:)` so SwiftUI keeps the selection valid. Foundation's `transform(updating:)` operates on raw index ranges, not `AttributedTextSelection`.

### Resolving Fonts for Bold/Italic Toggles

Declarative `Font` values (`.body`, `.headline`) do not expose weight/italic flags directly. Resolve against `@Environment(\.fontResolutionContext)` with a `.default` fallback for unstyled runs:

```swift
@Environment(\.fontResolutionContext) private var fontResolutionContext

private func toggleBold() {
    text.transformAttributes(in: &selection) { container in
        let font = container.font ?? .default
        let resolved = font.resolve(in: fontResolutionContext)
        container.font = font.bold(!resolved.isBold)
    }
}
```

### Constraining Allowed Formatting

Implement `AttributedTextFormattingDefinition` with a closed `AttributeScope` and constraints (`ValueConstraint` or custom `AttributedTextValueConstraint`) and apply via **`.attributedTextFormattingDefinition(_:)`** (not `textFormattingDefinition(_:)`). Out-of-scope attributes are stripped on paste/edit, keeping persisted documents closed.

```swift
struct BrandFormatting: AttributedTextFormattingDefinition {
    struct Scope: AttributeScope {
        let foregroundColor: AttributeScopes.SwiftUIAttributes.ForegroundColorAttribute
        let font: AttributeScopes.SwiftUIAttributes.FontAttribute
    }

    var body: some AttributedTextFormattingDefinition<Scope> {
        ValueConstraint(for: \.foregroundColor, values: [.primary, .red], default: .primary)
    }
}

TextEditor(text: $text, selection: $selection)
    .attributedTextFormattingDefinition(BrandFormatting())
```

## Read-Only Attributed Text, Custom Fonts, Markdown, and Line Height

### Custom Fonts

SwiftUI silently falls back to the system font when a custom font fails to load ([Apple custom-font guide](https://developer.apple.com/documentation/swiftui/applying-custom-fonts-to-text)):

- **Platform registration differs**: iOS/iPadOS requires bundle-relative file paths (with extensions) in `UIAppFonts`; native macOS uses a folder path in `ATSApplicationFontsPath`. Installing a font on your dev Mac does not bundle it for iOS.
- **Use the PostScript name** in [`Font.custom(_:size:relativeTo:)`](https://developer.apple.com/documentation/swiftui/font/custom(_:size:relativeTo:)), not the filename or Font Book display family.
- **No synthetic bold/italic**: If `.bold()` or `.italic()` has no effect, the font family lacks that bundled face.

### Styling Measurement Units Without Splitting Strings

Format with [`Measurement.FormatStyle.attributed`](https://developer.apple.com/documentation/foundation/measurement/attributedstyle) (passing `@Environment(\.locale)` and an explicit `usage:` such as [`.asProvided`](https://developer.apple.com/documentation/foundation/measurementformatunitusage/asprovided)), then transform [`MeasurementAttribute`](https://developer.apple.com/documentation/foundation/attributescopes/foundationattributes/measurementattribute/component) runs where `.value == .unit`:

```swift
func unitStyledMeasurement<U: Dimension>(
    _ value: Measurement<U>,
    format: Measurement<U>.FormatStyle,
    unitFont: Font
) -> AttributedString {
    format.attributed.format(value).transformingAttributes(
        AttributeScopes.FoundationAttributes.MeasurementAttribute.self,
        AttributeScopes.SwiftUIAttributes.FontAttribute.self
    ) { component, font in
        if component.value == .unit { font.value = unitFont }
    }
}
```

Attributed styles override outer view modifiers on `Text`. Note `.narrow` selects the shortest locale representation—it preserves locale-specific separators (e.g., U+202F in `fr_FR`, U+0020 in `ar_EG`).

### Markdown and Link Policies

- **`Text` inline subset**: Localized literals in `Text` parse with `inlineOnlyPreservingWhitespace` (emphasis, strong, strikethrough, inline code, links). Headings, lists, block quotes, code blocks, tables, images (`imageURL`), and hard/soft line breaks are **not** rendered by a single `Text`; parse block Markdown into `AttributedString` and lay out separate views.
- **Custom Markdown attributes**: Define a `CodableAttributedStringKey & MarkdownDecodableAttributedStringKey`, nest `AttributeScopes.SwiftUIAttributes` in a custom `AttributeScope`, parse with [`allowsExtendedAttributes: true`](https://developer.apple.com/documentation/foundation/attributedstring/markdownparsingoptions/allowsextendedattributes) (JSON5 syntax, e.g. `^[Check address](noticeTone: 'warning')`), then map decoded runs to SwiftUI rendering attributes (`ForegroundColorAttribute`, etc.)—decoding alone draws nothing. *Runtime caveat*: local macOS 27 checks decoded scoped custom keys even when `allowsExtendedAttributes` was `false`; enforce document safety via the declared scope and decoder rather than relying on that flag alone.
- **Link handling**: Attach [`.environment(\.openURL, OpenURLAction(handler:))`](https://developer.apple.com/documentation/swiftui/openurlaction) to allowlist/discard URLs (`.handled` means your app handled it and opens nothing; [`.systemAction(prefersInApp: true)`](https://developer.apple.com/documentation/swiftui/openurlaction/result/systemaction(_:prefersinapp:)) requests an in-app browser on iOS/macOS 26+). When only the in-app preference is needed on 26+, use [`.onOpenURL(prefersInApp: true)`](https://developer.apple.com/documentation/swiftui/view/onopenurl(prefersinapp:)).

### Paragraph Line Height vs Line Spacing (iOS/macOS 26+)

- [`.lineHeight(_:)`](https://developer.apple.com/documentation/swiftui/view/lineheight(_:)) (`AttributedString.LineHeight`) controls **baseline-to-baseline distance**: `.multiple(factor:)` (scales with Dynamic Type), `.leading(increase:)` (fixed point increase), `.exact(points:)` (fixed total height; does **not** scale with Dynamic Type), presets `.normal`/`.tight`/`.loose`, and `.variable` (font metrics).
- [`.lineSpacing(_:)`](https://developer.apple.com/documentation/swiftui/view/linespacing(_:)) sets the gap between the bottom of one line and top of the next—values are not interchangeable with `lineHeight`. The three numeric `LineHeight` rules ignore effective ascent/descent, so verify mixed scripts and accessibility text sizes.

## SF Symbols: Inline, Catalog Validation, Colors, and Effects

### Inline SF Symbols in Localized `Text`

Pass `Image(systemName:)` directly inside a `Text("Tap \(Image(systemName: "arrow.down.circle")) to download.")` literal (or explicitly typed `LocalizedStringKey`) so SwiftUI selects the [`Image` interpolation overload](https://developer.apple.com/documentation/swiftui/localizedstringkey/stringinterpolation/appendinterpolation(_:)-5m52e). Prebuilding a `String` breaks both localization and image embedding.

Applying `.foregroundStyle(_:)` directly to `Image` returns `some View`, losing the `Image` interpolation path. Wrap in `Text(Image(...))` and apply the [`Text`-specific `foregroundStyle`](https://developer.apple.com/documentation/swiftui/text/foregroundstyle(_:)) (which returns `Text` and matches the [`Text` interpolation overload](https://developer.apple.com/documentation/swiftui/localizedstringkey/stringinterpolation/appendinterpolation(_:)-4qyfo)). Modifiers returning `Image` (like [`Image.renderingMode(_:)`](https://developer.apple.com/documentation/swiftui/image/renderingmode(_:))) preserve the `Image` path.

```swift
func styledInstruction() -> Text {
    let symbol = Text(Image(systemName: "arrow.down.circle")).foregroundStyle(.green)
    let message: LocalizedStringKey = "Tap \(symbol) to download."
    return Text(message)
}
```

### Validating Names & Mode Availability (SF Symbols 27 CLI)

`Image(systemName:)` compiles even with nonexistent names. With [SF Symbols 27](https://developer.apple.com/sf-symbols/) installed, verify names and per-mode availability before shipping:

```bash
sfs="/Applications/SF Symbols.app/Contents/Executables/sfsymbols"
"$sfs" search sun.max --match-style nameContains --min-platform iOS15 --min-platform macOS12
"$sfs" search heart.fill --match-style exactName --min-platform iOS13 --json
```

- Check both returned `name` and `modernName` for renamed symbols (e.g., iOS 13 `bin.xmark` vs `xmark.bin`).
- `--min-platform` checks symbol existence, **not** rendering-mode support: inspect the JSON `availability` map per mode (`heart.fill` exists on iOS 13, but its multicolor data starts at iOS 15).
- `export --format png|pdf` renders artwork (`--point-size` sets typography, not a guaranteed square canvas); SVG export produces an editable [custom symbol template](https://developer.apple.com/documentation/technologyoverviews/custom-sf-symbols).

### Color Modes, Variable Value, and Effects

- **Rendering modes**: `.monochrome` (single style), `.hierarchical` (depth from one style), [`.palette`](https://developer.apple.com/documentation/swiftui/symbolrenderingmode/palette) (maps authored hierarchy levels to 2–3 `foregroundStyle` arguments; passing 2–3 styles selects palette automatically), and [`.multicolor`](https://developer.apple.com/documentation/swiftui/symbolrenderingmode/multicolor) (can mix inherent colors *and* `foregroundStyle`—do not assume `foregroundStyle` is always ignored or replaces every layer).
- **State vs animation**: [`Image(systemName:variableValue:)`](https://developer.apple.com/documentation/swiftui/image/init(systemname:variablevalue:)) (normalized `0...1`) renders static state magnitude (unsupported symbols ignore it); `.symbolEffect(.variableColor)` is an animation and does not convey progress.
- **Match effect API to intent and protocol**:
  - Ongoing state: [`.symbolEffect(_:options:isActive:)`](https://developer.apple.com/documentation/swiftui/view/symboleffect(_:options:isactive:)) (`IndefiniteSymbolEffect`; note `.scale` holds a state while `.pulse` repeats).
  - Discrete event: [`.symbolEffect(_:options:value:)`](https://developer.apple.com/documentation/swiftui/view/symboleffect(_:options:value:)) (`DiscreteSymbolEffect` + `Equatable` trigger; must change value per event; not an event queue).
  - Swapping symbol in retained view: [`.contentTransition(.symbolEffect(.replace))`](https://developer.apple.com/documentation/swiftui/contenttransition/symboleffect(_:options:)) (`ContentTransitionSymbolEffect`; keep view identity, no `.id` swap).
  - Conditional insert/remove: [`.transition(.symbolEffect)`](https://developer.apple.com/documentation/swiftui/transition/symboleffect) (`TransitionSymbolEffect`).
  - Gate newer effects separately: [`.breathe`](https://developer.apple.com/documentation/symbols/breathesymboleffect) (iOS 18/macOS 15), [`.drawOn`](https://developer.apple.com/documentation/symbols/drawonsymboleffect) (iOS/macOS 26 + draw data).
  - Honor Reduce Motion with `isActive: active && !reduceMotion`, [`.symbolEffectsRemoved(reduceMotion)`](https://developer.apple.com/documentation/swiftui/view/symboleffectsremoved(_:)), or `.contentTransition(reduceMotion ? .identity : .symbolEffect(.replace))`.

## Images: `AsyncImage`, Downsampling, Memory, and Vector PDFs

### `AsyncImage` and OS 27 HTTP Caching

Always handle `.empty`, `.success`, `.failure`, and `@unknown default` phases when using the phase-based `AsyncImage(url:)`.

- **OS 27 automatic HTTP caching**: On aligned OS 27 runtimes, `AsyncImage(url:)` honors standard HTTP cache headers automatically—even for apps with older deployment targets. Do not add a custom cache or third-party library solely for standard HTTP caching; inspect server cache headers first.
- **SDK 27 request & session control** (iOS/macOS/watchOS/tvOS/visionOS 27+; gate with `#available` for older targets):
  - `AsyncImage(request:)` (bare, `content:/placeholder:`, or `transaction:/content:` phase closure) accepts a `URLRequest` with explicit `cachePolicy` (`.returnCacheDataElseLoad`, `.reloadRevalidatingCacheData`, etc.).
  - `.asyncImageURLSession(_:)` injects a configured `URLSession` and `URLCache` into a subtree.

```swift
if #available(iOS 27, macOS 27, *) {
    AsyncImage(request: URLRequest(url: imageURL, cachePolicy: .returnCacheDataElseLoad)) { image in
        image.resizable().scaledToFit()
    } placeholder: {
        ProgressView()
    }
    .asyncImageURLSession(Self.imageSession)
} else {
    AsyncImage(url: imageURL) { phase in
        switch phase {
        case .empty: ProgressView()
        case .success(let image): image.resizable().scaledToFit()
        case .failure: Image(systemName: "photo").foregroundStyle(.secondary)
        @unknown default: EmptyView()
        }
    }
}
```

### Off-Main-Thread Downsampling and `UIImage` Memory

- **Optional optimization for `UIImage(data:)` in lists/grids**: Decoding full-resolution images on the main thread spikes memory and hitches scrolling. Suggest downsampling with ImageIO inside an `actor` when large images are displayed at small sizes in scrollable containers—read `@Environment(\.displayScale)` in the view and pass it into the actor (never consult global `UIScreen.main`):

```swift
actor ImageProcessor {
    func downsample(data: Data, targetSize: CGSize, scale: CGFloat) -> UIImage? {
        let maxPixel = max(targetSize.width, targetSize.height) * scale
        let sourceOptions: [CFString: Any] = [kCGImageSourceShouldCache: false]
        guard let source = CGImageSourceCreateWithData(data as CFData, sourceOptions as CFDictionary) else {
            return nil
        }
        let options: [CFString: Any] = [
            kCGImageSourceCreateThumbnailFromImageAlways: true,
            kCGImageSourceThumbnailMaxPixelSize: maxPixel,
            kCGImageSourceCreateThumbnailWithTransform: true,
            kCGImageSourceShouldCacheImmediately: true
        ]
        guard let cgImage = CGImageSourceCreateThumbnailAtIndex(source, 0, options as CFDictionary) else {
            return nil
        }
        return UIImage(cgImage: cgImage)
    }
}
```

- **Avoid unbounded system cache**: `UIImage(named:)` retains decoded bitmaps in the system cache. For single-use or rapidly rotating files, load via `UIImage(contentsOfFile:)`; for processed images, store in a bounded `NSCache` with `countLimit`.

### Scaling Vector PDF Assets (iOS/iPadOS)

- **Single Scale** (omitting `scale` in `Contents.json`) only shares one source across display scales; it does **not** retain vector geometry at runtime.
- **Preserve Vector Data** (`"preserves-vector-representation": true` in `Contents.json`'s `properties`) retains vector paths so iOS can re-rasterize cleanly when enlarged beyond natural size ([Asset Catalog spec](https://developer.apple.com/library/archive/documentation/Xcode/Reference/xcode_ref-Asset_Catalog_Format/ImageSetType.html), [WWDC18 227](https://developer.apple.com/videos/play/wwdc2018/227/)). Fixed-size assets do not need it.
- **Diagnosing persistent blur**: Confirm the PDF contains actual vector paths (not an embedded bitmap), verify nothing flattens it to a fixed bitmap before scaling, and check sub-pixel stroke alignment on thin lines. Note `assetutil --info` can report a Vector rendition even when preservation is disabled (differing only in scale metadata).

*Verification notes*: Measurement formatting across 4 locales/3 widths, custom Markdown decoding, SF Symbols 27 CLI queries/exports, and `actool` PDF compilation were verified locally on Xcode 27.1 / macOS 27; rich-text editor runtime UI, font rendering, and physical iOS display output rely on Apple documentation.

## Sources

- https://nilcoalescing.com/blog/StylingMeasurementUnitFontsInSwiftUI/
- https://artemnovichkov.com/blog/rendering-markdown-in-swiftui
- https://nilcoalescing.com/blog/AdjustingLineHeightInSwiftUIOniOS26/
- https://www.swiftyplace.com/blog/swiftui-font-and-texts
- https://nilcoalescing.com/blog/EmbeddingSFSymbolsInSwiftUIText/
- https://artemnovichkov.com/blog/sf-symbols-from-the-command-line-and-ai-agents
- https://nilcoalescing.com/blog/CustomizingTheAppearanceOfSymbolImagesInSwiftUI/
- https://nilcoalescing.com/blog/AnimatingSFSymbolsInSwiftUI/
- https://livsycode.com/best-practices/why-your-vector-pdf-looks-blurry/
