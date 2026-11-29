# Building custom SwiftUI containers

Use this reference when building a `@ViewBuilder` container that inspects individual subviews, arranges them by count or position, preserves `Section` structure, or reads child-provided `ContainerValues`. Requires iOS 18 / iPadOS 18 / macOS 15 / tvOS 18 / watchOS 11 / visionOS 2. For child metadata passed to a custom `Layout` protocol implementation instead of a view-hierarchy container, use `LayoutValueKey` rather than `ContainerValues`.

Apple documentation and Xcode 27.2 SDK interfaces verified 2026-11-29.

## Choose subview vs. section traversal deliberately

Match the traversal API to whether your container needs sibling context or must preserve `Section` boundaries:

| API | Input exposed | Preserves `Section`? | When to choose |
|---|---|---|---|
| [`ForEach(subviews:content:)`](https://developer.apple.com/documentation/swiftui/foreach/init(subviews:content:)) | One [`Subview`](https://developer.apple.com/documentation/swiftui/subview) at a time | No (flattens) | Per-child wrapping or chrome independent of count, index, or neighbors |
| [`Group(subviews:transform:)`](https://developer.apple.com/documentation/swiftui/group/init(subviews:transform:)) | [`SubviewsCollection`](https://developer.apple.com/documentation/swiftui/subviewscollection) (`RandomAccessCollection`) | No (flattens) | Layout or styling depends on count, offsets, slicing, or first/last checks |
| [`ForEach(sections:content:)`](https://developer.apple.com/documentation/swiftui/foreach/init(sections:content:)) / [`Group(sections:transform:)`](https://developer.apple.com/documentation/swiftui/group/init(sections:transform:)) | [`SectionConfiguration`](https://developer.apple.com/documentation/swiftui/sectionconfiguration) / [`SectionCollection`](https://developer.apple.com/documentation/swiftui/sectioncollection) | Yes (`header`, `content`, `footer`) | Callers may group content in `Section` views with headers, footers, or section-level container values |

Key structural boundaries:

- **Subview APIs flatten `Section`:** Passing a `Section` into `ForEach(subviews:)` or `Group(subviews:)` drops section structure and delivers the section's header and footer as ordinary sibling subviews alongside its body (observed in header, body, footer order on macOS 27.2). Use `ForEach(sections:)` or `Group(sections:)` whenever callers may supply `Section`.
- **Implicit sections and empty input:** Sibling views outside an explicit `Section` are grouped into implicit `SectionConfiguration`s with empty `header` and `footer`. Although Apple's [`SectionCollection`](https://developer.apple.com/documentation/swiftui/sectioncollection) documentation states the minimum number of sections is one, `EmptyView()` yielded `0` sections on macOS 27.2; handle empty `sections` and `subviews` safely instead of assuming a first element exists.
- **Section `header`, `content`, and `footer` are collections, not single views:** Placing `section.header` directly inside a `VStack` stacks multi-view headers vertically; wrap `section.header` in an `HStack` (or a dedicated header layout) when multiple header subviews should group horizontally. Guard with `if !section.header.isEmpty` (and similarly for `footer`) whenever that wrapper adds padding, background chrome, or stack spacing—bare `section.header` emits zero views when empty, whereas an unguarded `HStack { section.header }.padding(...)` inserts phantom spacing. [SectionConfiguration](https://developer.apple.com/documentation/swiftui/sectionconfiguration)

## Avoid the OS 26 trap when indexing `SubviewsCollection`

Both `SubviewsCollection` and `SectionCollection` construct elements lazily on demand; read only the slice you need and avoid quadratic per-row scans (such as calling `subviews.prefix(offset).count(...)` inside every row's `ForEach` body).

- **`ForEach(subviews.enumerated(), id: \.element.id)` requires iOS 26 / macOS 26+:** Although custom container APIs ship in iOS 18 / macOS 15, `EnumeratedSequence` gained its `RandomAccessCollection` conformance in OS 26 (`anyAppleOS 26.0`). Passing `subviews.enumerated()` directly to `ForEach` fails to compile for deployment targets below iOS 26 / macOS 26.
- **On iOS 18–25 / macOS 15 targets:** Use `ForEach(subviews)` directly when offsets are not needed. When a small container (such as steps, cards, or toolbars) needs both offsets/numbering and stable `Subview.ID`, realize the subviews in one linear pass (for example, `Array(subviews.enumerated())` with `id: \.element.id`, or mapping into `(subview, metadata)` pairs keyed by `\.subview.id`)—understanding that doing so realizes that collection eagerly. Avoid `ForEach(subviews.indices, id: \.self)` when children can be inserted, removed, or reordered, because it binds SwiftUI identity to positional index rather than `Subview.ID`.

## Respect `ContainerValues` boundaries and `Subview` proxy limits

Declare custom container values with [`@Entry`](https://developer.apple.com/documentation/swiftui/entry()) in an extension on [`ContainerValues`](https://developer.apple.com/documentation/swiftui/containervalues) (related fields can be grouped into a struct and written through nested writable key paths), set them with [`containerValue(_:_:)`](https://developer.apple.com/documentation/swiftui/view/containervalue(_:_:)), and read them from `subview.containerValues` or `section.containerValues`. Views tagged with `.tag(_:)` are also inspectable via `containerValues.tag(for:)` and `containerValues.hasTag(_:)`.

- **Nearest-container boundary (unlike `PreferenceKey`):** Container values propagate upward only to the closest container and do not merge across container boundaries.
  - **Pass through:** `Group`, `ForEach`, `Section`, and custom `View` structs whose `body` emits views directly without an enclosing layout container. Setting `.containerValue` on `Group`, `ForEach`, or `Section` applies to every subview it produces (and on `Section`, also populates `section.containerValues`; an inner child's `.containerValue` overrides the enclosing section's value).
  - **Stop propagation:** Concrete layout containers such as `VStack`, `HStack`, and `ZStack`—even with a single child. If a helper `View` struct wraps its content in an `HStack` or `VStack`, attach `.containerValue` to that outer stack or to the helper view itself, not to a view inside the stack. [ContainerValues](https://developer.apple.com/documentation/swiftui/containervalues)
- **`Subview` is a resolved proxy, not an unstyled child:** Apple documents that modifiers applied by the caller take effect before modifiers attached to `subview`, that each view resolves in the **container's environment** rather than the subview proxy's environment, and that applying styles to a `Subview` proxy may have no effect. [Subview](https://developer.apple.com/documentation/swiftui/subview)
  - Layout modifiers (such as `.padding`) and leaf fallback traits (such as `.font` or `.foregroundStyle` on an unstyled `Text`) can still apply on `subview`, with caller modifiers taking precedence.
  - `.environment(...)` attached to a `Subview` proxy did **not** reach a direct custom `View` child's `@Environment` properties in macOS 27.2 checks (it only reached a descendant nested inside a `VStack`). Set container-wide environment values and control styles outside `Group(subviews:)` / `ForEach(subviews:)` / `ForEach(sections:)`, or pass configuration explicitly at the call site.

Complete container and container-value definitions for iOS 18+ / macOS 15+. This example preserves `Section` headers, avoids phantom empty-header spacing, computes non-note step numbers in a single linear pass, and avoids `ForEach(subviews.enumerated(), ...)` so it compiles on iOS 18 / macOS 15 deployment targets while preserving `Subview.ID` (for large lazy collections on iOS 26+ / macOS 26+, prefer `ForEach(subviews)` or `subviews.enumerated()` directly).

```swift
import SwiftUI

@available(iOS 18.0, macOS 15.0, tvOS 18.0, watchOS 11.0, visionOS 2.0, *)
extension ContainerValues {
    @Entry var isStepNote = false
}

@available(iOS 18.0, macOS 15.0, tvOS 18.0, watchOS 11.0, visionOS 2.0, *)
struct SectionedStepList<Content: View>: View {
    @ViewBuilder var content: Content

    var body: some View {
        VStack(alignment: .leading, spacing: 24) {
            ForEach(sections: content) { section in
                let rows = Self.numberedRows(for: section.content)

                VStack(alignment: .leading, spacing: 12) {
                    if !section.header.isEmpty {
                        HStack {
                            section.header
                        }
                        .font(.headline)
                    }

                    VStack(alignment: .leading, spacing: 8) {
                        ForEach(rows, id: \.subview.id) { row in
                            HStack(alignment: .firstTextBaseline, spacing: 8) {
                                if let number = row.stepNumber {
                                    Text("\(number).")
                                        .monospacedDigit()
                                        .foregroundStyle(.secondary)
                                } else {
                                    Image(systemName: "info.circle")
                                        .foregroundStyle(.secondary)
                                        .accessibilityHidden(true)
                                }

                                row.subview
                                    .font(row.stepNumber == nil ? .callout : nil)
                                    .foregroundStyle(row.stepNumber == nil ? .secondary : .primary)
                            }
                        }
                    }
                }
            }
        }
    }

    private static func numberedRows(
        for subviews: SubviewsCollection
    ) -> [(subview: Subview, stepNumber: Int?)] {
        var next = 0
        return subviews.map { subview in
            if subview.containerValues.isStepNote {
                return (subview, nil)
            }
            next += 1
            return (subview, next)
        }
    }
}
```

## Verification and remaining boundaries

Official documentation and SDK interfaces verified 2026-11-29 using Xcode 27.2 (27B52), Apple Swift 6.4.2 (swiftlang-6.4.2.1.9). The exact Swift block above passed `swiftc -typecheck` with `-warnings-as-errors` and `-strict-concurrency=complete` across Swift 6 (`nonisolated` and `MainActor` default isolation) and Swift 5 (`nonisolated` default isolation) targeting arm64 iOS 18.0 (`iPhoneOS27.2.sdk`) and arm64 macOS 15.0 (`MacOSX27.2.sdk`), plus Swift 6 `MainActor` default isolation targeting arm64 iOS 17.0 with its `@available` gates intact. A negative check confirmed `ForEach(subviews.enumerated(), id: \.element.id)` fails on arm64 iOS 18.0 (`EnumeratedSequence` `RandomAccessCollection` conformance requires iOS 26.0+) and succeeds on arm64 iOS 26.0.

Local macOS 27.2 arm64 `NSHostingView` and `ImageRenderer` probes verified:

- `Group(subviews:)` flattened a `Section` with header, two body views, and footer into `4` sibling subviews in header/body/footer order and propagated a section-level `.containerValue` onto all `4`.
- `Group(sections:)` yielded `0` sections for `EmptyView()`, and `3` sections for `Text` + explicit `Section` + `Text`, with a section-level `.containerValue` populating `section.containerValues` and all section subviews while an inner child `.containerValue` overrode it.
- `.containerValue` passed through direct children, `Group`, `ForEach`, and layout-free custom `View` wrappers (single- and multi-child), while a single-child `VStack` blocked propagation to the outer container; `.tag(42)` was readable via `subview.containerValues.tag(for: Int.self)`.
- An `.environment(...)` modifier attached to a `Subview` proxy did not reach a direct custom `View` child (which read the outer container's environment), while reaching a child nested inside a `VStack`; `.foregroundStyle`/`.font` on `Subview` styled bare `Text` but did not override caller-applied `.foregroundStyle`/`.font`.
- A multi-subview `section.header` measured `40.0` pt stacked in `VStack` vs `20.0` pt in `HStack`; an empty `section.header` added `0` height bare in `VStack` (`20.0` pt) but added `20.0` pt of phantom height when wrapped unguarded in `HStack { section.header }.padding(.bottom, 8)` (`40.0` pt vs `20.0` pt guarded).
- `SectionedStepList` rendered directly via `NSHostingView` and `ImageRenderer`, and a companion `Group(sections:)` probe over the same `Section` input verified `header.count == 1`, `content.count == 3`, `isStepNote == [false, true, false]`, and assigned step numbers `[1, nil, 2]`.

iOS runtime execution, live dynamic insertion/reordering animations, `LazyVStack` virtualization behavior with `SubviewsCollection`, VoiceOver traversal, and performance on large collections were not tested locally.

## Sources

- [Custom container views in SwiftUI](https://nilcoalescing.com/blog/CustomContainerViewsInSwiftUI) (2026-11-24)
