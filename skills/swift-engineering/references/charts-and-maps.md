# Swift Charts and MapKit Overlays

**Use when**: Building 2D or 3D Swift Charts (`Chart`, `Chart3D`), axes, selection, `ChartProxy` gestures, accessible pattern fills, dimming masks, sunburst/calendar charts, Audio Graphs, or SwiftUI MapKit camera framing and geographic overlays.
**Skip if**: General accessibility/HIG rules ([accessibility-and-hig.md](accessibility-and-hig.md)), view layout/geometry ([layout-geometry-and-margins.md](layout-geometry-and-margins.md)), or rendering/compositing groups ([animations-and-rendering.md](animations-and-rendering.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## Swift Charts Core Architecture

Always `import Charts`. Use `Identifiable` data models (or explicit `Chart(data, id:)`) so Swift Charts preserves mark identity and animates updates automatically inside `withAnimation`.

### Marks, Plots, and `Chart3D`

- **Core marks**: `BarMark` (`stacking:` `.standard`, `.normalized`, `.center`, `.unstacked`), `LineMark` (`.interpolationMethod(.monotone | .linear | .cardinal | .catmullRom | .stepStart | .stepCenter | .stepEnd)`), `AreaMark` (including ranged `yStart`/`yEnd` bands), `PointMark`, `RectangleMark`, `RuleMark` (goals, thresholds, selection cursors), `SectorMark` (`innerRadius`, `angularInset`).
- **Vectorized & function plots** (iOS 18+): `BarPlot`, `LinePlot`, `AreaPlot`, `PointPlot`, `RectanglePlot`, `RulePlot`, `SectorPlot`. `LinePlot` and `AreaPlot` also plot closures (`LinePlot(x: "x", y: "sin(x)") { sin($0) }`).
- **`Chart3D` (iOS 26+)**: Supports 3D `PointMark`, `RectangleMark`, `RuleMark`, and `SurfacePlot(x:y:z:) { x, z in ... }`. Configure via `.chart3DCameraProjection(.orthographic | .perspective)` and `.chart3DPose(.default | .front | .back | .left | .right)` or `azimuth:`/`inclination:`. Supports natural 3D rotation gestures on visionOS. Gate with `#available(iOS 26, *)` for older targets.

### Modifier Scope, Axes, and Scrolling

- **Scope strictly**: Apply chart-wide modifiers (`chartXAxis`, `chartYScale`, `chartPlotStyle`, `chartXSelection`, `chartLegend`, `chartForegroundStyleScale`) to `Chart`, never to individual marks. If gating chart modifiers with `#available`, duplicate the `Chart` expression because modifiers change return types.
- **Axes**: Customize dense ticks with `AxisMarks(preset:position:values:)` (`values:` `.stride(by:)`, `.automatic(desiredCount:)`, or explicit array) containing `AxisGridLine()`, `AxisTick()`, and `AxisValueLabel(collisionResolution:orientation:)`. Pin domains via `.chartXScale(domain:)` / `.chartYScale(domain:)` when visual comparisons must stay stable.
- **Scrollable charts**: Combine `.chartScrollableAxes(.horizontal)`, `.chartXVisibleDomain(length:)`, and `.chartScrollPosition(x: $scrollX)`.

### Selection APIs and `ChartProxy`

- **Built-in selection**: `chartXSelection(value:)` / `chartYSelection(value:)` for single values, `chartXSelection(range:)` / `chartYSelection(range:)` (`ClosedRange`) for brushed spans, and `chartAngleSelection(value:)` for `SectorMark` (no built-in angle range overload).
- **Selection returns axis values, not models**: Map the bound plottable value back to your domain record.
- **Custom touch handling**: Use `.chartOverlay` / `.chartBackground` / `.chartGesture` with `ChartProxy` (`plotFrame`, `value(atX:as:)`, `position(forX:)`, `selectXValue(at:)`). Subtract `geometry[plotFrame].origin` before calling `proxy.value(atX:as:)`.

### Categorical Channels and Accessible Pattern Fills

Always encode categories via [`foregroundStyle(by: .value(...))`](https://developer.apple.com/documentation/charts/chartcontent/foregroundstyle(by:)) + [`chartForegroundStyleScale`](https://developer.apple.com/documentation/swiftui/view/chartforegroundstylescale(domain:range:type:))—manual per-mark `.foregroundStyle(.red)` suppresses legends and breaks accessibility.

- **Thin marks (`PointMark`, `LineMark`, `RuleMark`)**: Pair color with [`symbol(by:)`](https://developer.apple.com/documentation/charts/chartcontent/symbol(by:)) (`chartSymbolScale`) or [`lineStyle(by:)`](https://developer.apple.com/documentation/charts/chartcontent/linestyle(by:)) (`chartLineStyleScale`) instead of tile fills.
- **Filled marks (`BarMark`, `AreaMark`, `SectorMark`, `RectangleMark`) under Differentiate Without Color**: Encapsulate [`Image(size:renderer:)`](https://developer.apple.com/documentation/swiftui/image/init(size:label:opaque:colormode:renderer:)) + [`ImagePaint`](https://developer.apple.com/documentation/swiftui/imagepaint) inside a `ShapeStyle` implementing [`resolve(in:)`](https://developer.apple.com/documentation/swiftui/shapestyle/resolve(in:)) checking [`environment.accessibilityDifferentiateWithoutColor`](https://developer.apple.com/documentation/swiftui/environmentvalues/accessibilitydifferentiatewithoutcolor). Passing it to `chartForegroundStyleScale` propagates the pattern to both marks and legend swatches automatically.
- **Swift 6 `MainActor` default isolation**: `ShapeStyle` inherits `Sendable` and `resolve(in:)` is `nonisolated`; mark the pattern wrapper and `ShapeStyle` extensions `nonisolated` to avoid `#ConformanceIsolation` errors. Erase heterogeneous base styles with `AnyShapeStyle`.
- **Tile craft**: Keep tiles small (~`8 × 8` pt) so ~8 pt legend swatches remain recognizable; draw diagonal stripes at offsets `[-size.width, 0, size.width]` extending past tile bounds so edges tile seamlessly; `.multiply` with `.black.opacity(0.3)` loses contrast on dark/black bases—switch ink polarity for dark palettes.

```swift
nonisolated struct PatternFill<Base: ShapeStyle>: Sendable, ShapeStyle {
    enum Pattern: Sendable { case checkerboard, dots, diagonalStripes }
    let base: Base
    let pattern: Pattern

    nonisolated func resolve(in environment: EnvironmentValues) -> some ShapeStyle {
        guard environment.accessibilityDifferentiateWithoutColor else {
            return AnyShapeStyle(base)
        }
        let size = CGSize(width: 8, height: 8)
        let image = Image(size: size) { context in
            context.fill(Path(CGRect(origin: .zero, size: size)), with: .style(base))
            context.blendMode = .multiply
            let ink = GraphicsContext.Shading.color(.black.opacity(0.3))
            switch pattern {
            case .checkerboard:
                let half = size.width / 2
                var path = Path()
                path.addRect(CGRect(x: 0, y: 0, width: half, height: half))
                path.addRect(CGRect(x: half, y: half, width: half, height: half))
                context.fill(path, with: ink)
            case .dots:
                context.fill(Path(ellipseIn: CGRect(x: 2.5, y: 2.5, width: 3, height: 3)), with: ink)
            case .diagonalStripes:
                var path = Path()
                for offset in [-size.width, 0, size.width] {
                    path.move(to: CGPoint(x: offset - size.width, y: size.height * 2))
                    path.addLine(to: CGPoint(x: offset + size.width * 2, y: -size.height))
                }
                context.stroke(path, with: ink, lineWidth: 2)
            }
        }
        return AnyShapeStyle(ImagePaint(image: image))
    }
}
```

## Specialized Chart Patterns

### Dimming Elapsed Regions in Area Charts

- Use [`ChartContent.mask`](https://developer.apple.com/documentation/charts/chartcontent/mask(content:)) on a dimming [`RectangleMark(xStart:xEnd:)`](https://developer.apple.com/documentation/charts/rectanglemark/init(xstart:xend:ystart:yend:)-6jeka) instead of a SwiftUI `.mask` on `Chart` (which clips axes and labels).
- Inside `.mask`, duplicate the `AreaMark` and `LineMark` with matching interpolation/line width, an opaque `.black` fill (reusing a translucent fill weakens the dim), a distinct [`series:`](https://developer.apple.com/documentation/charts/areamark/init(x:y:series:stacking:)), and [`stacking: .unstacked`](https://developer.apple.com/documentation/charts/markstackingmethod/unstacked) on both areas so the mask does not stack as extra data.
- Apply [`alignsMarkStylesWithPlotArea()`](https://developer.apple.com/documentation/charts/chartcontent/alignsmarkstyleswithplotarea(_:)) + a fixed Y domain so area and line gradients align consistently across updates.
- Pass the actual clamped cutoff timestamp (do not silently snap to the nearest sample and claim it is "now"); hide duplicate area/mask/rule marks with [`accessibilityHidden(true)`](https://developer.apple.com/documentation/charts/chartcontent/accessibilityhidden(_:)) so VoiceOver reads only the line series.

### Multi-Ring Sunburst Charts

Prefer bar charts or hierarchical lists for many categories or precise comparisons ([`SectorMark` guidance](https://developer.apple.com/documentation/charts/sectormark)). When building a small sunburst:

- **Pre-allocate angular ranges (`0..<1`)**: Magnitude-based `SectorMark`s across rings do not align parent/child spans. Partition each parent's `Range<Double>` among its positive finite children (returning `nil` on invalid weights, overflow, or collapsed shares rather than silently dropping children) and pass `angle: .value("Share", sector.angles)`.
- **Convert radial ratios accurately**: In [`SectorMark`](https://developer.apple.com/documentation/charts/sectormark/init(angle:innerRadius:outerRadius:angularInset:)), `innerRadius` ratio is relative to that sector's **outer radius**, whereas `outerRadius` ratio is relative to the plot area. For full-chart radial bounds `0 <= inner < outer <= 1`, pass `innerRadius: .ratio(inner / outer)` and `outerRadius: .ratio(outer)`.
- Use full-path stable IDs (not repeatable display names), retain original values for `.accessibilityValue`, and provide an accessible list fallback if the hierarchy is hard to traverse.

### Calendar Heatmaps

- **Separate display X from real date identity**: A weekday `PlottableValue` unit does not strip the rest of the timestamp. Project every observation into one shared reference week for X (`unit: .day`), while keeping the real `Date` for Y (`unit: .weekOfYear`), record identity, labels, and selection.
- **Single calendar + time zone**: Read `@Environment(\.calendar)`, `@Environment(\.timeZone)`, and `@Environment(\.locale)`; copy `timeZone` into the working `Calendar`. Compute weekday projection with [`dateInterval(of:for:)`](https://developer.apple.com/documentation/foundation/calendar/dateinterval(of:for:)) and [`date(byAdding: .day, ...)`](https://developer.apple.com/documentation/foundation/calendar/date(byadding:value:to:wrappingcomponents:)) (never assume 86,400-second days across DST):

```swift
func weekdayCoordinate(for date: Date, referenceDate: Date, calendar: Calendar) -> Date? {
    guard let week = calendar.dateInterval(of: .weekOfYear, for: referenceDate) else { return nil }
    let weekday = calendar.component(.weekday, from: date)
    let offset = (weekday - calendar.firstWeekday + 7) % 7
    guard let projected = calendar.date(byAdding: .day, value: offset, to: week.start),
          projected < week.end,
          calendar.component(.weekday, from: projected) == weekday else { return nil }
    return projected
}
```

- Pin the X domain to the full reference week (preserving absent weekdays and missing-week gaps; missing data ≠ zero). Use `.inset(1)` on `RectangleMark` dimensions for screen-space gaps, and apply a `7 / rowCount` aspect ratio inside [`chartPlotStyle`](https://developer.apple.com/documentation/swiftui/view/chartplotstyle(content:)) (not the outer `Chart`).
- **VoiceOver**: Repeated weekday columns may group unexpectedly. If replacing plot children with [`accessibilityChildren`](https://developer.apple.com/documentation/swiftui/view/accessibilitychildren(children:)) inside `chartPlotStyle`, keep a slot for every absent local day (hiding empty slots) so dates after an internal gap do not shift—or pair with an accessible dated list.

## Chart Accessibility and Audio Graphs

Swift Charts provides built-in VoiceOver rotor actions (**Describe Chart**, **Audio Graph**, **Chart Detail**).

- Always pass human-readable `.value("Daily Steps", entry.count)` strings—never `"X"` or `"Y"`.
- For custom sonification/summaries, conform the view to `AXChartDescriptorRepresentable`, implement `makeChartDescriptor()` (guard empty datasets to avoid invalid ranges), and attach `.accessibilityChartDescriptor(self)`.

## SwiftUI MapKit Cameras and Geographic Overlays

`import MapKit`. These `MapContent` APIs require iOS 17+ / macOS 14+ ([`Map` initializer](https://developer.apple.com/documentation/mapkit/map/init(position:bounds:interactionmodes:scope:content:))).

### Camera Ownership and Bounds

- **Initial vs controlled framing**: Use [`Map(initialPosition:)`](https://developer.apple.com/documentation/mapkit/map/init(initialposition:bounds:interactionmodes:scope:content:)) for one-time initial framing. Use `Map(position: $position)` only when app actions need to reposition the camera (`.automatic`, `.region(...)`, `.camera(...)`). User panning updates [`MapCameraPosition`](https://developer.apple.com/documentation/mapkit/mapcameraposition) to a user-positioned value—do not overwrite it during unrelated state updates.
- **Bounds semantics**: [`MapCameraBounds(centerCoordinateBounds:minimumDistance:maximumDistance:)`](https://developer.apple.com/documentation/mapkit/mapcamerabounds/init(centercoordinatebounds:minimumdistance:maximumdistance:)-97kis) constrains the map's **center** (visible edges can still extend outside the region) and zoom distance in **meters**.

### Geographic Overlays

| Overlay | Purpose & Contract |
|---|---|
| [`MapPolygon`](https://developer.apple.com/documentation/mapkit/mappolygon) | Closed geographic area from coordinates, map points, or `MKPolygon`; style with `foregroundStyle` and optional `stroke`. |
| [`MapPolyline`](https://developer.apple.com/documentation/mapkit/mappolyline) | Connected segments styled with `stroke`. Raw coordinates draw straight segments (no road routing); use [`MapPolyline(route)`](https://developer.apple.com/documentation/mapkit/mappolyline/init(_:)-5p2kx) for an `MKRoute`. |
| [`MapCircle`](https://developer.apple.com/documentation/mapkit/mapcircle/init(center:radius:)) | Center coordinate + radius in **meters**. Visual only—does not monitor geofences. |

```swift
Map(
    position: $position,
    bounds: MapCameraBounds(centerCoordinateBounds: area, minimumDistance: 500, maximumDistance: 30_000)
) {
    MapPolygon(coordinates: boundary)
        .foregroundStyle(.blue.opacity(0.15))
        .stroke(.blue, lineWidth: 2)
    MapCircle(center: center, radius: 1_000)
        .foregroundStyle(.orange.opacity(0.15))
        .stroke(.orange, lineWidth: 2)
    MapPolyline(coordinates: path)
        .stroke(.primary, lineWidth: 4)
}
```

When overlays convey essential meaning, provide accompanying text and accessibility labels rather than relying on fill color alone.

*Verification notes*: Pattern fills, dimming masks, sunburst radial math, and calendar weekday projections (720 calendar/DST/timezone cases) were verified via Xcode 27.1–27.2 typechecking and macOS `ImageRenderer` pixel probes; MapKit declarations were typechecked for iOS 17+/macOS 14+; VoiceOver/Audio Graph traversal and live MapKit tile/gesture behavior require device verification.

## Sources

- https://nilcoalescing.com/blog/DistinctivePatternsForCategoricalDataInSwiftCharts
- https://nilcoalescing.com/blog/AreaChartWithADimmingLayer/
- https://nilcoalescing.com/blog/BuildingASunburstDiagramInSwiftCharts/
- https://nilcoalescing.com/blog/BuildingAnAccessibleCalendarInSwiftCharts/
- https://www.createwithswift.com/creating-maps-in-swiftui-apps-with-mapkit/
- https://www.createwithswift.com/creating-overlays-on-a-map-in-a-swiftui-app-in-ios-26/
