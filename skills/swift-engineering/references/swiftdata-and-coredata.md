# SwiftData and Core Data

**Use when**: Modeling SwiftData schemas with CloudKit sync, tuning list fetch shapes, handling failed `ModelContext.save()` / `rollback()` recovery, or integrating Core Data safely with Swift 6 concurrency and `@MainActor` isolation.
**Skip if**: You need general actor/Sendable rules ([actors-and-shared-state.md](actors-and-shared-state.md), [concurrency-core.md](concurrency-core.md)) or SwiftUI `@Observable` / view state flow ([state-and-observation.md](state-and-observation.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## SwiftData CloudKit Sync & Seeded-Data Identity

Automatic SwiftData CloudKit sync requires the iCloud capability (CloudKit enabled) and Background Modes remote notifications. The default container is inferred from entitlements; use `ModelConfiguration(cloudKitDatabase:)` when selecting among multiple containers or `.none` to disable sync ([Apple: Syncing model data](https://developer.apple.com/documentation/swiftdata/syncing-model-data-across-a-persons-devices)).

### CloudKit Schema Constraints

With CloudKit enabled, enforce every documented constraint and validate against the live development schema before shipping ([Apple: SwiftData sync constraints](https://developer.apple.com/documentation/swiftdata/syncing-model-data-across-a-persons-devices), [Apple: Core Data for CloudKit](https://developer.apple.com/documentation/coredata/creating-a-core-data-model-for-cloudkit)):

- **No `@Attribute(.unique)`**: CloudKit syncs concurrently and cannot enforce server-side uniqueness.
- **Default values or optional attributes**: Every stored property must either have a default value or be optional.
- **Optional relationships with explicit inverses**: All relationships must be optional; set inverses explicitly when SwiftData cannot reliably infer them because CloudKit delivers changes out of order.
- **No `.deny` delete rule** and **no atomic relationship processing** on iCloud servers.
- **Additive production schemas**: Promoted CloudKit schemas are additive only; local tests passing do not validate production compatibility.

### Three Distinct Identities

| Identity | Scope | Role |
|---|---|---|
| **Business key** | App-defined attribute (e.g., fixed UUID/code) | Identifies the same domain concept across devices; maps to an ordinary CloudKit field, **not** `CKRecord.ID` ([Apple: Reading CloudKit records](https://developer.apple.com/documentation/coredata/reading-cloudkit-records-for-core-data)). |
| **CloudKit record ID** | `CKRecord.ID` (name + zone ID) | CloudKit's record identity within a database; identical business keys do not produce identical record IDs ([Apple: CKRecord.ID](https://developer.apple.com/documentation/cloudkit/ckrecord/id)). |
| **Local persisted ID** | `PersistentModel.persistentModelID` | Distinguishes individual local rows when unmerged duplicates may coexist; do not key UI rows on a potentially duplicated business key ([Apple: PersistentModel](https://developer.apple.com/documentation/swiftdata/persistentmodel)). |

### Seeding & Duplicate Merge Decisions

Run default-data seeding serially on the `ModelContext`'s isolation domain: query by fixed business key, keep existing records (never overwrite user edits), insert only when missing, and surface fetch/save errors.

- "Check, then insert" is idempotent locally under serial execution, **not** atomic across concurrent contexts or offline devices.
- Decide explicitly: whether user-deleted defaults should re-seed, how legacy random-ID records map to fixed keys (unmapped legacy rows coexist with new fixed-key rows after the first pass), and never merge user-created objects on display name alone.
- Diagnose duplicates by counting local records per business key (verify against CloudKit Console when needed, since local counts do not prove remote counts).
- Before implementing an automatic merge, settle survivor selection (deterministic across devices and repeated runs), user-edit conflict resolution, relationship re-pointing before deleting surplus rows, delete-rule side effects, and non-overlapping count aggregation. Never assume a signal proves "all devices finished syncing"; every merge/check must be safe to re-run.

*Caveat*: Local macOS 27 verification (`cloudKitDatabase: .none`, in-memory store) confirmed serial seeding idempotency and duplicate counting; real multi-device CloudKit sync, schema promotion, and automatic merge convergence were not runtime-verified.

## Fetch Shape, Counts & Detail Payload Splitting

Separate data fetching from row rendering: lazy containers (`List`, `LazyVStack`) do not restrict what a query fetches.

- **Counts only**: Use `ModelContext.fetchCount(_:)` when you only need a count. Note it does **not** live-update on store changes unless another mechanism (such as `@Query`) triggers a refresh.
- **Measure descriptors before splitting schemas**:
  - `FetchDescriptor.propertiesToFetch` fetches selected attributes and faults omitted attributes on later access (empty default fetches all) ([Apple: propertiesToFetch](https://developer.apple.com/documentation/swiftdata/fetchdescriptor/propertiestofetch)). Measure on the target SDK/store rather than assuming it never works (an unverified blog report claimed no column reduction, which does not override Apple's contract).
  - `FetchDescriptor.relationshipKeyPathsForPrefetching` prefetches relationships rows genuinely read; exclude detail-only payloads from list prefetches ([Apple: relationship prefetching](https://developer.apple.com/documentation/swiftdata/fetchdescriptor/relationshipkeypathsforprefetching)).
  - `@Attribute(.externalStorage)` moves binary data to adjacent storage but does not guarantee on-demand loading or memory bounds; measure separately from schema splitting ([Apple: externalStorage](https://developer.apple.com/documentation/swiftdata/schema/attribute/option/externalstorage)).
- **Split heavy detail payloads when measured cost justifies it**: Keep list fields on a lean parent model and move heavy bodies to an optional related model with an explicit inverse and ownership-matched delete rule (`.cascade` only for single-owner payloads; handle detached replacements explicitly, and keep detail views tolerant of `nil` during partial CloudKit sync).

```swift
import SwiftData

@Model
final class Note {
    var title: String = ""
    @Relationship(deleteRule: .cascade, inverse: \NoteBody.note)
    var detail: NoteBody?

    init(title: String) { self.title = title }
}

@Model
final class NoteBody {
    var text: String = ""
    var note: Note?

    init(text: String) { self.text = text }
}

@MainActor
func insertNote(title: String, text: String, in context: ModelContext) throws -> Note {
    let note = Note(title: title)
    let detail = NoteBody(text: text)
    context.insert(note)
    context.insert(detail)
    note.detail = detail
    detail.note = note
    try context.save() // Commits ALL pending changes in `context`; let caller own recovery.
    return note
}
```

If lists need a preview snippet, either fetch a small related value or maintain a single-source-of-truth invalidation policy for a summary attribute. For shipped stores, prove migration preserves existing content before removing fields.

*Caveat*: Model split verified locally on macOS 27.0.1 SQLite (`cloudKitDatabase: .none`); no iOS runtime, migration, CloudKit, or SQL/memory benchmark was executed.

## Failed Saves, Rollback Limits & Context Isolation

Neither `ModelContext.save()` nor `ModelContext.transaction(block:)` discards uncommitted changes when an error is thrown ([Apple: save()](https://developer.apple.com/documentation/swiftdata/modelcontext/save()), [Apple: transaction(block:)](https://developer.apple.com/documentation/swiftdata/modelcontext/transaction(block:))).

- **Lingering dirty state**: A thrown error inside `transaction(block:)` or a `save()` validation failure (`NSCocoaErrorDomain Code=1580` from `@Relationship(minimumModelCount: 1)`) leaves `context.hasChanges == true`.
- **Shared-context blast radius**: `ModelContainer.mainContext` has `autosaveEnabled == true` by default ([Apple: autosaveEnabled](https://developer.apple.com/documentation/swiftdata/modelcontext/autosaveenabled)). Unreverted failed edits or deletes left in a shared context either break subsequent unrelated saves or silently commit once a transient store error clears.
- **Per-context `DefaultStore` poisoning (empirically observed on macOS 27.2)**: After a real `DefaultStore` validation error (`Code=1580`, both in-memory and SQLite), calling `processPendingChanges()` + `rollback()` reset `hasChanges` to `false`, **yet every later unrelated `save()` on that same `ModelContext` kept throwing the same `Code=1580` error**. A fresh `ModelContext(container)` saved cleanly.

### Preferred Pattern: Short-Lived Isolated Write Context

For multi-step writes, imports, or mutations that can violate store constraints, use a dedicated `ModelContext(container)` with `autosaveEnabled = false` (e.g., in a `@ModelActor` or write helper). If `save()` throws, discard the context instead of trying to repair it.

```swift
func persistNote(title: String, in container: ModelContainer) throws {
    let writeContext = ModelContext(container)
    writeContext.autosaveEnabled = false
    writeContext.insert(JournalNote(title: title))
    try writeContext.save()
}
```

### Guards When Using `rollback()` on Pre-Save / Draft Contexts

`ModelContext.rollback()` discards **all** pending inserts/deletes, restores committed state, and clears the undo stack ([Apple: rollback()](https://developer.apple.com/documentation/swiftdata/modelcontext/rollback())). Never call it on a shared context holding unrelated drafts. When rolling back pre-save validation errors or draft cancellations on a single-write context:

1. **Coalesce first**: Call `context.processPendingChanges()` immediately before `context.rollback()` ([Apple: processPendingChanges()](https://developer.apple.com/documentation/swiftdata/modelcontext/processpendingchanges())). Treat this as a low-cost defensive guard (not a substitute for context isolation on complex graph deletes or real `DefaultStore` save failures; Apple Forums also report crashes rolling back deleted parents with child relationships unless children are deleted first or a separate context is used).
2. **Never re-insert an already-managed model (`model.modelContext != nil`)**: Re-calling `context.insert(model)` ([Apple: insert(_:)](https://developer.apple.com/documentation/swiftdata/modelcontext/insert(_:))) before `rollback()` detaches the in-memory instance (`model.modelContext == nil`), leaves its mutated properties dirty in memory while refetches return a different instance with committed values, and silently drops future saves on the held reference.

```swift
extension ModelContext {
    func insertIfUnregistered<Model: PersistentModel>(_ models: [Model]) {
        for model in models where model.modelContext == nil {
            insert(model)
        }
    }

    func saveOrRollback(beforeSave: () throws -> Void = {}) throws {
        do {
            try beforeSave()
            try save()
        } catch {
            processPendingChanges()
            rollback()
            throw error
        }
    }
}
```

### Testing Save Failures in Parallel Swift Testing

- Never toggle a shared `static var` failure flag; bind a `#if DEBUG` `@TaskLocal` flag with `withValue(true)` per test.
- Pre-save injected failures only test app-side recovery and UI retry behavior; also add at least one test triggering a real store `save()` error (e.g., `minimumModelCount`) against a fresh `ModelContainer` to verify subsequent unrelated writes succeed.

*Caveat*: Probes executed on macOS 27.2 (Xcode 27.2, `cloudKitDatabase: .none`); iOS runtimes, SwiftUI `@Query` live refresh after rollback, CloudKit stores, and custom `DataStore`s were not executed locally.

## Core Data & Swift 6 Concurrency

Core Data's thread-confinement rules remain unchanged under Swift Concurrency:

- **Never pass `NSManagedObject` across actors/threads**, and **never** silence warnings with `@unchecked Sendable` on `NSManagedObject`.
- **Transfer `NSManagedObjectID`** (which is `Sendable`) or copy fields into an immutable `Sendable` Data Access Object (DAO) struct while inside the context's queue.
- **Always use `context.perform { ... }`** (`async rethrows`) for background contexts, and bridge `loadPersistentStores(completionHandler:)` once via `withCheckedThrowingContinuation`.

### Default `@MainActor` Isolation vs Generated Subclasses

When a target uses Swift 6 default `@MainActor` isolation, Xcode's auto-generated `NSManagedObject` subclasses inherit `@MainActor`, conflicting with `NSManagedObject`'s `nonisolated` overrides. Switch entity Codegen to **Manual/None**, generate the class files, and declare them `nonisolated`:

```swift
nonisolated class Article: NSManagedObject {
    @NSManaged public var title: String?
    @NSManaged public var timestamp: Date?
}
```

### Isolation-Enforced `CoreDataStore` Pattern

Prefer a lightweight store wrapper over custom `SerialExecutor` actors (custom `NSManagedObjectContextExecutor` adds hidden complexity and forces async hops even for main-thread work). Ensure `loadPersistentStores()` completes before callers execute fetches.

```swift
extension NSPersistentContainer {
    func loadPersistentStores() async throws {
        try await withCheckedThrowingContinuation { continuation in
            loadPersistentStores { _, error in
                if let error { continuation.resume(throwing: error) }
                else { continuation.resume(returning: ()) }
            }
        }
    }
}

nonisolated struct CoreDataStore {
    let persistentContainer: NSPersistentContainer

    @MainActor
    func perform<T>(_ block: (NSManagedObjectContext) throws -> T) rethrows -> T {
        try block(persistentContainer.viewContext)
    }

    @concurrent
    func performInBackground<T: Sendable>(
        _ block: @escaping @Sendable (NSManagedObjectContext) throws -> T
    ) async rethrows -> T {
        let context = persistentContainer.newBackgroundContext()
        return try await context.perform { try block(context) }
    }
}
```

- Set `persistentContainer.viewContext.automaticallyMergesChangesFromParent = true`.
- Use `NSBatchDeleteRequest` / `NSBatchUpdateRequest` inside `performInBackground` for large mutations (remember batch operations bypass in-memory contexts and require merging remote/batch changes if objects are loaded).
- **Debugging**: Pass launch argument `-com.apple.CoreData.ConcurrencyDebug 1` (crashes immediately on queue violations) and run with Thread Sanitizer (TSan).

## Sources

- [Avoiding Duplicate Data When SwiftData Syncs Across Devices](https://thorsten-stark.de/posts/2026-08-06-Avoiding-Duplicate-Data-With-SwiftData-iCloud-Sync-Part-2/)
- [SwiftData Optimization Starts with Modeling](https://fatbobman.com/en/posts/swiftdata-optimization-starts-with-modeling/)
- [SwiftData Rollback After a Failed Save](https://roland.leth.ro/blog/tech/swiftdata-rollback-after-a-failed-save)
- [Fatbobman's Swift Weekly #161](https://fatbobman.com/en/weekly/issue-161/)
- [Core Data Best Practices](https://github.com/avanderlee/CoreDataBestPractices)
