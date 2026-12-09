# Swift Language & API Patterns

**Use when**: Writing idiomatic modern Swift/Foundation code, designing async/throwing computed properties, resolving protocol vs. extension dispatch bugs, adopting Swift 6.4 optional opaque/existential syntax or memberwise-initializer rules, building type-directed Swift macros, extending `String.StringInterpolation`, or reusing `ContentBuilder` for non-View DSLs.
**Skip if**: You need concurrency primitives, isolation rules, or Swift 6 migration — use [concurrency-core.md](concurrency-core.md) and [actors-and-shared-state.md](actors-and-shared-state.md). For SwiftUI localization workflows beyond Foundation APIs, use [localization-and-translation.md](localization-and-translation.md).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect `Package.swift` / `.pbxproj` before version- or isolation-sensitive changes.

## Modern Foundation, Formatting & Correctness Defaults

- **Swift-native collection & string APIs**: Use `replacing("a", with: "b")` over `replacingOccurrences(of:with:)`, and `count(where:)` over `filter(_:).count`.
- **Modern `URL` & `Date`**: Use `URL.documentsDirectory` and `appending(path:)` instead of `FileManager` directory lookups; parse dates with `try Date(string, strategy: .iso8601)`.
- **User-facing search & sorting**: Filter user-typed text with `localizedStandardContains(_:)` (never `contains(_:)` or `localizedCaseInsensitiveContains(_:)`). Conform types to `Comparable` when repeatedly sorted by the same predicate.
- **Locale-aware formatting**:
  - Replace C-style `String(format: "%.2f", value)` with `FormatStyle` (e.g., `value.formatted(.number.precision(.fractionLength(2)))` or `Text(value, format: ...)`).
  - Format human names with `PersonNameComponents` and `.formatted()` instead of `"\(first) \(last)"`.
  - Format user-visible lists with `.formatted()` / `.formatted(.list(type: .or))` / `.list(memberStyle:type:)`; keep `joined(separator:)` only for fixed wire/storage delimiters.
  - When UI dates require `DateFormatter`, call `setLocalizedDateFormatFromTemplate(_:)` (using `y`, never `yyyy`) instead of hard-coding `dateFormat`. Fixed API formats are exempt.
  - Outside SwiftUI, localize with `String(localized:)` instead of `NSLocalizedString()` so Xcode extracts interpolated keys (see [localization-and-translation.md](localization-and-translation.md)).
- **Error & force-unwrap discipline**: Avoid `!` and `try!` except for truly unrecoverable invariants (where `fatalError(_:)` with context is clearer). Never silently swallow user-action errors with `print(error.localizedDescription)` instead of presenting error feedback.
- **Concurrency APIs**: Prefer `async/await`, `Task.sleep(for:)`, actors, and `Synchronization.Mutex`/`Atomic` as appropriate — see [concurrency-core.md](concurrency-core.md) and [actors-and-shared-state.md](actors-and-shared-state.md).

## Async & Throwing Computed Properties ([SE-0310](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0310-effectful-readonly-properties.md), [SE-0413](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0413-typed-throws.md))

