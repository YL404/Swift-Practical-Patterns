---
name: swift-engineering
description: "Primary engineering reference for writing, reviewing, debugging, and optimizing Swift, SwiftUI, Swift Concurrency (Swift 6, actors, @MainActor, Sendable, async/await), SwiftData, Apple frameworks, and Xcode/Instruments workflows across iOS 26+, iOS 27 (including iPhone Duo), and macOS 26+. Covers modern APIs, @Observable state, layout, Liquid Glass, animations, charts, accessibility, system extensions, and .trace profiling."
license: MIT
metadata:
  version: "1.0.0"
---

# Swift Engineering

Unified engineering guidance for modern Apple-platform development (primary baseline: **iOS 26+ / macOS 26+ / Swift 6+**). Apply the zero-hop guardrails below on every task, then open only the reference file(s) matching the problem.

## First Step: Inspect Project Context

Before proposing version-, concurrency-, or API-sensitive changes, inspect `Package.swift` or `.pbxproj` (never guess):

- **Deployment target & Xcode toolchain**: distinguish iOS 26 vs iOS 27 / Xcode 27 / Swift 6.4 APIs. Runtime `#available` gates newer OS APIs when targeting iOS 26, but cannot make an older SDK recognize newer declarations or macros.
- **Concurrency build settings**: Swift language mode (`swiftLanguageVersions` / `SWIFT_VERSION`), strict concurrency (`SWIFT_STRICT_CONCURRENCY`), default isolation (`SWIFT_DEFAULT_ACTOR_ISOLATION` / `.defaultIsolation(MainActor.self)`), and `SWIFT_APPROACHABLE_CONCURRENCY` / upcoming features.

## Mode Rules

- **Implementing or fixing bugs**: Follow modern APIs for all *new* code. In existing code, replace hard-deprecated APIs you touch, but **leave soft-deprecated APIs alone and do not flag untouched views** (see [modern-apis-and-deprecations.md](references/modern-apis-and-deprecations.md)). Do not impose project architecture (MVVM, one-type-per-file, folder layout).
- **Reviewing code**: Load only the relevant reference(s). Report genuine defects in correctness, data-race safety, modern API usage, performance, and accessibility with `file:line`, rule/reason, minimal before/after fix, and a prioritized summary. Skip pure style nitpicks. Keep deep structural narrowing (`performance-and-profiling.md`) out of routine reviews unless a deep performance pass is requested or a hot path is diagnosed.
- **Profiling with Instruments**: Use the bundled `scripts/record_trace.py` and `scripts/analyze_trace.py` workflow in [instruments-trace-workflow.md](references/instruments-trace-workflow.md) whenever recording or analyzing a `.trace` file.

## Always-On Guardrails

### Concurrency & State
- Never apply `@MainActor` as a blanket fix; justify UI ownership. Isolate `@Observable` UI models to `@MainActor` unless the module uses MainActor default isolation.
- Match unstructured `Task` entry isolation to its synchronous prefix (before the first `await`): if nothing in the prefix needs `@MainActor`, use `Task { @concurrent in ... }` and hop back with `MainActor.run` only for UI updates. Prefer structured concurrency (`async let`, `withTaskGroup`); use `Task.detached` only with an explicit reason.
- Match synchronization to access pattern: `actor` for async-isolated state, `Synchronization.Mutex` for short non-recursive synchronous critical sections, `Atomic` for independent counters. Never `await` or block inside a lock/semaphore.
- Require a documented safety invariant (and removal plan where applicable) for any `@preconcurrency`, `@unchecked Sendable`, or `nonisolated(unsafe)`.
- Keep `@State` `private` and initialized in one place (declaration default *or* `init`, never both). Use `@State` for view-owned `@Observable` instances, `@Bindable` for injected observables needing bindings, and `let` for read-only values. Never put `@AppStorage` inside an `@Observable` class.

