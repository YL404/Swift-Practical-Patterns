# Instruments Trace Recording & Analysis Workflow

**Use when**: Recording a new Xcode Instruments `.trace` session, analyzing an existing `.trace` file for hangs/hitches/SwiftUI invalidation storms, or scoping trace diagnostics to a log message or `os_signpost` interval.
**Skip if**: You are doing static code-level optimization without a trace ([performance-and-profiling.md](performance-and-profiling.md)) or measuring Xcode compile/build times ([previews-and-xcode-workflows.md](previews-and-xcode-workflows.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs (`xctrace triage` / `toc` / `show` ship in Xcode 27.2+).

> Bundled helper scripts live in this skill's `scripts/` directory (`scripts/record_trace.py` and `scripts/analyze_trace.py`) and require only Python 3 stdlib plus `/usr/bin/xctrace`.

## Recording a New Trace (`scripts/record_trace.py`)

### Privacy & Consent

- Prefer `--attach` or `--launch` to scope collection to the target app.
- Never run `--all-processes` without first explaining system-wide capture scope to the user and obtaining explicit approval; then pass `--allow-system-wide-recording`.
- `--env KEY=VALUE` values are redacted in wrapper logs, but avoid passing secrets via CLI arguments because local process-inspection tools can still read process arguments.

### Step 1: Discover Devices & Pick the Right Template

Always check connected targets first:

```bash
python3 "${SKILL_DIR}/scripts/record_trace.py" --list-devices
python3 "${SKILL_DIR}/scripts/record_trace.py" --list-templates
```

> **Hard Rule**: The **`SwiftUI`** template only populates the SwiftUI lane on a **real device** (physical iOS/iPadOS device or the host Mac). On an **iOS/iPadOS/watchOS/tvOS Simulator**, the SwiftUI lane comes back empty—always switch to `--template "Time Profiler"` when the target UDID is under `simulators` (yields Time Profiler + Hangs; `hitches` and `swiftui` report `available: false`).

| Target `kind` from `--list-devices` | Template | Notes |
|---|---|---|
| `devices` (physical iOS/iPadOS or host Mac) | `SwiftUI` (default) | Populates all 5 lanes |
| `simulators` | `Time Profiler` | Pass **bundle ID** to `--launch`, not DerivedData `.app` path |
| `devices offline` | *(blocked)* | Ask user to connect/unlock/trust device first |

- **Lowering Time Profiler Hangs threshold (default 250 ms → 33 ms)**: `record_trace.py` does not forward custom recording options, so invoke `xctrace` directly:

```bash
xcrun xctrace record --template "Time Profiler" --show-recording-options \
  | sed 's/"hangsThreshold" : 250/"hangsThreshold" : 33/' > options.json
xcrun xctrace record --no-prompt --template "Time Profiler" \
  --recording-options options.json --device "<UDID>" --time-limit 60s \
  --output ~/Desktop/hangs.trace --launch -- com.example.MyApp
```

### Step 2: Capture Session

- **Attach (interactive, Ctrl+C to stop)**:
  ```bash
  python3 "${SKILL_DIR}/scripts/record_trace.py" --device "<name|udid>" --attach "<DisplayName>" --output ~/Desktop/session.trace
  ```
- **Launch from first frame** (cold-start hitches; use bundle ID on Simulator because DerivedData `.app` paths can launch headless behind the home screen):
  ```bash
  python3 "${SKILL_DIR}/scripts/record_trace.py" --device "<UDID>" --launch "/path/to/App.app" --output ~/Desktop/launch.trace
  ```
- **Agent-driven background recording (stop-file)**: Start in background with `--stop-file /tmp/stop-trace`, let the user exercise the app, then run `touch /tmp/stop-trace` (polls every 0.5 s, sends SIGINT, waits up to 60 s to finalize). Or pass `--time-limit 30s`.
- **Common failure modes**: Output path already exists (script refuses to overwrite); app not running for `--attach`; **`Cannot find process matching name`** (`--attach` matches Instruments' displayed app name, e.g. `Trails`, not necessarily the executable/scheme name; on Simulator if PID fails, try the display name); untrusted developer profile on physical iOS devices.

## Analyzing an Existing `.trace` File

A SwiftUI source file is optional—if provided, cite exact lines; otherwise use the view names and hot symbols from the trace to direct the search.

### Choosing Between `xctrace` (Xcode 27.2+) and `analyze_trace.py`

Check `xctrace help` for `triage`, `toc`, and `show` (shipped in Xcode 27.2). Export Apple's official `xctrace` guidance via `xcrun mcpbridge run-agent skills export --output-dir /tmp/xcode-skills`.

| Question | Tool |
|---|---|
| Which hangs happened and what was the main thread doing? | `xctrace triage` → `xctrace show` (if available; else `analyze_trace.py`) |
| Animation hitches, SwiftUI updates, cause graph, log/signpost windows | `scripts/analyze_trace.py` |

### Hang Triage with `xctrace` (Xcode 27.2+)

```bash
# 1. List hangs longest-first with main-thread summary
xcrun xctrace triage <trace> --style hangs --format markdown
# 2. Confirm recorded tracks/schemas (before treating "N/A" as absent)
xcrun xctrace toc <trace>
# 3. Drill into one hang (integer ns times; write large call trees to a file)
xcrun xctrace show <trace> \
  --track "MyApp (<pid>)/Main Thread (<thread-id>)" --calltree Profile \
  --time-start <start>ns --duration <duration>ns \
  --include-source-info --format markdown
```

- **Triage duration tiers**: Potential Interaction Delay (>33 ms), Brief Unresponsiveness (>100 ms), Microhang (>250 ms), Hang (>500 ms), Severe Hang (>2 s). Do not compare directly with `analyze_trace.py`'s `severity_buckets` (`lt_250ms`, `250ms_1s`, `gt_1s`).
- **Busy vs blocked hangs**: High main-thread CPU → inspect Time Profiler call tree. Low main-thread CPU → blocked hang; record short sessions with `--template "System Trace" --instrument Hangs` for System Call Trace.
- **Overloaded-host caveat**: Low CPU can also occur when a Simulator main thread cannot get scheduled on a heavily loaded Mac. Re-record on a quiet Mac or physical device before blaming app code (applies to `main_running_coverage_pct` too).

### Four Modes of `scripts/analyze_trace.py`

Handles multi-run traces via `--list-runs` and `--run N` (single-run traces omit `--run`).

1. **Discover log timestamps (`--list-logs`)** — AND-combined filters (`--log-subsystem`, `--log-category`, `--log-type`, `--log-message-contains`, `--log-limit`, `--window`):
   ```bash
   python3 "${SKILL_DIR}/scripts/analyze_trace.py" --trace <path> --list-logs \
     --log-message-contains "loaded feed" --log-limit 5
   ```
2. **Discover `os_signpost` intervals (`--list-signposts`)** — paired `begin`/`end` intervals (`start_ms`, `end_ms`, `duration_ms`) plus single-point `events`:
   ```bash
   python3 "${SKILL_DIR}/scripts/analyze_trace.py" --trace <path> --list-signposts \
     --signpost-name-contains "ImageDecode"
   ```
3. **Full five-lane analysis** (Time Profiler, Hangs, Animation Hitches, SwiftUI updates, SwiftUI cause graph + correlations) — scope with `--window START_MS:END_MS` built from log/signpost discovery when the user asks for "after/before/between/during X":
   ```bash
   python3 "${SKILL_DIR}/scripts/analyze_trace.py" --trace <path> \
     --top 10 --top-hitches 5 [--window START_MS:END_MS] --json-only
   ```
   (Use `--markdown-only` for a chat digest, or `--output <prefix>` to write `<prefix>.json` and `<prefix>.md`.)
4. **Cause-graph fan-in (`--fanin-for`)** — ranked sources repeatedly invalidating a hot view:
   ```bash
   python3 "${SKILL_DIR}/scripts/analyze_trace.py" --trace <path> \
     --fanin-for "TextStyleModifier" [--window START_MS:END_MS] --top 10
   ```

## Interpreting Results & Routing Fixes

### Main-Thread Running Coverage (`main_running_coverage_pct`)

Time Profiler samples roughly every 1 ms; coverage measures observed main-thread running samples vs window duration:

- **< 25% (Blocked)**: Main thread waited on I/O, locks, sync XPC, `Task.sleep`, or an actor. `hot_symbols` show the code *initiating* the block (for system frames like `__open`/`pthread*`, look one frame up in user code for `Data(contentsOf:)`, `FileHandle`, `JSONDecoder`, etc.). Fix: move off-main (`@concurrent` / background task).
- **≥ 75% (CPU-bound)**: `hot_symbols` directly name the expensive computation. Fix: hoist work out of `body`, cache derived values, debounce `onChange`.
- **25–75% (Mixed)**: Interleaved computation and blocking I/O.

### High-Severity SwiftUI Events & Cause-Graph Signatures

| Signal | Likely Cause | Fix Reference |
|---|---|---|
| High-severity `onChange`, `Gesture`, `Action Callback` (>~16 ms) | Heavy main-thread handler | [performance-and-profiling.md](performance-and-profiling.md), [state-and-observation.md](state-and-observation.md) |
| High-severity `Update` / `Creation` | Expensive `body` or `init` | [environment-and-view-structure.md](environment-and-view-structure.md), [performance-and-profiling.md](performance-and-profiling.md) |
| High-severity `Layout` | `GeometryReader` / layout churn | [layout-geometry-and-margins.md](layout-geometry-and-margins.md) |
| Cause: `UserDefaultObserver.Target.GraphAttribute.send()` | `@AppStorage` / `UserDefaults` feedback storm fanning out | Read key once high up or wrap in `@Observable` ([state-and-observation.md](state-and-observation.md), [performance-and-profiling.md](performance-and-profiling.md)) |
| Cause: `EnvironmentWriter: …` (thousands of edges) | Over-broad modifier (e.g., `.hoverEffect`, custom env key) re-installed every pass | Narrow modifier scope ([environment-and-view-structure.md](environment-and-view-structure.md)) |
| Cause: `View Creation / Reuse` (#1 source) | Unstable `ForEach` IDs, `AnyView`, or conditional branch swaps | [lists-scroll-and-drag.md](lists-scroll-and-drag.md), [environment-and-view-structure.md](environment-and-view-structure.md) |

### Prioritization & Response Structure

Prioritize findings in this order:
1. Hangs with `main_running_coverage_pct < 25%` (blocking I/O on main—highest ROI).
2. Hangs with `main_running_coverage_pct ≥ 75%` (CPU-bound main thread).
3. `swiftui-causes.top_sources` with > ~1k edges (structural invalidation storms; one fix collapses many hot views).
4. `hitches` with `narrative == "Potentially expensive app update(s)"` and overlapping `swiftui_overlapping_updates`.
5. `swiftui.high_severity_events` (> ~16 ms); run `--fanin-for` on repeating views.
6. `swiftui.top_offenders` by total body time.

Report results in three parts: (1) one-line summary (hang count/worst ms, hitch count, high-severity SwiftUI updates), (2) prioritized root-cause findings citing concrete trace evidence and reference patterns, and (3) numbered, file-specific edit plan (do **not** modify source files unless the user asked for edits).

## Sources

- Bundled `scripts/record_trace.py` and `scripts/analyze_trace.py` workflows (`xctrace` / Xcode 27.2+ Instruments trace pipeline).