Use `get async`, `get throws`, or `get async throws` (Swift 5.5+; typed `get async throws(MyError)` in Swift 6.0+) for read-only, value-like queries. Prefer a method when taking arguments or performing an action, and document non-O(1) complexity ([Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/#general-conventions)).

```swift
struct Filename {
    let stem: String
    let pathExtension: String
    let validate: @Sendable (String) async -> Bool

    var checked: String {
        get async throws(FilenameError) {
            guard !pathExtension.isEmpty else { throw .missingExtension }
            let candidate = "\(stem).\(pathExtension)"
            guard await validate(candidate) else { throw .rejected }
            return candidate
        }
    }
}
```

- **No implicit caching or offloading**: Every read re-executes the getter (for shared in-flight deduplication, see [concurrency-core.md](concurrency-core.md)); `async` permits suspension, not guaranteed background execution ([SE-0296](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0296-async-await.md), [SE-0461](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0461-async-function-isolation.md)).
- **Language boundaries (SE-0310)**:
  - Read-only only — cannot declare `set` (model async/throwing writes as methods).
  - Key paths cannot reference effectful properties.
  - Synchronous UI getters and `Binding` closures cannot await them; load in an async handler/lifecycle and store state explicitly rather than spawning fire-and-forget work inside a getter.
- **Protocol conformance subtyping**: A protocol requirement `var name: String { get async throws }` may be satisfied by a concrete witness with *fewer* effects (including a stored `let name: String`), but an `async` getter can never satisfy a synchronous requirement.

*Verification*: Checked on Xcode 27.1 / Swift 6.4 (macOS 27 & iOS 27, Swift 5 & 6 modes); negative checks confirmed setter, key-path, synchronous-requirement, and mismatched-typed-error diagnostics.

## Protocol Requirements vs. Extension Method Selection

Declare a method inside the **protocol body** whenever callers using `any P` ([SE-0335](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0335-existential-any.md)) or a generic constraint `T: P` must dispatch to each conforming type's implementation; an extension can still provide the default body. An **extension-only** method is statically selected from the declarations visible to the caller's static type ([TSPL Protocols](https://github.com/swiftlang/swift-book/blob/main/TSPL.docc/LanguageGuide/Protocols.md#protocol-extensions)).

```swift
protocol MessageSource {} // Without `func message() -> String` here, it is NOT a customization point
extension MessageSource { func message() -> String { "default" } }
struct LocalMessage: MessageSource { func message() -> String { "local" } }
func read<T: MessageSource>(_ source: T) -> String { source.message() }

// LocalMessage().message()         -> "local"
// (LocalMessage() as any MessageSource).message() -> "default"
// read(LocalMessage())             -> "default"  (even under -O -whole-module-optimization)
```

- **Separate semantics from optimization**: Value types (`struct`) still use witness tables for protocol requirements ([WWDC16-416](https://developer.apple.com/videos/play/wwdc2016/416/)), while compiler specialization, devirtualization, and `final` remove indirect calls without changing *which* method is selected ([Swift Optimization Tips](https://github.com/swiftlang/swift/blob/main/docs/OptimizationTips.rst#reducing-dynamic-dispatch)).
- Promoting an extension helper into a protocol requirement changes the protocol contract for existing clients; recheck inherited class conformances, constrained extensions, and overloads separately.

*Verification*: Verified on Xcode 27.1 / Swift 6.4 (`-Onone` and `-O -whole-module-optimization`, Swift 5 & 6 modes) plus SIL inspection confirming direct vs. witness-method calls.

## Optional Opaque & Existential Types (Swift 6.4 / [SE-0521](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0521-improved-optional-opaque-and-any.md))

Requires a **Swift 6.4 compiler** (no new OS deployment requirement; `#available` cannot enable it on older compilers). Supersedes the mandatory outer parentheses from [SE-0328](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0328-structural-opaque-result-types.md) with identical types and manglings:

- `some P?` ≡ `(some P)?`, `any P?` ≡ `(any P)?` (including `any P??` and `!` where IUOs are permitted).
- **Compositions still require grouping**: Write `any (P & Q)?` or `(any P & Q)?` (same for `some`). Bare `any P & Q?` and `some P & Q?` remain errors. Keep outer parentheses if compiling with pre-6.4 toolchains.
- **Opaque `nil` inference gotcha**: Returning a bare `nil` in `guard visible else { return nil }` before `return Badge(...)` fails to infer the opaque underlying type *with either spelling*. Use a single conditional expression (`visible ? Badge(...) : nil`) or an explicit `return nil as Badge?`. All return branches must still share one concrete type ([TSPL Opaque Types](https://github.com/swiftlang/swift-book/blob/main/TSPL.docc/LanguageGuide/OpaqueTypes.md#returning-an-opaque-type)).

*Verification*: Checked on Xcode 27.1 / Swift 6.4 (macOS 27.0.1, Swift 5 & 6 modes), including `any ~Copyable?`, weak existential delegates, and rejection of bare compositions and untyped `guard ... return nil`.

## Struct Memberwise Initializers & Private Storage (Swift 6.4 / [SE-0502](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0502-exclude-private-from-memberwise-init.md))

- **Baseline rules**: Initialized `var` gets a default parameter; initialized `let` is omitted ([SE-0242](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0242-default-values-memberwise.md)). `public` structs still need an explicit `public init` ([TSPL Access Control](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/accesscontrol/#Default-Memberwise-Initializers-for-Structure-Types)). Writing any `init` inside the struct body suppresses synthesis; placing a distinct `init` in an extension preserves it ([TSPL Initialization](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/initialization/#Initializer-Delegation-for-Value-Types)).
- **Swift 6.4 exclusion rule** (compiler feature, no OS requirement; supersedes older Swift Book guidance): Computes the highest access level among eligible stored properties (capped at `internal`) and excludes a property only if it is **both** less accessible than that maximum **and** has an initial value (including implicitly `nil`-initialized optional `var`).
  - An uninitialized `private` property still becomes a parameter and restricts the initializer to `private`.
  - An all-`private` struct is not blanket-excluded.
  - `private(set)` restricts only the setter; it does not count as `private` for this rule.
- **Migration traps ([SE-0502 compatibility](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0502-exclude-private-from-memberwise-init.md#source-compatibility))**:
  - Do not rely indefinitely on the temporary compatibility overload for old signatures.
  - Adding an explicit `private init` inside the struct body suppresses the newly synthesized `internal` initializer; provide both explicitly if callers need both.
  - An extension `init` whose signature matches the newly synthesized one causes a redeclaration error.
  - Untyped function references (`let make = Reading.init`) may bind to the new signature.

*Verification*: Verified on Xcode 27.1 / Swift 6.4 (macOS 27.0.1, Swift 5 & 6 modes) across private defaults, required private fields, `private(set)`, separate-module access, extension collisions, and `Reading.init` references; property wrappers/macros require separate expansion analysis.

## Type-Directed Swift Macros & Compilation Testing

Swift macros receive syntax trees, not a type-checker query API ([SE-0382](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0382-expression-macros.md#type-checked-macro-arguments-and-results), [SE-0389](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0389-attached-macros.md)). Prefer an explicit annotation when it keeps a macro simpler; otherwise delegate type reasoning to the compiler:

### 1. Overload-Selected Diagnostics

Pair constrained (`<T: Equatable>`) and unconstrained (`<T>`) `@attached(peer)` helper macros backed by `Accept` (returns `[]`) and `Reject` (throws `MacroExpansionErrorMessage`). Use distinct labels (`type: T.Type` for annotated fields, `value: T` for inferred fields) so metatypes do not select value overloads, and attach them via a `MemberAttributeMacro` ([SwiftSyntax](https://github.com/swiftlang/swift-syntax/blob/main/Sources/SwiftSyntaxMacros/MacroProtocols/MemberAttributeMacro.swift)).

- Empty peer expansions do not evaluate the helper argument at runtime.
- Selection reflects static constraints at the expansion site (an unconstrained generic `T` hits the fallback).
- Avoid overlapping unconstrained/class constraints (e.g., independent `Equatable` and `AnyObject` overloads become ambiguous on an `Equatable` class).

### 2. Associated-Type Witness for Inferred Field Types (Swift 5.10+ / [SE-0404](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0404-nested-protocols.md))

Emit a nested protocol + witness enum whose `static let seed = <defaultExpr>` lets the compiler infer an `associatedtype` usable in generated signatures:

```swift
public struct Entry {
    public var timestamp = Date.now
    public protocol FieldTypes { associatedtype Timestamp; static var seed: Timestamp { get } }
    public enum FieldWitness: FieldTypes { public static let seed = Date.now }
    public func replacingTimestamp(_ value: FieldWitness.Timestamp) -> Self { ... }
}
```

- Referring only to `FieldWitness.Timestamp` does not evaluate `seed`. Never read `seed` as an initializer default — stored static properties initialize once lazily and would share a single timestamp/ID across instances.
- **Hard limits**: Nested protocols are rejected inside generic contexts ([SE-0404](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0404-nested-protocols.md)); static witness storage obeys Swift 6 global isolation/Sendable checks ([SE-0412](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0412-strict-concurrency-for-global-variables.md)); public signatures cannot expose private witness types; relocating defaults into a nested witness can alter name lookup, contextual typing, and isolation.

### 3. Testing Compiler-Enforced Contracts

SwiftSyntax macro expansion tests ([Assertions.swift](https://github.com/swiftlang/swift-syntax/blob/c161c39b9687945370b430708e8a3795b707291a/Sources/SwiftSyntaxMacrosGenericTestSupport/Assertions.swift)) check syntax and macro diagnostics only — they do not verify overload selection, conformances, access control, or concurrency isolation. Pair them with compiler-backed fixture tests (invalid snippets compiled separately) that assert both accepted and rejected cases **and** the expected diagnostic text, recording compiler version, SDK, language mode, strict concurrency, default isolation, and feature flags.

*Verification*: Macro plugin overload selection, zero-eval trap, associated-type witness, and configuration-sensitive `swiftc -typecheck` checks verified on Xcode 27.1 / Swift 6.4 (macOS 27.0.1); CompilationTesting private beta was not executed.

## Custom `String.StringInterpolation` with `FormatStyle`

Prefer `"Total: \(amount.formatted(style))"` for one-offs ([FormatStyle](https://developer.apple.com/documentation/foundation/formatstyle)). Add a labeled `appendInterpolation` overload on `String.StringInterpolation` (`DefaultStringInterpolation`, [SE-0228](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0228-fix-expressiblebystringinterpolation.md)) only when a shared formatting convention cleans up repeated call sites:

```swift
@available(iOS 15.0, macOS 12.0, *)
extension String.StringInterpolation {
    mutating func appendInterpolation<F: FormatStyle>(
        _ value: F.FormatInput,
        format: F
    ) where F.FormatOutput == String {
        appendLiteral(format.format(value))
    }
}
```

- Constrain only `F.FormatOutput == String`; omit unnecessary `F.FormatInput: Equatable` constraints unless your body compares inputs. Never copy or escape the interpolation builder.
- **Localization boundary**: Extending `String.StringInterpolation` does **not** extend SwiftUI's [`LocalizedStringKey.StringInterpolation`](https://developer.apple.com/documentation/swiftui/localizedstringkey/stringinterpolation) (which already supports `FormatStyle`), and passing a prebuilt `String` to `Text` selects its non-localizing initializer.

*Verification*: Compiled and executed on Xcode 27.1 / Swift 6.4 (macOS 27.0.1) including non-`Equatable` inputs and rejection of attributed-output styles; SwiftUI localization extraction was not executed.

## `ContentBuilder` for Non-View DSLs (Xcode 27 / iOS 27 vs. Back-Deployment)

In Xcode 27 SDK, [`ContentBuilder`](https://developer.apple.com/documentation/swiftui/contentbuilder) aliases `ViewBuilder` (see [TN3211](https://developer.apple.com/documentation/technotes/tn3211-resolving-swiftui-source-incompatibilities-for-state-and-contentbuilder)). Reuse it only for internal, app-local DSLs in modules already importing SwiftUI; build a dedicated `@resultBuilder` ([SE-0289](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0289-result-builders.md)) when avoiding SwiftUI, needing custom grammar, or publishing a library.

### Availability Split

| Component | Deployment Requirement (Xcode 27.1 SDK) | Notes |
|---|---|---|
| `@ContentBuilder` alias | Earlier deployment targets supported | Alias for `ViewBuilder`; does not back-deploy unconstrained `buildBlock` |
| [`TupleContent`](https://developer.apple.com/documentation/swiftui/tuplecontent) type | iOS 26+ / macOS 26+ | Conforms to custom DSL protocol via `where repeat each Content: MyRule` |
| Stock unconstrained multi-value `buildBlock` returning `TupleContent` | **iOS 27+ / macOS 27+** | Fails typechecking unguarded on iOS/macOS 26 |
| Custom parameter-pack container (`struct RuleGroup<each Rule: MyRule>`) + `extension ContentBuilder` `buildBlock` | iOS 17+ / macOS 14+ | Uses [SE-0398](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0398-variadic-types.md) (runtime iOS 17+) & [SE-0408](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0408-pack-iteration.md) (Swift 6 compiler); wraps single-statement branches and extends `ViewBuilder` module-wide — audit overload collisions |

### Grammar & Container Limits

- **Bare `if`**: Requires `extension Optional: MyRule where Wrapped: MyRule`.
- **`ForEach`**: Requires stable `Identifiable` elements and evaluates its closure during traversal (keep construction side-effect-free). Does **not** enable raw `for` loops (stock `ViewBuilder` has no `buildArray`).
- **`if/else` & `switch`**: Produce underscored `_ConditionalContent` — switch to a domain-owned `@resultBuilder` instead of depending on underscored storage.
- **`if #available`**: Invokes `buildLimitedAvailability`, whose stock overloads require framework content conformances — check availability outside the builder instead.
- **Empty blocks**: Resolve to zero-length packs (`TupleContent` / `RuleGroup`), not `EmptyContent`; supply an explicit domain empty value if ambiguous. Do not assume `Group` or `Section` expose traversable child storage.

*Verification*: Both OS 27 (`TupleContent`) and OS 17/14 (`RuleGroup`) paths compiled and ran on Xcode 27.1 / Swift 6.4 (macOS 27.0.1 + iOS typechecks); negative checks confirmed rejection of raw loops, `if/else`, in-block `#available`, unguarded OS 26 stock blocks, and OS 16 pack containers.

## Sources

- [Computed Property in Swift explained with code examples](https://www.avanderlee.com/swift/computed-property/)
- [Method dispatch mechanisms in Swift: static and dynamic dispatch](https://nilcoalescing.com/blog/MethodDispatchMechanismsInSwift/)
- [some View? without parentheses in Swift 6.4](https://sarunw.com/posts/optional-opaque-and-existential-types/)
- [Memberwise Initializer in Swift explained with Code Examples](https://www.avanderlee.com/swift/memberwise-initializers/)
- [Advanced macro technique #1: Static type information](https://www.pointfree.co/blog/posts/232-advanced-macro-technique-1-static-type-information)
- [Advanced macro technique #2: Type inference](https://www.pointfree.co/blog/posts/233-advanced-macro-technique-2-type-inference)
- [Beta Preview: CompilationTesting](https://www.pointfree.co/blog/posts/234-beta-preview-compilationtesting)
- [ContentBuilder Explained](https://fatbobman.com/en/posts/contentbuilder-explained/)
- [Using SwiftUI ContentBuilder with non-View types](https://artemnovichkov.com/blog/using-swiftui-contentbuilder-with-non-view-types)
- [Defining custom string interpolation behavior in Swift](https://nilcoalescing.com/blog/DefiningCustomStringInterpolationBehaviorInSwift/)
