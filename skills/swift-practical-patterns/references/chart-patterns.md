# Accessible pattern fills for categorical Swift Charts

Use this reference when filled categorical marks in Swift Charts (`BarMark`, `AreaMark`, `SectorMark`, `RectangleMark`) need repeating visual patterns alongside color—especially when enabling them only under [`accessibilityDifferentiateWithoutColor`](https://developer.apple.com/documentation/swiftui/environmentvalues/accessibilitydifferentiatewithoutcolor). Programmatic `Image` tiles and `ImagePaint` work with Swift Charts from iOS 16 / macOS 13+; environment-aware custom [`ShapeStyle.resolve(in:)`](https://developer.apple.com/documentation/swiftui/shapestyle/resolve(in:)) requires iOS 17 / macOS 14+.

Apple documentation and Xcode 27.2 SDK interfaces verified 2026-11-29.

## Match the visual channel to the mark type

- **Use `foregroundStyle(by:)` + `chartForegroundStyleScale` for filled marks:** Passing a custom `ShapeStyle` (such as an `ImagePaint`-backed pattern) through [`chartForegroundStyleScale(domain:range:type:)`](https://developer.apple.com/documentation/swiftui/view/chartforegroundstylescale(domain:range:type:)) (or `mapping:`) applies the pattern to filled marks (`BarMark`, `AreaMark`, `SectorMark`, `RectangleMark`) **and** automatically propagates the same fill into Swift Charts' generated legend. Do not replace `foregroundStyle(by:)` with manual per-mark `.foregroundStyle(...)`, which loses the shared scale and legend. [foregroundStyle(by:)](https://developer.apple.com/documentation/charts/chartcontent/foregroundstyle(by:))
- **Use built-in shape/stroke channels for thin marks:** Repeating tile fills do not read clearly on thin strokes or small scatter dots. For `PointMark`, `LineMark`, and `RuleMark`, pair color with [`symbol(by:)`](https://developer.apple.com/documentation/charts/chartcontent/symbol(by:)) (`chartSymbolScale`) or [`lineStyle(by:)`](https://developer.apple.com/documentation/charts/chartcontent/linestyle(by:)) (`chartLineStyleScale`) instead of tiled fills.

## Encapsulate Differentiate Without Color in a `nonisolated` `ShapeStyle`

On iOS 17+ / macOS 14+, conform a pattern wrapper to [`ShapeStyle`](https://developer.apple.com/documentation/swiftui/shapestyle) and implement [`resolve(in:)`](https://developer.apple.com/documentation/swiftui/shapestyle/resolve(in:)) so the style itself switches between `AnyShapeStyle(base)` and `AnyShapeStyle(patternPaint)` based on `environment.accessibilityDifferentiateWithoutColor`. The chart keeps one `.chartForegroundStyleScale` definition regardless of the user's accessibility setting. (`accessibilityDifferentiateWithoutColor` is read-only in public SwiftUI; test it through Accessibility Inspector, Simulator/device Accessibility settings, or Xcode Preview overrides rather than writing it in production code.)

- **Swift 6 with `MainActor` default isolation:** `ShapeStyle` inherits `Sendable`, and `resolve(in:)` is a `nonisolated` requirement. Under Swift 6 with `MainActor` default isolation (Swift 6.2+ / Xcode 26+), an unannotated `struct` conforming to `ShapeStyle` fails to compile (`#ConformanceIsolation`). Mark the wrapper type (and any convenience `ShapeStyle` extensions) `nonisolated`, and keep stored properties `Sendable`. (On older Swift 6.0/6.1 toolchains that do not support `nonisolated` on type/extension declarations, default isolation is already `nonisolated`.)
- **Heterogeneous base styles:** The `range:` array in `chartForegroundStyleScale(domain:range:)` must have a uniform `ShapeStyle` element type. Mixing different `Base` types (for example, `Color` and `HierarchicalShapeStyle`) requires erasing either the wrapper (`AnyShapeStyle(style)`) or `Base` (`PatternFill<AnyShapeStyle>`).
- **iOS 16 / macOS 13 deployment targets:** `ShapeStyle.resolve(in:)` is unavailable before iOS 17 / macOS 14. Read `@Environment(\.accessibilityDifferentiateWithoutColor)` in the chart view and pass `[AnyShapeStyle]` selecting `AnyShapeStyle(base)` or `AnyShapeStyle(pattern.patternPaint)` to `chartForegroundStyleScale`.

## Design seamless, legible programmatic tiles

[`Image(size:label:opaque:colorMode:renderer:)`](https://developer.apple.com/documentation/swiftui/image/init(size:label:opaque:colormode:renderer:)) wrapped in [`ImagePaint(image:)`](https://developer.apple.com/documentation/swiftui/imagepaint) creates repeating pattern fills without shipping image assets. Because the renderer closure runs during drawing in the active SwiftUI environment, `context.fill(..., with: .style(base))` still resolves dynamic Light/Dark colors and semantic styles such as `.tint`.

- **Wrap diagonal strokes across tile edges:** Drawing one diagonal across a square tile leaves blank notches in the opposite corners when tiled. Draw three parallel diagonals offset by `[-size.width, 0, size.width]` and extend their endpoints past the tile bounds so strokes join seamlessly across adjacent tiles.
- **Keep tile dimensions small enough for legends and narrow bars:** Swift Charts' default legend swatches are small (~8 pt). A compact tile (such as `8 × 8` pt) remains recognizable inside both legend swatches and narrow stacked bars, whereas an oversized tile can cause small swatches or segments to miss the pattern stroke and look solid.
- **Check contrast on dark base colors:** Darkening via `context.blendMode = .multiply` with `.black.opacity(0.3)` works well on bright and mid-tone fills (such as system yellow, green, or indigo), but contrast shrinks sharply on very dark base colors (and drops to zero on pure black). Test patterns in both Light and Dark appearances and under color-vision simulation; for dark palettes, switch to a lighter translucent ink or adjust ink polarity from the resolved base color rather than assuming `.multiply` black remains visible.

Complete pattern style and chart view definitions for iOS 17+ / macOS 14+ (the chart and tile builder themselves work on iOS 16 / macOS 13 if you replace `ShapeStyle.resolve(in:)` with an `@Environment` switch).

```swift
import Charts
import SwiftUI

@available(iOS 16.0, macOS 13.0, tvOS 16.0, watchOS 9.0, *)
nonisolated struct PatternFill<Base: ShapeStyle>: Sendable {
    enum Pattern: Sendable {
        case checkerboard, dots, diagonalStripes
    }

    let base: Base
    let pattern: Pattern

    var patternPaint: ImagePaint {
        let size = CGSize(width: 8, height: 8)
        let image = Image(size: size) { context in
            context.fill(
                Path(CGRect(origin: .zero, size: size)),
                with: .style(base)
            )
            context.blendMode = .multiply
            let ink = GraphicsContext.Shading.color(.black.opacity(0.3))

            switch pattern {
            case .checkerboard:
                let half = size.width / 2
                var squares = Path()
                squares.addRect(CGRect(x: 0, y: 0, width: half, height: half))
                squares.addRect(CGRect(x: half, y: half, width: half, height: half))
                context.fill(squares, with: ink)
            case .dots:
                let dot = CGRect(x: 2.5, y: 2.5, width: 3, height: 3)
                context.fill(Path(ellipseIn: dot), with: ink)
            case .diagonalStripes:
                var stripes = Path()
                for offset in [-size.width, 0, size.width] {
                    stripes.move(to: CGPoint(x: offset - size.width, y: size.height * 2))
                    stripes.addLine(to: CGPoint(x: offset + size.width * 2, y: -size.height))
                }
                context.stroke(stripes, with: ink, lineWidth: 2)
            }
        }
        return ImagePaint(image: image)
    }
}

@available(iOS 17.0, macOS 14.0, tvOS 17.0, watchOS 10.0, *)
extension PatternFill: ShapeStyle {
    nonisolated func resolve(in environment: EnvironmentValues) -> some ShapeStyle {
        guard environment.accessibilityDifferentiateWithoutColor else {
            return AnyShapeStyle(base)
        }
        return AnyShapeStyle(patternPaint)
    }
}

@available(iOS 16.0, macOS 13.0, tvOS 16.0, watchOS 9.0, *)
nonisolated extension ShapeStyle {
    var checkerboard: PatternFill<Self> { PatternFill(base: self, pattern: .checkerboard) }
    var dotted: PatternFill<Self> { PatternFill(base: self, pattern: .dots) }
    var striped: PatternFill<Self> { PatternFill(base: self, pattern: .diagonalStripes) }
}

struct CategoryUsage: Identifiable {
    let id: String
    let month: Date
    let source: String
    let kilowattHours: Double
}

@available(iOS 17.0, macOS 14.0, tvOS 17.0, watchOS 10.0, *)
struct PatternedEnergyChart: View {
    let usage: [CategoryUsage]

    var body: some View {
        Chart(usage) { entry in
            BarMark(
                x: .value("Month", entry.month, unit: .month),
                y: .value("Energy", entry.kilowattHours)
            )
            .foregroundStyle(by: .value("Source", entry.source))
        }
        .chartForegroundStyleScale(
            domain: ["Grid", "Battery", "Solar"],
            range: [
                Color.indigo.checkerboard,
                Color.green.dotted,
                Color.yellow.striped
            ]
        )
    }
}
```

## Verification and remaining boundaries

Official documentation and SDK interfaces verified 2026-11-29 using Xcode 27.2 (27B52), Apple Swift 6.4.2 (swiftlang-6.4.2.1.9). The exact Swift block above passed `swiftc -typecheck` with `-warnings-as-errors` and `-strict-concurrency=complete` across Swift 6 (`nonisolated` and `MainActor` default isolation) and Swift 5 (`nonisolated` default isolation) targeting arm64 iOS 16.0 (`iPhoneOS27.2.sdk`) and arm64 macOS 13.0 (`MacOSX27.2.sdk`), preserving the `@available(iOS 17.0, macOS 14.0, ...)` gates on `ShapeStyle` conformance and `PatternedEnergyChart`. A negative check confirmed omitting `nonisolated` on `PatternFill` fails under Swift 6 with `-default-isolation MainActor` (`#ConformanceIsolation`).

Local macOS 27.2 arm64 `ImageRenderer` checks (at `2x` scale, toggling Differentiate Without Color in-process via SwiftUI's internal environment key) verified:

- A dynamic Light/Dark `NSColor`-backed `Color` and semantic `.tint` resolved correctly inside `Image(size:renderer:)` in both Light and Dark appearances when patterned.
- On `BarMark` (`PatternedEnergyChart`), `AreaMark`, and `SectorMark`, enabling Differentiate Without Color changed pixels in the chart marks (`61,279` / `80,359` / `57,323` pixels) and in the trailing legend swatch region of `PatternedEnergyChart` (`220` pixels). `RectangleMark` uses the same `ShapeStyle` channel contract and was not separately rendered.
- For an `8 × 8` pt diagonal-stripe tile, a single centered stroke left `topLeft` and `bottomRight` corners untouched (`255.0` white), whereas three strokes offset by `[-8, 0, 8]` filled both corners and center (`0.0` black).
- With `.multiply` and `.black.opacity(0.3)`, peak-to-trough tile luminance difference measured `59.8` on system `.yellow`, `29.3` on `.indigo`, `6.6` on dark navy (`rgb(0.08, 0.08, 0.2)`), and `0.0` on `.black`.

iOS runtime execution, physical display rendering at `@3x`, live OS Accessibility preference toggling without app relaunch, `RectangleMark` rendering, VoiceOver/Audio Graph behavior, high-contrast/increased-contrast system modes, scrolling chart animation, and large-dataset rendering performance were not tested locally.

## Sources

- [Distinctive patterns for categorical data in Swift Charts](https://nilcoalescing.com/blog/DistinctivePatternsForCategoricalDataInSwiftCharts) (2026-11-25)