### SwiftUI Correctness, Layout & APIs
- Treat each `View` struct as an invalidation boundary: pass narrow inputs, keep rapidly changing geometry/scroll values out of `@Environment`, and remove unread key-path `@Environment` / `@FocusedValue` properties.
- Never store closures in custom `@Entry` / `@Environment` / `@FocusedValue` keys; keep `@Entry` defaults stable across reads (never `Model()`, `.now`, or `UUID()`).
- Use stable element identity in `ForEach`/`List` (never `.indices` or `\.offset` on mutable data, never allocate `UUID()` in `body`) and produce a constant top-level view shape per element (wrap conditional row branches in a container such as `VStack`, not bare `if`/`switch` or `Group`).
- Never introduce `View.if()` conditional-modifier helpers (they break structural identity and reset state); put conditions inside modifiers or use `AnyShapeStyle` for mixed style ternaries.
- Prefer `containerRelativeFrame()`, `visualEffect()`, `scrollTransition()`, or `Layout` over `GeometryReader`; read `@Environment(\.displayScale)` instead of `UIScreen.main`; never double-apply `safeAreaInsets`.
- Always pass `value:` to `.animation(_:value:)`; use 0- or 2-parameter `.onChange(of:)` overloads; preserve behavioral semantics before replacing `Binding(get:set:)` with `.onChange`.
- Adopt Liquid Glass only when explicitly requested. For circular/system glass buttons use `.buttonStyle(.glass)` + `.buttonBorderShape(.circle)`, not raw `.glassEffect` on toolbar buttons.
- Never introduce `NavigationView`, `foregroundColor()`, `cornerRadius()`, `tabItem()`, `UIScreen.main`, `String(format:)` for user display, or `Text` `+` concatenation in new code. Never swallow user-action errors silently.

## Topic Router

Open the smallest matching reference(s) under `references/`:

### Swift Language & Concurrency
| Task / Problem | Reference |
| --- | --- |
| `async/await`, `Task` entry isolation (`@concurrent`), diagnostics table, cancellation, `async defer`, in-flight deduplication, Swift 6 migration, SwiftLint concurrency | [concurrency-core.md](references/concurrency-core.md) |
| `actor`, `@MainActor`, global actors, reentrancy, isolated conformances, `Sendable`, `weak let` / `~Sendable`, `Mutex` & `Atomic`, retain cycles | [actors-and-shared-state.md](references/actors-and-shared-state.md) |
| `AsyncSequence`, `AsyncStream`, `swift-async-algorithms` (debounce, throttle, merge, channels) | [async-streams.md](references/async-streams.md) |
| Modern Swift/Foundation idioms, effectful properties, protocol dispatch, optional `some`/`any`, memberwise inits, macros, non-View `ContentBuilder` DSLs, `FormatStyle` interpolation | [swift-language-patterns.md](references/swift-language-patterns.md) |
| Swift Testing async patterns, XCTest fallback, leak checks, out-of-process App Intents testing | [testing-and-concurrency.md](references/testing-and-concurrency.md) |

### SwiftUI Core, State & Interaction
| Task / Problem | Reference |
| --- | --- |
| `@State` macro (Xcode 27), `@Observable` ownership/seeds/equality, `Observations`, cross-isolation access, `onChange`, `@Bindable`, `@SceneStorage` | [state-and-observation.md](references/state-and-observation.md) |
| `@Entry` / `@Environment`, view invalidation boundaries, struct extraction, `@ContentBuilder`, custom `SubviewsCollection` / `ContainerValues` containers, modifiers | [environment-and-view-structure.md](references/environment-and-view-structure.md) |
| Modern iOS 26/27 API replacements, hard vs soft deprecations, scoping rules | [modern-apis-and-deprecations.md](references/modern-apis-and-deprecations.md) |
| `List` / `ForEach` identity & slow path, `ScrollView`, `ScrollPosition`, scroll-driven effects, iOS 27 `reorderable()` & `swipeActionsContainer()`, multi-item drag/selection | [lists-scroll-and-drag.md](references/lists-scroll-and-drag.md) |
| `NavigationStack`, `NavigationSplitView`, adaptive `Tab` sidebar, `sheet(item:)`, dismissal & unsaved edits, `AnyNavigationTransition`, `.inspector`, item-bound `alert`/`confirmationDialog`, `@FocusState` | [navigation-sheets-and-focus.md](references/navigation-sheets-and-focus.md) |

