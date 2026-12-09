# Apple Services, Foundation Models & System API Traps

**Use when**: Integrating DeviceCheck App Attest, configuring Foundation Models `DynamicProfile` policies and token-budget preflight checks, guarding `OSLog` level checks across deployment targets, or converting Swift `URL`s to filesystem paths.
**Skip if**: You are previewing `@Generable` partial fixtures ([previews-and-xcode-workflows.md](previews-and-xcode-workflows.md)) or managing actor/concurrency primitives ([concurrency-core.md](concurrency-core.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## DeviceCheck App Attest (iOS/iPadOS)

App Attest supplements—never replaces—user authentication, authorization, and HTTPS. The server owns the trust decision ([Apple: Establishing app integrity](https://developer.apple.com/documentation/devicecheck/establishing-your-app-s-integrity)).

### Key Lifecycle & Registration

- Configure the App Attest capability/environment ([Apple: environment entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.devicecheck.appattest-environment)) and check `DCAppAttestService.shared.isSupported` before every operation; define an explicit server policy for unsupported devices (never treat them as silently verified).
- Generate one key per user per device via `generateKey()` and persist the key ID immediately (private key lives in Secure Enclave; losing the ID loses the key). Track registration completion separately from key generation. Normal app updates keep keys; reinstall/restore/migration requires re-registration.
- Request a unique, random, one-time server challenge of **at least 16 bytes**, hash with SHA-256, call `attestKey(_:clientDataHash:)`, and send `(keyID, attestation)` to the server. Mark registered only after server verification succeeds.
- **Retry contract**: On `DCError.serverUnavailable`, retry later with the **same key ID and clientDataHash** (do not generate keys in a retry loop). On an upload timeout *after* `attestKey` succeeded, reconcile server state first—re-attesting an already-attested key can fail with `DCError.invalidKey` ([Apple: attestKey](https://developer.apple.com/documentation/devicecheck/dcappattestservice/attestkey(_:clientdatahash:completionhandler:)), [invalidKey](https://developer.apple.com/documentation/devicecheck/dcerror-swift.struct/invalidkey)).

### Byte-Exact Assertions & Server Validation

Hash the exact serialized `clientData` bytes (containing the fresh ≥16-byte one-time challenge and authoritative operation parameters) with SHA-256, call `generateAssertion(_:clientDataHash:)`, and transmit those **exact bytes** (Base64-encoded if wrapped in JSON—never re-encode decoded JSON on the server, since key order/escaping may differ). The server must execute the signed payload rather than conflicting unsigned headers/query parameters ([Apple: Server validation](https://developer.apple.com/documentation/devicecheck/validating-apps-that-connect-to-your-server), [Validation guide](https://developer.apple.com/documentation/devicecheck/attestation-object-validation-guide)).

```swift
import CryptoKit
import DeviceCheck
import Foundation

nonisolated func makeProtectedRequest(
    keyID: String,
    challenge: Data,
    resourceID: String
) async throws -> (clientData: Data, assertion: Data) {
    let service = DCAppAttestService.shared
    guard service.isSupported else { throw DCError(.featureUnsupported) }
    guard challenge.count >= 16 else { throw DCError(.invalidInput) }

    let clientData = try JSONEncoder().encode([
        "action": "downloadResource",
        "resourceID": resourceID,
        "challenge": challenge.base64EncodedString()
    ])
    let assertion = try await service.generateAssertion(
        keyID,
        clientDataHash: Data(SHA256.hash(data: clientData))
    )
    return (clientData, assertion)
}
```

- **Server checks**: On registration, verify cert chain to Apple App Attest root, challenge-bound nonce, public-key hash/key ID, App ID hash (**App ID prefix** + bundle ID; prefix is usually Team ID, not guaranteed identical), initial counter `0`, environment, credential ID, and store receipt for fraud assessment. On assertions, verify signature, App ID hash, one-time challenge, and counter strictly greater than the last accepted value (`> 0` on first assertion).
- **Concurrency & replay**: Make challenge consumption and counter compare-and-swap **atomic** on the server, and serialize protected request/response flows per key on the client if concurrent requests must not fail from out-of-order counters.
- **Environment & rollout boundaries**: Separate dev/prod records—TestFlight, App Store, and Enterprise always use production regardless of dev entitlement. Stagger onboarding to handle throttling ([Apple: Preparing to use App Attest](https://developer.apple.com/documentation/devicecheck/preparing-to-use-the-app-attest-service)). Resolve Apple's doc discrepancy on dev `aaguid` naming and newer OS launch-validation/bundle-version fields against your target service before deploying a verifier.

*Caveat*: Client helpers typechecked on Xcode 27.1 (iOS 14+); no Secure Enclave, Apple attestation exchange, or backend verifier was executed locally.

## Foundation Models: Dynamic Profiles & Token Budgeting

### Dynamic Profile Precedence (iOS/macOS 27+, Xcode 27 SDK)

[`DynamicProfileModifier`](https://developer.apple.com/documentation/foundationmodels/languagemodelsession/dynamicprofilemodifier) composes request-by-request configuration over a `Profile` ([Apple: Dynamic profiles](https://developer.apple.com/documentation/foundationmodels/composing-dynamic-sessions-with-instructions-and-profiles)):

- **Inner wins over outer**: For conflicting settings, the modifier **nearest the `Profile`** overrides outer defaults (place required overrides inside defaults).
- **Call-site `GenerationOptions`** override matching generation settings (temperature, token caps) without replacing the model; lifecycle callbacks accumulate.
- Share one `@Observable` policy object passed into `LanguageModelSession(profile:)` and mutate it serially between requests (copied value flags won't reflect later toggles; `@Observable` provides observation, not thread synchronization).
- [`maximumResponseTokens`](https://developer.apple.com/documentation/foundationmodels/generationoptions/maximumresponsetokens) can truncate output early **without throwing**—always validate completeness and do not rely on tight caps for structured output.
- [`historyTransform(_:)`](https://developer.apple.com/documentation/foundationmodels/languagemodelsession/dynamicprofile/historytransform(_:)) transforms entries sent on that request while preserving the global transcript (and does not redact saved history). Entry counts are neither token budgets nor turn counts; preserve tool-call/output pairs rather than blindly taking a suffix.

```swift
import FoundationModels
import Observation

@Observable
final class AssistantPolicy { var usesLocalModel = false }

@available(iOS 27.0, macOS 27.0, *)
struct LocalBudget: LanguageModelSession.DynamicProfileModifier {
    let enabled: Bool
    let responseTokens: Int

    func body(content: Content) -> some LanguageModelSession.DynamicProfile {
        if enabled {
            content
                .model(SystemLanguageModel.default)
                .temperature(0.3)
                .maximumResponseTokens(responseTokens)
        } else {
            content
        }
    }
}

@available(iOS 27.0, macOS 27.0, *)
struct AssistantProfile<Remote: LanguageModel>: LanguageModelSession.DynamicProfile {
    let policy: AssistantPolicy
    let remote: Remote
    let responseTokens: Int

    var body: some LanguageModelSession.DynamicProfile {
        Profile { Instructions("Answer briefly using plain language.") }
            .modifier(LocalBudget(enabled: policy.usesLocalModel, responseTokens: responseTokens))
            .model(remote)     // Outer default; LocalBudget wins when enabled
            .temperature(0.7)
    }
}
```

### Local Token-Budget Screening (iOS/macOS 26.4+)

Measure actual tokens with [`SystemLanguageModel.tokenCount(for:)`](https://developer.apple.com/documentation/foundationmodels/systemlanguagemodel/tokencount(for:)) against [`contextSize`](https://developer.apple.com/documentation/foundationmodels/systemlanguagemodel/contextsize) instead of hardcoding windows or character heuristics ([Apple: Managing context window](https://developer.apple.com/documentation/foundationmodels/managing-the-context-window), [Generating content](https://developer.apple.com/documentation/foundationmodels/generating-content-and-performing-tasks-with-foundation-models)).

```swift
@available(iOS 26.4, macOS 26.4, *)
func hasLocalSummaryBudget(
    for prompt: Prompt,
    instructions: Instructions,
    responseReserve: Int,
    framingReserve: Int,
    model: SystemLanguageModel = .default
) async throws -> Bool {
    precondition(responseReserve > 0 && framingReserve >= 0)
    try Task.checkCancellation()
    guard model.isAvailable else { return false }

    let promptTokens = try await model.tokenCount(for: prompt)
    let instructionTokens = try await model.tokenCount(for: instructions)
    try Task.checkCancellation()

    let capacity = model.contextSize
    guard responseReserve <= capacity, framingReserve <= capacity - responseReserve else {
        return false
    }
    let inputBudget = capacity - responseReserve - framingReserve
    return instructionTokens <= inputBudget && promptTokens <= inputBudget - instructionTokens
}
```

- The helper above applies **only to a fresh, single-turn, text-only session** without tools or generated schemas. For multiturn sessions, recount the effective history with the [transcript-entry overload](https://developer.apple.com/documentation/foundationmodels/systemlanguagemodel/tokencount(for:)-8ywjk) plus active instructions, tools, and schemas (note: dynamic profile `history` excludes dynamic instructions; compute async counts before entering synchronous `body`).
- **Explicit cloud consent**: A `false` budget result or a caught local error does **not** authorize uploading user content to a remote provider. Enforce data-sharing policy, entitlements, and remote budgets separately.

*Caveat*: Typechecked against Xcode 27.1 (iOS/macOS 26.4 & 27 SDKs); no live model execution or token counts were run.

## `OSLog` Availability Trap (`Logger.isEnabled(type:)`)

Ordinary `Logger.debug(...)` / `Logger.info(...)` calls already defer interpolation via `OSLogMessage`. Only test log enablement manually before genuinely expensive diagnostic work.

- **Critical SDK bug (Xcode 27.2)**: [`Logger.isEnabled(type:)`](https://developer.apple.com/documentation/os/logger/isenabled(type:)) was introduced in **26.4** across all Apple OSes (confirmed by Apple DTS on [Apple Forums #855301](https://developer.apple.com/forums/thread/855301?answerId=914801022#914801022)), **but `os.swiftmodule` in Xcode 27.2 SDKs omits the 26.4 `@available` attribute**, declaring it under `Logger`'s macOS 11 / iOS 14 availability.
- **Consequence**: Lower deployment targets compile with zero diagnostics, and **even `if #available(macOS 26.4, iOS 26.4, *)` emits a strong (non-weak) import** of `_$s2os6LoggerV9isEnabled4typeSbSo0a5_log_E2_ta_tF` from `libswiftos.dylib`, causing an immediate `dyld` `Symbol not found` crash at launch on pre-26.4 OSes (e.g., macOS 15.6.1, macOS 26.2).
- **Safe workaround**: Retain an `OSLog` handle, construct `Logger(handle)`, and check [`handle.isEnabled(type:)`](https://developer.apple.com/documentation/os/oslog/isenabled(type:)), which lowers directly to `os_log_type_enabled` in `libSystem` (macOS 10.12+ / iOS 10+ / visionOS 1+).

```swift
import OSLog

struct ScopedLog: Sendable {
    let handle: OSLog
    let logger: Logger

    init(subsystem: String, category: String) {
        let handle = OSLog(subsystem: subsystem, category: category)
        self.handle = handle
        self.logger = Logger(handle)
    }

    func logExpensiveDebug(_ buildSummary: () -> String) {
        guard handle.isEnabled(type: .debug) else { return }
        let summary = buildSummary()
        logger.debug("\(summary)") // Keeps private redaction by default
    }
}
```

When deploying below the SDK's latest OS, audit non-weak external imports with `nm -m <binary>` or `dyld_info -imports <binary>` and smoke-test launch on the minimum supported OS.

*Caveat*: Strong-import linkage and `ScopedLog` `libSystem` linkage verified empirically on Xcode 27.2 (macOS 27.2 host); pre-26.4 launch crash confirmed via DTS/developer reports.

## Extracting Filesystem Paths from Swift `URL`

Stay in `URL` whenever Apple APIs accept `URL` directly (`FileManager`, `Data(contentsOf:)`, `FileHandle`). When bridging to `Process`, POSIX/C, SQLite, or display/logging, **do not mechanically replace deprecated `URL.path`** ([Apple: URL.path](https://developer.apple.com/documentation/foundation/url/path)) with `url.path()` or bare `url.path(percentEncoded: false)`:

1. **Flipped default**: [`url.path()`](https://developer.apple.com/documentation/foundation/url/path(percentencoded:)) defaults to `percentEncoded: true` (turning spaces/`#`/`%` into `%20`/`%23`/`%25`), silently breaking filesystem paths.
2. **Relative `baseURL` OS split**: `Bundle.url(forAuxiliaryExecutable:)`, `URL(filePath:relativeTo:)`, and `URL(string:relativeTo:)` carry a `baseURL`. On pre-macOS 26 / iOS 16–18 runtimes ([swift-foundation #1011](https://github.com/swiftlang/swift-foundation/issues/1011), [Swift Forums #75358](https://forums.swift.org/t/url-path-vs-path-percentencoded-for-file-urls/75358)), `url.path(percentEncoded: false)` did **not** resolve `baseURL` (returning `"tool"` instead of `"/Applications/.../tool"`). Always resolve [`url.absoluteURL`](https://developer.apple.com/documentation/foundation/url/absoluteurl) first across mixed deployment targets.
3. **Trailing slash on directories**: Deprecated `.path`, `FilePath(url)?.string`, and `withUnsafeFileSystemRepresentation` strip trailing `/` on non-root directories; `path(percentEncoded: false)` preserves it (`"/Users/Jane/Docs/"`). Audit equality/prefix/CLI checks when migrating.

| Boundary | Preferred API | Trailing `/` on dirs | Rejects non-`file://` |
|---|---|---|---|
| Cross-OS `String` path | `url.absoluteURL.path(percentEncoded: false)` (check `isFileURL`) | Preserved | No |
| Clean `.` / `..` / `/private` alias | `url.absoluteURL.standardizedFileURL.path(percentEncoded: false)` | Preserved | No |
| Typed `System` path | [`FilePath`](https://developer.apple.com/documentation/system/filepath)`(url.absoluteURL)` → `.string` | Stripped | Yes (`nil`) |
| Direct POSIX / C API | [`url.absoluteURL.withUnsafeFileSystemRepresentation`](https://developer.apple.com/documentation/foundation/url/withunsafefilesystemrepresentation(_:)) (check `isFileURL`) | Stripped | No |

### Edge Cases to Guard

- **Non-file URLs**: Both `path(percentEncoded:)` and `withUnsafeFileSystemRepresentation` return strings for `https://` URLs—always check `url.isFileURL`.
- **Invalid UTF-8 percent escapes**: Malformed URLs like `file:///tmp/bad%FFname` yield empty `""` across all three APIs rather than `nil`; reject empty paths on untrusted input.
- **`standardizedFileURL` vs `resolvingSymlinksInPath()`**: [`standardizedFileURL`](https://developer.apple.com/documentation/foundation/url/standardizedfileurl) cleans `.`/`..` and `/private/tmp` → `/tmp` without general symlink resolution; call [`resolvingSymlinksInPath()`](https://developer.apple.com/documentation/foundation/url/resolvingsymlinksinpath()) only when canonical disk resolution is intended.
- **Pointer lifetime**: Never let the `UnsafePointer<CChar>` from `withUnsafeFileSystemRepresentation` escape its closure.

```swift
import Foundation
import System

enum LocalFilePath {
    static func string(from url: URL, standardize: Bool = false) -> String? {
        guard url.isFileURL else { return nil }
        let resolved = standardize ? url.absoluteURL.standardizedFileURL : url.absoluteURL
        let path = resolved.path(percentEncoded: false)
        return path.isEmpty ? nil : path
    }

    static func filePath(from url: URL) -> FilePath? {
        guard let path = FilePath(url.absoluteURL), !path.isEmpty else { return nil }
        return path
    }

    static func withPOSIXPath<Result>(
        from url: URL,
        _ body: (UnsafePointer<CChar>) throws -> Result
    ) rethrows -> Result? {
        guard url.isFileURL else { return nil }
        return try url.absoluteURL.withUnsafeFileSystemRepresentation { pointer in
            guard let pointer, pointer.pointee != 0 else { return nil }
            return try body(pointer)
        }
    }
}
```

*Caveat*: Behavior empirically verified on macOS 27.2 (Xcode 27.2); pre-macOS 26 relative-URL behavior rests on `swift-foundation #1011` maintainer confirmation.

## Sources

- [Apple App Attest in iOS Development](https://livsycode.com/best-practices/apple-app-attest-in-ios-development/)
- [Building a custom DynamicProfileModifier in Foundation Models](https://artemnovichkov.com/blog/building-a-custom-dynamic-profile-modifier-in-foundation-models)
- [Apple Foundation Models: Hybrid AI with Dynamic Profiles](https://peterfriese.dev/blog/2026/hybrid-ai-apple-foundation-models-gemini)
- [A Logger symbol missing on macOS 15 kept my Mac app from launching](https://yardlet.app/blog/logger-isenabled-macos-15.html)
- [Missing Logger Symbol on macOS 15](https://mjtsai.com/blog/2026/11/02/missing-logger-symbol-on-macos-15/)
- [iOS Code Review Issue #94](https://ioscodereview.com/issues/issue-94-cocoapods-closes-next-week-siri-can-call-your-intents-and-prices-move-december-3/)
- [Getting a File Path From a Swift URL](https://mjtsai.com/blog/2026/10/20/getting-a-file-path-from-a-swift-url/)
- [iOS Code Review Issue #93](https://ioscodereview.com/issues/issue-93-ios-27-2-is-out-uiview-margins-went-to-zero-and-the-duo-is-in-peoples-hands/)
