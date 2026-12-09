# Testing Concurrent Code and App Intents

**Use when**: Writing deterministic async unit tests in Swift Testing (or migrating legacy XCTest async tests), fixing flaky intermediate-state assertions, testing cancellation or retain cycles, or testing the out-of-process App Intents registration and execution path.
**Skip if**: You need production task/isolation design — use [concurrency-core.md](concurrency-core.md) and [actors-and-shared-state.md](actors-and-shared-state.md). For macro compiler-contract testing, use [swift-language-patterns.md](swift-language-patterns.md). For App Intents implementation details, use [system-extensions-and-widgets.md](system-extensions-and-widgets.md).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect `Package.swift` / `.pbxproj` before version- or isolation-sensitive changes.

## Swift Testing First

Prefer [Swift Testing](https://developer.apple.com/documentation/testing) (`@Suite`, `@Test`, `#expect`, value-type suites) over `XCTest` for new tests. Match test/suite actor isolation (`@MainActor`) to the system under test, and test public behavior rather than reaching into isolated internals.

### Observing Async Events: `confirmation` vs. Continuations

- **Structured async work**: Use `await confirmation { confirm in ... }`. You **must** `await` the triggering work inside the closure; otherwise `confirmation` evaluates before the callback fires.
- **Unstructured spawned tasks**: Bridge completion with `await withCheckedContinuation` (e.g., paired with `withObservationTracking`) so the test resumes deterministically when state changes.

```swift
@Test
@MainActor
func structuredObservationConfirmation() async {
    let searcher = ArticleSearcher()
    await confirmation { confirm in
        _ = withObservationTracking {
            searcher.results
        } onChange: {
            confirm()
        }
        await searcher.search("swift") // Must await inside confirmation
    }
    #expect(!searcher.results.isEmpty)
}
```

### Async Setup & Teardown

`init() async throws` works in Swift Testing, but `deinit` is synchronous. For shared async teardown across a suite or test, implement `TestScoping` (`SuiteTrait` / `TestTrait`) backed by `@TaskLocal` storage (or use Swift 6.4 `defer { await cleanup() }` inside an individual async test body — see [concurrency-core.md](concurrency-core.md)):

```swift
@MainActor
struct DatabaseTrait: SuiteTrait, TestTrait, TestScoping {
    func provideScope(
        for test: Test,
        testCase: Test.Case?,
        performing function: () async throws -> Void
    ) async throws {
        let db = Database()
        try await TestEnv.$database.withValue(db) {
            await db.prepare()
            try await function()
            await db.cleanup()
        }
    }
}
```

## Deterministic Concurrency Tests & Contracts

### Eliminating Flaky Intermediate-State Assertions

Asserting `isLoading == true` immediately after launching an unstructured `Task` is a race condition — the task may not have started or may already have finished. Never rely on arbitrary `Task.sleep` calls as a synchronization primitive.

Instead, control scheduling with `withMainSerialExecutor` from [swift-concurrency-extras](https://github.com/pointfreeco/swift-concurrency-extras) plus `await Task.yield()`:

```swift
import ConcurrencyExtras

@Suite(.serialized) // Mandatory: withMainSerialExecutor breaks under parallel test execution
@MainActor
struct ImageFetcherTests {
    @Test
    func isLoadingTransitionsDeterministically() async throws {
        try await withMainSerialExecutor {
            let fetcher = ImageFetcher { _ in
                await Task.yield()
                return Data()
            }
            let task = Task { try await fetcher.fetch(sampleURL) }
            await Task.yield()

            #expect(fetcher.isLoading == true)
            try await task.value
            #expect(fetcher.isLoading == false)
        }
    }
}
```

### Testing Cancellation & Retain Cycles

- **Cancellation**: Cancel the task, `try await task.value`, call `Issue.record("Expected CancellationError")` if it returns normally, and catch `is CancellationError`.
- **Deallocation / retain cycles**: Capture a `weak var` to the owner, start its async work, release the strong reference, let bounded tasks settle (or cancel explicitly), and assert `#expect(weakOwner == nil)` (see [actors-and-shared-state.md](actors-and-shared-state.md)).

## Legacy XCTest Concurrency Patterns & Migration

| XCTest (Legacy) | Swift Testing (Preferred) | Critical Rule |
|---|---|---|
| `final class MyTests: XCTestCase` | `@Suite struct MyTests` | Avoid shared mutable class state across tests |
| `XCTAssertEqual` / `XCTAssertNil` | `#expect(...)` / `#require(...)` | Rich failure diagnostics |
| `expectation` + `await fulfillment(of: [exp], timeout: 10)` | `await confirmation { ... }` | **Never** call `wait(for:)` in an `async` XCTest method — it deadlocks |
| `override func setUp() async throws` / `tearDown() async throws` | `init() async throws` + `TestScoping` trait | `deinit` cannot run async cleanup |
| `override func invokeTest() { withMainSerialExecutor { super.invokeTest() } }` | `@Suite(.serialized)` + `withMainSerialExecutor` | Serial execution required for main serial executor |

## Out-of-Process App Intents Integration Testing (`AppIntentsTesting`, Xcode 27+ / OS 27+)

Calling `intent.perform()` directly in unit tests validates business logic, **not** metadata registration, parameter resolution, or entity transport across process boundaries. Keep unit tests for domain logic and add `AppIntentsTesting` tests for the integration path.

### Requirements & Pattern

Per Apple's [Testing your App Intents code](https://developer.apple.com/documentation/appintentstesting/testing-your-app-intents-code):

- Must run in a **UI Testing target** against a live launched `XCUIApplication()` signed with the **same team** as the app.
- `import AppIntentsTesting` in the UI test target without importing internal app types.
- Look up registered definitions dynamically via [`IntentDefinitions(bundleIdentifier:)`](https://developer.apple.com/documentation/appintentstesting/intentdefinitions):

```swift
import XCTest
import AppIntentsTesting

@available(iOS 27.0, macOS 27.0, *)
final class TimerIntentTests: XCTestCase {
    @MainActor
    func testStartTimer() async throws {
        let app = XCUIApplication()
        app.launch()
        let definitions = IntentDefinitions(bundleIdentifier: "com.example.Timer")
        let timer = definitions.entities["TimerEntity"]
            .makeReference(identifier: "deep-work")
        let result = try await definitions.intents["StartTimerIntent"]
            .makeIntent(timer: timer)
            .run()
        let returned: AnyAppEntity = try result.value
        let title: String = try returned.title
        XCTAssertEqual(title, "Deep Work")
    }
}
```

### Guardrails & Boundaries

- **Deterministic seeding**: Seed test data before asserting. If you add setup-only intents, both **exclude them from shipping build configurations** and set `isDiscoverable = false` (hiding discoverability alone leaves them compiled into the binary).
- **Dynamic lookup fragility**: Use `.intents` (plural). Dynamic string lookups and `AnyAppEntity` property access move rename/shape mistakes to runtime — re-run these tests after renaming intents, entities, or properties. Note that a failed lookup in tests does not by itself prove existing user-saved Shortcuts broke.
- **Scope boundary**: `.run()` exercises the App Intents runtime infrastructure, not spoken Siri utterances, Siri discoverability, or natural-language resolution. Add explicit entity-query tests when query resolution is part of the contract.

*Verification*: Scaffold typechecked on Xcode 27.1 / Swift 6.4 (macOS 27.0 SDK, Swift 5 & 6 modes, complete strict concurrency); live signed app execution, dynamic name resolution, and entity-query runs require a matching app bundle.

## Troubleshooting Quick Reference

| Symptom | Likely Cause | Fix |
|---|---|---|
| Test hangs until timeout | Unfulfilled continuation/expectation or infinite `AsyncStream` without `finish()` | Ensure callback resumes exactly once; finish streams or cancel tasks |
| Flaky pass/fail on intermediate state | Uncontrolled scheduling of unstructured `Task` | Wrap in `withMainSerialExecutor`, mark `@Suite(.serialized)`, step with `Task.yield()` |
| Deadlock in `async` XCTest | Calling synchronous `wait(for:)` inside `async` test | Replace with `await fulfillment(of:timeout:)` |
| `confirmation` fails with 0 calls | Triggering async work was not awaited inside `confirmation` closure | `await` the async operation inside `confirmation`, or use a continuation for unstructured tasks |
| Actor isolation error in test | Test lacks actor annotation matching SUT | Annotate `@Test` or `@Suite` with `@MainActor` (or `await` actor calls) |

## Sources

- [iOS Code Review, issue 92](https://ioscodereview.com/issues/issue-92-xcode-27-1-is-final-app-review-names-bait-and-switch-and-your-widgets-are-headed-to-homeview/)
