# Previews, Build Performance, Artifacts & Project Hygiene

**Use when**: Writing SwiftUI `#Preview` / `@Previewable` / `#Preview(arguments:)` / offline `@Generable` fixtures, diagnosing slow Xcode builds or grey LLDB breakpoints under compilation caching, choosing Xcode MCP vs `xcodebuild`, auditing Derived Data vs release `.xcarchive` retention, or checking iOS 27 SDK Info.plist and project hygiene rules.
**Skip if**: You are profiling app runtime hangs/hitches ([instruments-trace-workflow.md](instruments-trace-workflow.md), [performance-and-profiling.md](performance-and-profiling.md)), configuring Foundation Models dynamic profiles ([apple-services-and-foundation.md](apple-services-and-foundation.md)), or designing foldable/iPhone Duo layouts ([adaptive-and-foldable-ui.md](adaptive-and-foldable-ui.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## SwiftUI Previews & Offline Fixtures

### Core Preview Patterns

- Prefer `#Preview("Name", traits: ...)` over legacy `PreviewProvider`. Wrap navigation destinations in `NavigationStack` so titles and toolbars render accurately.
- **Self-contained mocks only**: Never hit live network, disk I/O, or external services. Expose static `.sample`/`.samples` on value models, pre-configured `.preview`/`.emptyPreview`/`.loadingPreview` on `@Observable` `@MainActor` models, and protocol-backed synchronous mocks for async fetchers. Inject all required `@Environment` values (and locale / Dynamic Type variants when relevant).
- **Interactive state with `@Previewable`** (iOS 18+ / Xcode 16+; use a private wrapper `View` below iOS 18):
  - Declare `@Previewable @State` or `@Previewable @FocusState` directly in `#Preview`.
  - Seed initial focus with `.defaultFocus($isFocused, true)` rather than writing `@FocusState` in `.onAppear` (which races initial render—see [navigation-sheets-and-focus.md](navigation-sheets-and-focus.md)).

```swift
#Preview("Interactive Search") {
    @Previewable @State var query = ""
    @Previewable @FocusState var isFocused: Bool

    NavigationStack {
        TextField("Search", text: $query)
            .focused($isFocused)
            .defaultFocus($isFocused, true)
            .padding()
    }
}
```

- **Common fixes**: Missing `@Environment(SomeType.self)` crashes → inject `.environment(SomeType.preview)`; main-actor isolation error in preview helper → mark helper/preview `@MainActor`; preview hangs/blank → replace async service with a synchronous protocol mock returning `Result<[Item], Error>`.

### Parameterized State Catalogs (`#Preview(arguments:)`)

With the **Xcode 27 SDK**, [`#Preview(arguments:)`](https://developer.apple.com/documentation/swiftui/preview(_:traits:arguments:body:)) maps an array of inputs to individual Canvas variants (grid + Interactive mode per [Xcode 27 release notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)). Availability: **iOS/iPadOS/Mac Catalyst/tvOS/watchOS/visionOS 26+, macOS 27+**.

- Input types need **no** `Identifiable`, `Hashable`, `Equatable`, or `CaseIterable` conformance.
- Use when multiple inputs share one setup; keep inputs small and high-contrast. If variants need mutable bindings, give each variant its own state via a wrapper or `@Previewable`.
- Annotate with `@available(iOS 26.0, macOS 27.0, *)` to preserve older deployment targets (older SDKs still require separate `#Preview` blocks because runtime guards cannot add unknown macro overloads).

### Offline Foundation Models Partial Fixtures (iOS/macOS 26+)

Preview streaming `@Generable` UI without creating a model session or network request: use [`asPartiallyGenerated()`](https://developer.apple.com/documentation/foundationmodels/generable/aspartiallygenerated()) for completed values, and [`GeneratedContent(json:)`](https://developer.apple.com/documentation/foundationmodels/generatedcontent/init(json:)) with `Draft.PartiallyGenerated(_:)` for incomplete JSON snapshots in property declaration order ([Apple: Guided generation](https://developer.apple.com/documentation/foundationmodels/generating-swift-data-structures-with-guided-generation)). Render an explicit error branch so broken fixtures are distinguishable from legitimate missing fields.

```swift
import FoundationModels
import SwiftUI

@Generable
struct Draft {
    let title: String
    let summary: String
}

struct DraftFixtureView: View {
    let json: String
    var body: some View {
        if let draft = try? Draft.PartiallyGenerated(GeneratedContent(json: json)) {
            VStack(alignment: .leading) {
                Text(draft.title ?? "Generating title…").font(.headline)
                if let summary = draft.summary { Text(summary) }
            }
            .padding()
        } else {
            Text("Invalid preview fixture").foregroundStyle(.red)
        }
    }
}

@available(iOS 26.0, macOS 27.0, *)
#Preview("Partial drafts", traits: .sizeThatFitsLayout, arguments: [
    #"{}"#,
    #"{"title":"Trip"#,
    #"{"title":"Trip","summary":"A short"#,
    #"{"title":"Trip","summary":"A short itinerary."}"#
]) { json in
    DraftFixtureView(json: json)
}
```

*Caveat*: Decoded locally on macOS 27.0.1 (confirmed rejection of wrong field types and invalid tokens); Canvas rendering and live stream chunk boundaries were not runtime-tested.

## Xcode Build Timing, Caching & LLDB Breakpoints

### Measuring & Diagnosing Slow Builds

- Keep Xcode version, SDK, scheme, configuration, destination, architecture, package resolution, and DerivedData path constant. Measure **three workloads separately** (recommended: 3 runs each, reporting individual times + median/range): clean build (recording cache state), no-change rebuild, and representative single-file edit rebuild.
- Inspect task durations with **Build With Timing Summary** (`-showBuildTimingSummary` in `xcodebuild`), tracking total wall-clock elapsed time separately from summed parallel task time ([Apple: Incremental builds](https://developer.apple.com/documentation/xcode/improving-the-speed-of-incremental-builds)).
- On slow no-change rebuilds, audit Run Script phases: declare accurate input/output lists (use `.xcfilelist` for long lists), keep dependency analysis enabled, and never add dummy outputs that mask real dependencies. Prune only proven unnecessary target dependencies and re-run affected tests.

### Compilation Caching & Grey/Unresolved LLDB Breakpoints

- Check effective settings with `xcodebuild -showBuildSettings` for [`COMPILATION_CACHE_ENABLE_CACHING`](https://developer.apple.com/documentation/xcode/build-settings-reference#Enable-Compilation-Caching) and `COMPILATION_CACHE_ENABLE_DIAGNOSTIC_REMARKS` (introduced opt-in in [Xcode 26 release notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-26-release-notes)). Compare equivalent warm/cold cache states across all three workloads.
- **Prefix-mapping breakpoint trap**: `COMPILATION_CACHE_ENABLE_CACHING=YES` alone preserves absolute DWARF source paths. However, enabling Swift Build's portable prefix mapping (`SWIFT_ENABLE_PREFIX_MAPPING` + `SWIFT_ENABLE_PROJECT_PREFIX_MAPPING`, or `CLANG_*` equivalents) rewrites `$(PROJECT_DIR)` to `/^src` in DWARF `DW_AT_name` / `DW_AT_comp_dir` ([Swift.xcspec](https://github.com/swiftlang/swift-build/blob/main/Sources/SWBUniversalPlatform/Specs/Swift.xcspec), [Clang.xcspec](https://github.com/swiftlang/swift-build/blob/main/Sources/SWBUniversalPlatform/Specs/Clang.xcspec)), leaving local LLDB breakpoints grey/pending (`locations = 0`).
- **Fix & critical scoping rule**:
  1. Confirm `/^src` (or custom `*_OTHER_PREFIX_MAPPINGS`) via `xcrun dwarfdump --debug-info <binary-or-dSYM>` and check `settings show target.source-map`.
  2. Map `/^src` back to the **resolved** absolute checkout root (avoid symlink mismatches like `/tmp` vs `/private/tmp`; use `settings append` if other rules exist) ([LLDB target.source-map](https://lldb.llvm.org/use/map.html)):
     ```lldb
     settings set target.source-map /^src "/absolute/path/to/project-root"
     ```
  3. **Do NOT put this in global `~/.lldbinit`**: Verified on Xcode 27.2 LLDB—mapping `/^src <dir>` fixes breakpoints on prefix-mapped binaries (`locations = 1`) **but breaks breakpoints (`locations = 0 (pending)`) on non-prefix-mapped binaries built from the same directory** due to reverse-mapping. Scope it to the cached scheme's LLDB init file or a prefix-mapped workspace `.lldbinit`.

### Xcode MCP vs `xcodebuild` in Local Loops

Xcode's MCP bridge (`xcrun mcpbridge`) and Xcode 27 Beta 5+ headless preview server (`xcrun mcp-server`) keep a long-running `SWBBuildService` / `BuildDescriptionManager` warm between builds, avoiding one-shot `xcodebuild` startup/planning overhead while running the same compiler work ([External agent setup](https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode), [Swift Build architecture](https://github.com/swiftlang/swift-build/blob/main/SwiftBuild.docc/Architecture/build-system-architecture.md)).

- **Stick to one tool per worktree**: Alternating Xcode MCP and `xcodebuild` against the same workspace/DerivedData can trigger costly rebuild churn on first switch.
- **Keep `xcodebuild` for CI and raw result bundles**: When agents call `xcodebuild`, filter logs to avoid flooding context; when Xcode MCP is configured, prefer its structured tools (e.g., `RenderPreview` to inspect rendered SwiftUI previews, `DocumentationSearch` for current Apple docs).
- **Align toolchains**: Ensure `MCP_XCODE_PID` / `xcode-select` matches `DEVELOPER_DIR`. Remember active scheme/test plan state is shared on one MCP server (don't have concurrent agents switch schemes mid-session). For headless `xcrun mcp-server`, configure folder grants explicitly (`sudo xcrun mcp-server enable`, `sudo xcrun mcp-server allow-folder <path> --always`, inspect with `xcrun mcp-server status`); note Xcode 27 marks it preview (permission updates may require relaunching Xcode or rebooting).

*Caveat*: CLI flags, `.xcspec` prefix mapping, and LLDB reverse-mapping breakpoint regression were verified locally on Xcode 27.2 / macOS 27.2; single-project MCP speedups remain anecdotal.

## Build Artifact Retention & Symbol UUID Verification

- **Derived Data is regenerable—release archives are not**: Before deleting a Derived Data folder, verify which worktree/branch owns it (multiple checkouts use distinct folders). **Never** delete `.xcarchive` bundles for distributed builds (including TestFlight/betas)—Apple requires retaining each distributed build's archive and dSYMs ([Apple: Debugging information](https://developer.apple.com/documentation/xcode/building-your-app-to-include-debugging-information)). Rebuilding identical source produces different build UUIDs and cannot substitute for lost symbols.
- **Match symbols strictly by UUID and architecture** (app binary, embedded frameworks, and extensions separately) ([Apple: Locating missing dSYM](https://developer.apple.com/documentation/xcode/locating-a-missing-debug-symbol-file)):

```bash
xcrun dwarfdump --uuid "/path/to/App.xcarchive/Products/Applications/App.app/App"
xcrun dwarfdump --uuid "/path/to/App.xcarchive/dSYMs/App.app.dSYM"
```

- When searching by crash UUID with `mdfind "com_apple_xcode_dsym_uuids == <UUID>"`, an empty result does not prove absence—Spotlight indexing may be disabled or directories may carry `.noindex`.

## Project Hygiene & iOS 27 SDK Info.plist Checks

- **Secrets & storage**: Never commit API keys or secrets; never store credentials or sensitive tokens in `@AppStorage` (use Keychain).
- **Testing & lint**: Cover core logic with unit tests (use UI tests only where unit tests cannot cover behavior); keep configured SwiftLint clean; reserve comments for non-obvious "why".
- **Missing launch screen (iOS 27 SDK)**: Check for `UILaunchScreen` in `Info.plist`, `INFOPLIST_KEY_UILaunchScreen_Generation`, or a launch-screen storyboard. App Store Connect rejects iOS 27 SDK builds lacking a launch screen—report it and let the developer adjust project settings.
- **`UIRequiresFullScreen` (iOS 27 SDK)**: Flag `UIRequiresFullScreen` in `Info.plist`. Under the iOS 27 SDK it no longer prevents window resizing (including iPhone Duo folds—see [adaptive-and-foldable-ui.md](adaptive-and-foldable-ui.md)). Do not delete it or add `UIRequiresFullScreenIgnoredStartingWithVersion` without explicit approval, as either changes app behavior.

## Sources

- [Previewing SwiftUI States with Preview Arguments](https://artemnovichkov.com/blog/previewing-swiftui-states-with-preview-arguments)
- [Working with Partially Generated Content in Xcode Previews](https://artemnovichkov.com/blog/working-with-partially-generated-content-in-xcode-previews)
- [Xcode Build Optimization using 6 Agent Skills](https://www.avanderlee.com/xcode/xcode-build-optimization-using-6-agent-skills/)
- [Xcode MCP vs xcodebuild: build and test speed compared](https://www.avanderlee.com/ai-development/xcode-mcp-vs-xcodebuild/)
- [Fatbobman's Swift Weekly #162](https://fatbobman.com/en/weekly/issue-162/)
- [How to free up Xcode disk space safely with an AI Agent](https://www.avanderlee.com/ai-development/how-to-free-up-xcode-disk-space-safely-with-an-ai-agent/)
