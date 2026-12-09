# System Extensions, Live Activities, Background Refresh & Spotlight

**Use when**: Implementing ActivityKit Live Activities (local or push-to-start), `BGAppRefreshTask` in SwiftUI, Notification Service Extension audio downloads vs AlarmKit, WidgetKit placement preferences, or Core Spotlight indexing and `CSUserQuery` search.
**Skip if**: You need synchronous locking primitives for extension callbacks ([actors-and-shared-state.md](actors-and-shared-state.md)) or general SwiftUI navigation/lifecycle ([navigation-sheets-and-focus.md](navigation-sheets-and-focus.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## Live Activities & Push-to-Start

### Target Setup & Payload Rules

- Add a Widget Extension with Live Activity support, set `NSSupportsLiveActivities = YES` in the app's `Info.plist`, include the `ActivityAttributes` type in both targets, and provide Lock Screen, expanded, compact leading/trailing, and minimal presentations in `ActivityConfiguration` ([Apple: Displaying live data](https://developer.apple.com/documentation/activitykit/displaying-live-data-with-live-activities), [NSSupportsLiveActivities](https://developer.apple.com/documentation/bundleresources/information-property-list/nssupportsliveactivities), [ActivityConfiguration](https://developer.apple.com/documentation/widgetkit/activityconfiguration)).
- Live Activities do **not** use widget timelines and cannot make direct network/location calls from the extension. Local updates require app runtime; starting locally does not grant continuous background execution.
- Keep fixed event identity (including a durable domain ID for relaunch correlation) in `ActivityAttributes` and mutable display fields in `ContentState`. Combined static + dynamic data must stay within **4 KB**.
- **Default JSON decoding only**: ActivityKit decodes remote push payloads with default JSON strategies—custom `Codable` encoding/decoding strategies cause remote starts/updates to fail ([Apple: Push notifications](https://developer.apple.com/documentation/activitykit/starting-and-updating-live-activities-with-activitykit-push-notifications)).
- **Swift 6 default `@MainActor` isolation**: Mark `ActivityAttributes` types `nonisolated` (adding `Sendable` alone leaves an isolated conformance that fails under ActivityKit's `@concurrent` update/end sequences).

```swift
import ActivityKit
import Foundation

nonisolated struct JourneyAttributes: ActivityAttributes, Sendable {
    struct ContentState: Codable, Hashable, Sendable {
        var currentStop: String
        var nextStop: String?
    }
    let journeyID: String
    let line: String
}
```

### Local Lifecycle & Reconciliation

- Check `ActivityAuthorizationInfo().areActivitiesEnabled` for UI affordances, and still catch errors from `Activity.request(attributes:content:pushType:)` (must originate foregrounded for local start; `pushType` is `nil`, `.token`, or `.channel(channelID)` on iOS 18+) ([Apple: request](https://developer.apple.com/documentation/activitykit/activity/request(attributes:content:pushtype:)), [areActivitiesEnabled](https://developer.apple.com/documentation/activitykit/activityauthorizationinfo/areactivitiesenabled)).
- Serialize per-activity `update` / `end` calls; do not fire uncoordinated tasks per tap.
- `staleDate` flips `context.isStale` in the widget; it does **not** schedule fetches, grant background time, or end the activity ([Apple: staleDate](https://developer.apple.com/documentation/activitykit/activitycontent/staledate)).
- Always pass final content to `end(_:dismissalPolicy:)`. Dismissal policies: `.immediate`, `.default` (up to 4 hours on Lock Screen), `.after(date)` (capped at 4 hours; user may still dismiss earlier). Standard activities run up to **8 hours active + 4 hours Lock Screen**—unsuitable for indefinite tracking ([Apple: end](https://developer.apple.com/documentation/activitykit/activity/end(_:dismissalpolicy:)), [ActivityUIDismissalPolicy](https://developer.apple.com/documentation/activitykit/activityuidismissalpolicy)).
- On launch, reconcile `Activity<T>.activities` (filtering `.active` / `.stale` by durable domain ID) before creating replacements, and observe `activityStateUpdates` to clear dismissed UI handles ([Apple: activities](https://developer.apple.com/documentation/activitykit/activity/activities), [activityStateUpdates](https://developer.apple.com/documentation/activitykit/activity/activitystateupdates-swift.property)).

### Remote Push-to-Start & Asset Hydration (iOS 17.2+)

- Observe `Activity<T>.pushToStartTokenUpdates` at app launch and upload rotated hex tokens to your server (broadcast channels cannot start activities) ([Apple: pushToStartTokenUpdates](https://developer.apple.com/documentation/activitykit/activity/pushtostarttokenupdates)).
- APNs headers/payload: `apns-push-type: liveactivity`, `apns-topic: <bundleID>.push-type.liveactivity`, `apns-priority` `5` (prefer `5` to preserve hourly budget; use `NSSupportsLiveActivitiesFrequentUpdates` only when needed) or `10`; `aps` requires `timestamp`, `"event": "start"`, `attributes-type`, `attributes`, `content-state`, and `alert`. On iOS 18+, add `"input-push-token": 1` or `"input-push-channel": "<channelID>"` (never send `input-push-channel` to pre-iOS 18 devices or start fails).
- **Hydrating assets > 4 KB**: Delivering a push-to-start wakes the app with background runtime to fetch assets. Inspect both `Activity<T>.activities` and `Activity<T>.activityUpdates`, deduplicate downloads per `activity.id`, write downsized files atomically into a shared App Group container (respecting widget memory limits), then call `activity.update(...)` to signal readiness. Observe `activity.pushTokenUpdates` asynchronously rather than reading `activity.pushToken` right after creation.

*Caveat*: Typechecked against Xcode 27.2 / iOS 16.2 & 17.2+ SDKs; APNs push-to-start delivery, background wake budgets, and signed App Group extension runtime were not executed locally.

## Background Content Refresh (`BGAppRefreshTask`)

For short-lived periodic refresh only (evaluate background `URLSession` for transfers and `BGProcessingTask` for heavy work) ([Apple: Background strategies](https://developer.apple.com/documentation/backgroundtasks/choosing-background-strategies-for-your-app)).

- **Setup**: Enable Background Modes → **Background fetch** (`UIBackgroundModes` contains `fetch`), add exact identifiers to `BGTaskSchedulerPermittedIdentifiers` in `Info.plist`, and register each identifier **exactly once** before launch finishes—a second registration kills the app ([Apple: Configuration](https://developer.apple.com/documentation/uikit/using-background-tasks-to-update-your-app), [register](https://developer.apple.com/documentation/backgroundtasks/bgtaskscheduler/register(fortaskwithidentifier:using:launchhandler:))).
- Presence of `BGTaskSchedulerPermittedIdentifiers` disables legacy `performFetchWithCompletionHandler` / `setMinimumBackgroundFetchInterval`.
- **SwiftUI**: Attach `.backgroundTask(.appRefresh(id))` on a single main `WindowGroup` scene ([Apple: backgroundTask](https://developer.apple.com/documentation/swiftui/scene/backgroundtask(_:action:))). Returning from the closure completes the task and suspends the app—do **not** call `BGTask.setTaskCompleted(success:)` in SwiftUI and do **not** spawn escaping `Task` / `Task.detached` work.
- **Scheduling semantics**: `earliestBeginDate` is a lower bound, not a guaranteed schedule ([Apple: earliestBeginDate](https://developer.apple.com/documentation/backgroundtasks/bgtaskrequest/earliestbegindate)). Resubmitting the same identifier replaces the pending request. Quota is **1 refresh + 10 processing requests per app** (shared across all refresh IDs) ([Apple: submit](https://developer.apple.com/documentation/backgroundtasks/bgtaskscheduler/submit(_:))). Reschedule the next refresh at the start of the handler and on `.background` scene phase.
- **iOS 27 deprecation**: `BGTaskScheduler.submit(_:)` is deprecated on iOS 27 in favor of `submitTaskRequest(_:completionHandler:)` / `try await submitTaskRequest(_:)`. Do not call the new API from the main thread or performance-critical paths; its callback runs on an arbitrary queue after an arbitrary delay ([Apple: submitTaskRequest](https://developer.apple.com/documentation/backgroundtasks/bgtaskscheduler/submittaskrequest(_:completionhandler:))).
- **Budget & cancellation**: Up to **30 seconds** max; check `Task.isCancelled` / `Task.checkCancellation()` between steps and persist incrementally.
- **Diagnose errors** (never discard with `try?`): `.notPermitted` (check `fetch` mode & `Info.plist` ID), `.unavailable` (Background App Refresh disabled or Simulator), `.tooManyPendingTaskRequests` (quota exceeded) ([Apple: notPermitted](https://developer.apple.com/documentation/backgroundtasks/bgtaskscheduler/error/code/notpermitted), [unavailable](https://developer.apple.com/documentation/backgroundtasks/bgtaskscheduler/error/code/unavailable)).

```swift
import BackgroundTasks
import SwiftUI

struct ContentProvider {
    let taskID = "com.example.app.fetch"

    func scheduleRefresh() {
        let request = BGAppRefreshTaskRequest(identifier: taskID)
        request.earliestBeginDate = Date(timeIntervalSinceNow: 15 * 60)
        do {
            // On iOS 27+, migrate to off-main `try await submitTaskRequest(request)`.
            try BGTaskScheduler.shared.submit(request)
        } catch let error as BGTaskScheduler.Error {
            switch error.code {
            case .notPermitted, .unavailable, .tooManyPendingTaskRequests:
                break // Log and diagnose by code; never silence with `try?`.
            default:
                break
            }
        } catch {}
    }

    func refresh() async {
        guard !Task.isCancelled else { return }
        // Perform cancellation-aware incremental fetch & persistence.
    }
}

@main
struct RefreshApp: App {
    @Environment(\.scenePhase) private var scenePhase
    private let provider = ContentProvider()

    var body: some Scene {
        WindowGroup { Text("App") }
            .backgroundTask(.appRefresh(provider.taskID)) {
                provider.scheduleRefresh()
                await provider.refresh()
            }
            .onChange(of: scenePhase) { _, newPhase in
                if newPhase == .background { provider.scheduleRefresh() }
            }
    }
}
```

- **Verification**: Check queued requests via `await BGTaskScheduler.shared.pendingTaskRequests()` ([Apple: getPendingTaskRequests](https://developer.apple.com/documentation/backgroundtasks/bgtaskscheduler/getpendingtaskrequests(completionhandler:))). Always validate real scheduling on a **physical device** (Simulator does not prove scheduling; debug triggers only verify one launch path).

## Notification Service Extensions & AlarmKit Boundaries

- **Choose the right mechanism**: Use `UNNotificationServiceExtension` + `UNNotificationSound` for remote messages with custom audio ([Apple: UNNotificationSound](https://developer.apple.com/documentation/usernotifications/unnotificationsound)). Reserve AlarmKit (iOS 26+, requires separate alarm authorization + `NSAlarmKitUsageDescription`) for actual alarms and countdowns—not as a workaround for critical/time-sensitive push delivery ([Apple: AlarmKit](https://developer.apple.com/documentation/alarmkit/scheduling-an-alarm-with-alarmkit), [WWDC25 Session 230](https://developer.apple.com/videos/play/wwdc2025/230/)).
- **Sound lookup rules differ by framework**:
  - `UNNotificationSound(named:)` searches app `Library/Sounds` → shared App Group `Library/Sounds` → main bundle ([Apple: init(named:)](https://developer.apple.com/documentation/usernotifications/unnotificationsound/init(named:)), [App Groups](https://developer.apple.com/documentation/xcode/configuring-app-groups)). Files must be AIFF, WAV, or CAF and **< 30 seconds** (longer falls back to default sound). Validate decoded bytes, generate unique per-notification filenames (overwriting a static name corrupts other pending alerts), and retain until delivered.
  - AlarmKit's `ActivityKit.AlertConfiguration.AlertSound.named(_:)` documents only main bundle or app data container `Library/Sounds`—it does **not** document App Group lookup ([Apple: AlertSound.named](https://developer.apple.com/documentation/activitykit/alertconfiguration/alertsound/named(_:))). Treat unverified blog reports combining AlarmKit + App Group from a service extension as unproven until verified on signed devices.
- **Service extension execution bounds**: Requires `aps.mutable-content: 1` and a visible `aps.alert` (never runs for silent/sound-only/badge-only pushes) ([Apple: UNNotificationServiceExtension](https://developer.apple.com/documentation/usernotifications/unnotificationserviceextension)). Budget is **at most 30 seconds**; missing the deadline delivers the original payload, so keep original alert text meaningful ([Apple: didReceive](https://developer.apple.com/documentation/usernotifications/unnotificationserviceextension/didreceive(_:withcontenthandler:))).
- **Expiry race safety**: `serviceExtensionTimeWillExpire()` runs on a **separate thread** ([Apple: timeWillExpire](https://developer.apple.com/documentation/usernotifications/unnotificationserviceextension/serviceextensiontimewillexpire())). Arbitrate success, failure, and expiry through one synchronized terminal state (e.g., `Mutex` / lock—see [actors-and-shared-state.md](actors-and-shared-state.md)), consume `contentHandler` exactly once, invoke it **outside** the lock, and cancel the retained download task on expiry.

*Caveat*: API typechecked under app-extension restrictions (Xcode 27.1); no APNs delivery, audio playback, or AlarmKit-from-extension execution was tested on device.

## WidgetKit Placement Preferences

`WidgetConfiguration.disfavoredLocations(_:for:)` (iOS 17+; [`.carPlay`](https://developer.apple.com/documentation/widgetkit/widgetlocation/carplay) requires **iOS 26+**) only places a widget under the gallery's **Other** section for the listed locations and families ([Apple: disfavoredLocations](https://developer.apple.com/documentation/swiftui/widgetconfiguration/disfavoredlocations(_:for:)), [WidgetLocation](https://developer.apple.com/documentation/widgetkit/widgetlocation)).

```swift
@available(iOS 26.0, *)
@MainActor
func discourageCarPlay<C: WidgetConfiguration>(
    _ configuration: C,
    families: [WidgetFamily]
) -> some WidgetConfiguration {
    configuration.disfavoredLocations([.carPlay], for: families)
}
```

- **Not a privacy control**: It does not block placement or redact sensitive banking/health data. Confidentiality requires explicit redaction/authorization policy.
- Check each `WidgetLocation` member's availability independently; `WidgetLocation` currently has no HomeView-specific member, so `.carPlay` does not imply a HomeView block.

## Core Spotlight Indexing & `CSUserQuery`

### Authoritative Store, Named Indexes & Serialization

- Keep your app's persistent store as the source of truth; Spotlight indexes expire (`expirationDate`) and can be lost or require repair ([Apple: Adding content](https://developer.apple.com/documentation/corespotlight/adding-your-app-s-content-to-spotlight-indexes), [Regenerating indexes](https://developer.apple.com/documentation/corespotlight/regenerating-your-app-s-indexes-on-demand)).
- Assign each `CSSearchableItem` a durable app-unique `uniqueIdentifier` (`domainIdentifier` only groups items) ([Apple: uniqueIdentifier](https://developer.apple.com/documentation/corespotlight/cssearchableitem/uniqueidentifier)).
- Use a **named `CSSearchableIndex`** in production (supports batching and data protection; reserve `.default()` for prototyping). Serialize **complete async index operations** across suspension points—actor isolation alone allows reentrancy across `await`, which can overlap batches ([Apple: CSSearchableIndex](https://developer.apple.com/documentation/corespotlight/cssearchableindex)).
- `indexSearchableItems` returning without error means the operation was journaled, not immediately searchable ([Apple: indexSearchableItems](https://developer.apple.com/documentation/corespotlight/cssearchableindex/indexsearchableitems(_:completionhandler:))).
- **`isUpdate = true` is not an upsert**: It updates existing items more efficiently (setting an attribute to `nil` removes it), but **silently ignores items absent from the index**. Leave `isUpdate = false` for initial indexing and rebuilds ([Apple: isUpdate](https://developer.apple.com/documentation/corespotlight/cssearchableitem/isupdate)).
- **Client state checkpoints**: `endBatch(withClientState:)` stores up to **250 bytes**; store a meaningful revision/progress marker (not just a first-launch flag) and advance it only after batch work succeeds ([Apple: endBatch](https://developer.apple.com/documentation/corespotlight/cssearchableindex/endbatch(withclientstate:completionhandler:))).
- **Deep links & reindex extension**: Handle `onContinueUserActivity(CSSearchableItemActionType)`, read `activity.userInfo?[CSSearchableItemActivityIdentifier]`, and resolve against the live store (gracefully handle deleted/unavailable records) ([Apple: CSSearchableItemActionType](https://developer.apple.com/documentation/corespotlight/cssearchableitemactiontype), [onContinueUserActivity](https://developer.apple.com/documentation/swiftui/view/oncontinueuseractivity(_:perform:))). For background index repair, add a CoreSpotlight Delegate extension subclassing `CSIndexExtensionRequestHandler` with a shared App Group container for the mutable store, and acknowledge completion only after reindexing finishes.

### In-App Search with `CSUserQuery`

- Use `CSUserQuery(userQueryString:userQueryContext:)` for user-typed free text—never the inherited `CSSearchQuery(queryString:queryContext:)`, which expects Spotlight predicate syntax ([Apple: CSUserQuery](https://developer.apple.com/documentation/corespotlight/csuserquery/init(userquerystring:userquerycontext:)), [CSSearchQuery](https://developer.apple.com/documentation/corespotlight/cssearchquery)). Semantic search, `CSUserQuery.prepare()` (call once before search UI appears; increases memory—never per keystroke), and `userEngaged(_:visibleItems:interaction:)` require iOS 18+ / macOS 15+ ([Apple: Search interface guide](https://developer.apple.com/documentation/corespotlight/building-a-search-interface-for-your-app), [userEngaged](https://developer.apple.com/documentation/corespotlight/csuserquery/userengaged(_:visibleitems:interaction:))).
- Iterating `query.responses` starts the search automatically—do **not** also call `start()`. Each `CSUserQuery` is single-use ([Apple: responses](https://developer.apple.com/documentation/corespotlight/csuserquery/responses-swift.property)).
- `CSUserQueryContext.enableRankedResults` defaults to `true`; still pass an explicit configured context (note: `CSSearchableIndex(name:)` is not a query-scoping parameter, so filter resolved IDs to the active screen's dataset) ([Apple: enableRankedResults](https://developer.apple.com/documentation/corespotlight/csuserquerycontext/enablerankedresults)).
- **Debounce, cancel, and version results**: Cancelling a SwiftUI `.task(id:)` does not guarantee prompt Spotlight query cancellation. Retain the `CSUserQuery` handle on `@MainActor`, call `query.cancel()` on input change or view disappearance, and gate result/error publication with a monotonic request ID (handles `A → B → A` races without stale overwrites).

```swift
import CoreSpotlight

@MainActor
func collectResults(from query: CSUserQuery) async throws -> [CSUserQuery.Item] {
    var results: [CSUserQuery.Item] = []
    for try await response in query.responses {
        try Task.checkCancellation()
        if case .item(let result) = response { results.append(result) }
    }
    try Task.checkCancellation()
    return results
}
```

*Caveat*: Core Spotlight snippets typechecked on Xcode 27.0 (iOS 16 / macOS 13 deployment); index visibility, semantic ranking quality, and reindex extension execution require signed-app testing on target OSes.

## Sources

- [Getting started with Live Activities in SwiftUI](https://tanaschita.com/activitykit-live-activities-swiftui/)
- [How I sent a video to your lock screen](https://blog.jacobstechtavern.com/p/videos-on-your-lock-screen)
- [Scheduling and handling background app refresh in SwiftUI](https://nilcoalescing.com/blog/SchedulingAndHandlingBackgroundAppRefreshInSwiftUI/)
- [Building apps is a system design exercise](https://blog.jacobstechtavern.com/p/apps-system-design)
- [iOS Code Review Issue #92](https://ioscodereview.com/issues/issue-92-xcode-27-1-is-final-app-review-names-bait-and-switch-and-your-widgets-are-headed-to-homeview/)
- [Core Spotlight integration for Spotlight and internal app search](https://nilcoalescing.com/blog/CoreSpotlightIntegration/)
