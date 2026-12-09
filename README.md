# Swift Engineering

Unified Swift, SwiftUI, Swift Concurrency, Apple frameworks, and Xcode/Instruments guidance for AI coding agents.

Starting with **v1.0.0**, this repository distributes `swift-engineering`—a consolidated, deduplicated skill synthesized from `Swift Practical Patterns` (v0.5.0) and three MIT-licensed community skills. Its primary target baseline is **iOS 26+ / macOS 26+ / Swift 6+** (including iOS 27 / Xcode 27 / Swift 6.4 deltas).

## What's included

- **Swift language & concurrency**: `async/await`, `@concurrent` entry isolation, `actor`, `@MainActor`, `Sendable`, `Mutex` & `Atomic`, `AsyncSequence` / `AsyncStream`, modern Swift & Foundation idioms, and Swift Testing.
- **SwiftUI core, state & interaction**: `@State` & `@Observable`, `@Entry` / `@Environment`, modern iOS 26/27 API replacements, `List` / `ForEach` / `ScrollView` / drag & reorder, navigation, sheets, and `@FocusState`.
- **Layout, platform UI & Liquid Glass**: `containerRelativeFrame`, `onGeometryChange`, safe areas, iPhone Duo / foldable & large-display layouts, Liquid Glass & toolbars, macOS / AppKit interop, and document / native `WebView` apps.
- **Visuals, text, charts, accessibility & localization**: `@Animatable`, Metal shaders, `AttributedString`, SF Symbols, Swift Charts & MapKit, VoiceOver / Dynamic Type / Assistive Access, String Catalogs, and in-app `Translation`.
- **Persistence, system integrations & tooling**: SwiftData & CloudKit, Core Data concurrency, Live Activities, `BGAppRefreshTaskRequest`, widgets, Core Spotlight, App Attest, Foundation Models, `OSLog`, previews & Xcode workflows, plus bundled Python scripts (`scripts/record_trace.py` and `scripts/analyze_trace.py`) for recording and analyzing Instruments `.trace` files.

See the [skill's topic router](skills/swift-engineering/SKILL.md#topic-router) for individual references, and [releases](https://github.com/YL404/Swift-Practical-Patterns/releases) for version history.

## Installation

With Node.js 22.20 or later, run this from your app project:

```sh
npx skills add https://github.com/YL404/Swift-Practical-Patterns --skill swift-engineering
```

Choose your coding agent when prompted. Add `--global` to install across projects.

You can also install the `skills/swift-engineering/` folder manually, following your agent's installation instructions. The folder is self-contained and uses the [Agent Skills format](https://agentskills.io/specification).

### Upgrading from v0.5.0 (`swift-practical-patterns`)

`swift-practical-patterns` has been merged into `swift-engineering` at `v1.0.0`. If you previously installed `swift-practical-patterns` alongside the standalone community skills listed below, remove those older copies after installing `swift-engineering` to avoid duplicate or conflicting rules in your agent context. Legacy pre-iOS 17 workarounds are no longer maintained unless they prevent a real issue on modern targets.

## Usage

Ask your agent to use `swift-engineering` for a matching task. For example:

> Use swift-engineering to review this view's `@Observable` ownership, `@MainActor` isolation, and `ForEach` identity.

> Use swift-engineering to investigate duplicate seeded records in this SwiftData and CloudKit app.

> Use swift-engineering to record and analyze a SwiftUI Instruments `.trace` file for scroll hitches.

The skill applies concise always-on guardrails and routes the agent to only the matching reference(s) under `references/`.

## Credits and incorporated projects

`swift-engineering` incorporates and synthesizes guidance and tooling derived from the following MIT-licensed projects:

- [Swift Practical Patterns](https://github.com/YL404/Swift-Practical-Patterns) (v0.5.0 and earlier)
- [SwiftUI Agent Skill](https://github.com/AvdLee/SwiftUI-Agent-Skill) by Antoine van der Lee
- [Swift Concurrency Agent Skill](https://github.com/AvdLee/Swift-Concurrency-Agent-Skill) by Antoine van der Lee
- [SwiftUI Pro](https://github.com/twostraws/SwiftUI-Agent-Skill) by Paul Hudson

## License

[MIT](LICENSE)