### Layout, Platform UI & Liquid Glass
| Task / Problem | Reference |
| --- | --- |
| `containerRelativeFrame`, `onGeometryChange`, `fixedSize()`, `layoutPriority`, `AlignmentID`, `contentMargins` / `ContentMarginGuide`, safe areas, `ViewThatFits` | [layout-geometry-and-margins.md](references/layout-geometry-and-margins.md) |
| iPhone Duo, foldable & large-display layouts, `ArrangementView`, `ReservedRegion`, vertical bars, multi-window resizability | [adaptive-and-foldable-ui.md](references/adaptive-and-foldable-ui.md) |
| Liquid Glass (`glassEffect`, `GlassEffectContainer`, transitions), button shapes & `ConcentricRectangle`, iOS 26/27 toolbars (`ToolbarOverflowMenu`, minimization, macOS titlebar) | [liquid-glass-and-toolbars.md](references/liquid-glass-and-toolbars.md) |
| macOS scenes, window styling, macOS views, `NSViewRepresentable` / `NSHostingView` host lifecycle & teardown | [macos-and-appkit-interop.md](references/macos-and-appkit-interop.md) |
| Document-based apps (`Document`/`DocumentReader`) and native iOS 26+ SwiftUI `WebView` | [document-and-webkit-apps.md](references/document-and-webkit-apps.md) |

### Visuals, Text, Charts, Accessibility & Localization
| Task / Problem | Reference |
| --- | --- |
| `@Animatable`, transitions, `withAnimation` completion, `CustomAnimation`, `TimelineView`, `compositingGroup` / `drawingGroup`, Metal shaders | [animations-and-rendering.md](references/animations-and-rendering.md) |
| Custom fonts, `AttributedString` / Markdown, rich text editing, inline & animated SF Symbols, PDF vector assets, image downsampling & `AsyncImage` caching | [text-symbols-and-assets.md](references/text-symbols-and-assets.md) |
| Swift Charts, chart accessibility & categorical pattern fills, dimming overlays, sunburst & calendar heatmaps, MapKit camera & overlays | [charts-and-maps.md](references/charts-and-maps.md) |
| VoiceOver, Dynamic Type, Reduce Motion, Assistive Access, 44pt targets, `ContentUnavailableView`, `LabeledContent`, HIG controls | [accessibility-and-hig.md](references/accessibility-and-hig.md) |
| String Catalogs, `String(localized:)`, grammar inflection, `FormatStyle`, `PersonNameComponents`, in-app `Translation` framework | [localization-and-translation.md](references/localization-and-translation.md) |

### Persistence, System Integrations & Tooling
| Task / Problem | Reference |
| --- | --- |
| SwiftData fetch shape & prefetching, `save()` recovery & rollback, CloudKit sync & duplicate reconciliation, Core Data concurrency (`NSManagedObjectID`) | [swiftdata-and-coredata.md](references/swiftdata-and-coredata.md) |
| Live Activities (local + push-to-start), `BGAppRefreshTaskRequest`, notification service audio vs AlarmKit, widget placement, Core Spotlight | [system-extensions-and-widgets.md](references/system-extensions-and-widgets.md) |
| App Attest, Foundation Models dynamic profiles, `OSLog` availability/runtime checks, modern `URL` & `FilePath` paths | [apple-services-and-foundation.md](references/apple-services-and-foundation.md) |
| SwiftUI invalidation & hot-path optimization, deep structural narrowing (opt-in), concurrency profiling, `-LogForEachSlowPath` | [performance-and-profiling.md](references/performance-and-profiling.md) |
| Recording and analyzing Instruments `.trace` files (`scripts/record_trace.py`, `scripts/analyze_trace.py`, `xctrace triage`) | [instruments-trace-workflow.md](references/instruments-trace-workflow.md) |
| `#Preview`, Xcode 27 preview fixtures, Xcode build caching & MCP vs `xcodebuild`, archive/dSYM retention, App Store hygiene (`UILaunchScreen`, `UIRequiresFullScreen`, Keychain) | [previews-and-xcode-workflows.md](references/previews-and-xcode-workflows.md) |
