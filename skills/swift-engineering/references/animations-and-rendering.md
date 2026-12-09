# Animations, Transitions, Rendering Groups, and Metal Shaders

**Use when**: Implementing SwiftUI animations, transitions, `@Animatable` shapes/modifiers, `CustomAnimation`, phase/keyframe sequences, `TimelineView`, geometry/compositing/drawing groups, blend-mode cutouts, glow outlines, or Metal shader effects.
**Skip if**: Diagnosing general SwiftUI render/body performance ([performance-and-profiling.md](performance-and-profiling.md)), scrolling transitions ([lists-scroll-and-drag.md](lists-scroll-and-drag.md)), or background refresh tasks ([apple-services-and-foundation.md](apple-services-and-foundation.md)).
**Baseline**: iOS 26+ / macOS 26+ / Swift 6+ unless noted; inspect deployment target and Xcode toolchain for iOS 27 / Xcode 27 APIs.

## Choosing What Controls Time

| Need | Mechanism | Notes |
|---|---|---|
| Event-driven state change | `withAnimation(_:completionCriteria:_:completion:)` | Prefer for taps, gestures, and completion-chained state transitions. |
| Value-bound subtree animation | `.animation(_:value:)` or scoped `.animation(_:) { $0... }` | Always bind `value:` (never deprecated `.animation(_:)`). |
| Custom reusable progress curve | [`Animation.timingCurve(_:duration:)`](https://developer.apple.com/documentation/swiftui/animation/timingcurve(_:duration:)) with `UnitCurve` | Prefer over `CustomAnimation` when a fixed-duration curve suffices. |
| Custom interpolation / velocity / merging | [`CustomAnimation`](https://developer.apple.com/documentation/swiftui/customanimation) | Must be strictly `Sendable` and `nonisolated`; return `nil` on completion. |
| Temporary sequence of discrete states | Triggered [`phaseAnimator(_:trigger:content:animation:)`](https://developer.apple.com/documentation/swiftui/phaseanimator/init(_:trigger:content:animation:)) | Keep lasting state separate; one trigger change runs the full sequence. |
| Independent parallel property timelines | `keyframeAnimator(initialValue:trigger:content:keyframes:)` | Parallel `KeyframeTrack`s; query values offline with `KeyframeTimeline`. |
| Content computed from scheduled dates | [`TimelineView`](https://developer.apple.com/documentation/swiftui/timelineview) | Derive output from `context.date`; never count callbacks or fixed deltas. |

## Implicit, Explicit, and Transaction Rules

- **Placement & scoping**: Place `.animation(_:value:)` *after* the modifiers it animates, or isolate specific modifiers with scoped `.animation(.spring) { $0.frame(...) }`. Never attach a broad `.animation` at a root container when only a leaf subview changes.
- **Precedence**: Implicit animations override explicit `withAnimation` (later in the view tree wins).
- **Disabling animations**: Use `.transaction { $0.animation = nil }` or `.transaction { $0.disablesAnimations = true }` (blocks child overrides) instead of zero-duration hacks.
- **Custom transaction metadata**: Pass origin/context metadata down the render tree via `TransactionKey` so child `.transaction` blocks can pick curves dynamically (e.g., server updates vs user taps).
- **Chaining & completion handlers**: Chain sequential state transitions with `withAnimation`'s `completion:` closure—never manual `DispatchQueue.main.asyncAfter` delays. For repeating value-driven completions, attach `transaction.addAnimationCompletion` inside `.transaction(value:)` (omitting `value:` fires the completion only once).
- **Spring duration vs completion criteria**: A spring's [`duration`](https://developer.apple.com/documentation/swiftui/animation/spring(duration:bounce:blendduration:)) is perceptual pace, not a settling deadline. In [`withAnimation(_:completionCriteria:_:completion:)`](https://developer.apple.com/documentation/swiftui/withanimation(_:completioncriteria:_:completion:)), [`.logicallyComplete`](https://developer.apple.com/documentation/swiftui/animationcompletioncriteria/logicallycomplete) (default) fires before a bouncy tail settles; choose [`.removed`](https://developer.apple.com/documentation/swiftui/animationcompletioncriteria/removed) when downstream work requires the animation—and any merged follow-up animations on those properties—to finish completely.
- **Hot paths & transforms**: Prefer GPU transforms (`scaleEffect`, `offset`, `rotationEffect`) over layout mutations (`frame`, `padding`). In scroll or geometry handlers, gate `withAnimation` behind a threshold change rather than animating every frame (or use `visualEffect` / `scrollTransition`—see [performance-and-profiling.md](performance-and-profiling.md)).

## Transitions and Identity

- **Animation context must wrap the conditional**: Placing `.animation` *inside* an `if` branch causes removal transitions to be ignored because the modifier disappears with the view. Drive transitions via `withAnimation` or an outer `.animation(_:value:)`.
- **Identity drives transitions vs property animation**: Structural branches (`if`/`else`) and `.id(_:)` swaps change view identity and trigger transitions; mutating modifier arguments on a persistent view triggers property animation.
- **Custom transitions**: Conform to the `Transition` protocol (`body(content:phase:)`, checking `phase.isIdentity`) rather than legacy `AnyTransition.modifier`. Use `.asymmetric(insertion:removal:)` when entry and exit should differ.

## `@Animatable` Macro and Manual `animatableData`

- **Default on iOS 26+**: Annotate custom `Shape` or `Animatable` types with `@Animatable` to synthesize `animatableData` automatically, and mark non-interpolated properties (booleans, integers, IDs, directions) with `@AnimatableIgnored`.
- **`ViewModifier` conformance**: Conform directly to `Animatable` (with `@Animatable` on iOS 26+); do not use `AnimatableModifier` (deprecated / soft-deprecated in SDK 27).
- **Manual `animatableData`**: Write `animatableData` explicitly only when the setter needs logic the macro cannot generate (clamping, modulo wrapping, derived values). Use `AnimatableValues` on iOS 26+ (or nested `AnimatablePair` on pre-iOS 26 targets).

```swift
@Animatable
struct Wedge: Shape {
    var startAngle: Angle
    var endAngle: Angle
    @AnimatableIgnored var drawClockwise: Bool

    func path(in rect: CGRect) -> Path { /* ... */ }
}

// Manual animatableData when clamping or normalization is required (iOS 26+):
struct WaveShape: Shape {
    var amplitude: CGFloat
    var phase: CGFloat
    var maxAmplitude: CGFloat

    var animatableData: AnimatableValues<CGFloat, CGFloat> {
        get { AnimatableValues(amplitude, phase) }
        set {
            amplitude = min(max(newValue.value.0, 0), maxAmplitude)
            phase = newValue.value.1.truncatingRemainder(dividingBy: 2 * .pi)
        }
    }

    func path(in rect: CGRect) -> Path { /* ... */ }
}
```

## `CustomAnimation` Contract and Platform Threading

Implement [`animate(value:time:context:)`](https://developer.apple.com/documentation/swiftui/customanimation/animate(value:time:context:)) to return the scaled delta vector for `time`, and return `nil` once finished so SwiftUI removes the animation (a permanently non-nil result never completes). Default [`velocity`](https://developer.apple.com/documentation/swiftui/customanimation/velocity(value:time:context:)) returns `nil` and default [`shouldMerge`](https://developer.apple.com/documentation/swiftui/customanimation/shouldmerge(previous:value:time:context:)) returns `false` (overlapping animations combine additively rather than replacing). Store per-run mutable state in [`AnimationContext.state`](https://developer.apple.com/documentation/swiftui/animationcontext), never in globals or view state.

```swift
struct PullbackAnimation: CustomAnimation {
    func animate<V: VectorArithmetic>(
        value: V,
        time: TimeInterval,
        context: inout AnimationContext<V>
    ) -> V? {
        let duration = 0.6
        guard time <= duration else { return nil }
        let t = max(0, time / duration)
        let progress = t * t * (t * (12 - 7 * t) - 4)
        return value.scaled(by: progress)
    }
}
```

### Thread Safety & macOS vs iOS Execution Differences

In SDK 27.2 (`SwiftUICore.swiftinterface`), `CustomAnimation` is `@preconcurrency Sendable` and `animate`, `velocity`, and `shouldMerge` are explicitly `nonisolated`:

- **Never assume `MainActor` inside `CustomAnimation` callbacks**: In Xcode 27.2 probes animating `opacity`/`offset`, macOS 27.2 ran 88/88 `animate` calls on the main thread, whereas iOS 27.2 ran 100/104 calls off the main thread on `com.apple.SwiftUI.AsyncRenderer`. A macOS-only test will miss unsynchronized mutable state or main-actor assumptions that fail on iOS/iPadOS.
- **Main-thread stalls behave differently by platform**: Per [WWDC23 10156](https://developer.apple.com/videos/play/wwdc2023/10156/), SwiftUI can animate built-in attributes off the main thread without re-running `body`, whereas custom `Animatable` conformances re-run `body` per frame. Empirical measurements show macOS updates SwiftUI layer values on the main thread (so main-thread blocks stall SwiftUI animations while AppKit/CA animations continue), whereas iOS/iPadOS evaluates built-in and `CustomAnimation` frames on `AsyncRenderer` (surviving main-thread stalls, though pausing SwiftUI's render thread still stalls them relative to UIKit/CA on the render server). Never rely on private Core Animation internals such as `CAPresentationModifier`.

## Phase Animations, Keyframes, and `TimelineView`

### Phase and Keyframe Rules

- **Keep lasting state separate from phases**: In `phaseAnimator(_:trigger:content:animation:)`, the first phase is the resting appearance; a single trigger change advances through all phases and returns to the first phase (note: Apple's modifier doc wording differs, but the [initializer contract](https://developer.apple.com/documentation/swiftui/phaseanimator/init(_:trigger:content:animation:)), [WWDC23 10157](https://developer.apple.com/videos/play/wwdc2023/10157/), and macOS 27 runtime probes confirm full-sequence playback per trigger change).
- **Animation closure targets destination phase**: The `animation:` closure selects the curve *into* the destination phase, including the return to the first phase. Use an incrementing counter (`saveEvent += 1`) rather than reassigning `true` to a `Bool`, and do not treat `phaseAnimator` as an event queue or durable completion signal.
- **Looping & Reduce Motion**: The untriggered `phaseAnimator` loops continuously; replace the animated branch with static content when [`accessibilityReduceMotion`](https://developer.apple.com/documentation/swiftui/environmentvalues/accessibilityreducemotion) is enabled or an alert is acknowledged (see [accessibility-and-hig.md](accessibility-and-hig.md)).
- **Keyframes**: Use `keyframeAnimator` with parallel `KeyframeTrack`s (`CubicKeyframe`, `LinearKeyframe`, `SpringKeyframe`, `MoveKeyframe`) when properties need independent timing; use `KeyframeTimeline` to sample values in unit tests.

### `TimelineView` Rules

[`TimelineView`](https://developer.apple.com/documentation/swiftui/timelineview) re-evaluates its closure on a schedule; it does not interpolate state changes on its own.

- **Choose the coarsest schedule**: [`.everyMinute`](https://developer.apple.com/documentation/swiftui/timelineschedule/everyminute) for minute clocks; [`.periodic(from:by:)`](https://developer.apple.com/documentation/swiftui/timelineschedule/periodic(from:by:)) for custom origins (past origin starts at latest boundary; future origin renders current date first); [`.animation(minimumInterval:paused:)`](https://developer.apple.com/documentation/swiftui/timelineschedule/animation(minimuminterval:paused:)) caps update rate without guaranteeing a frame rate.
- **Adapt to cadence**: The system can slow updates (`live < seconds < minutes`); inspect [`context.cadence`](https://developer.apple.com/documentation/swiftui/timelineview/context/cadence-swift.enum) and omit sub-second/second details when cadence drops.
- **Pause ≠ frozen clock**: Setting `paused: true` stops callbacks, not wall-clock time; track logical elapsed time separately if resumption must continue from the frozen position.
- **Scope & background limits**: Wrap only the smallest time-dependent subtree, keep the closure free of network/business side effects, and do not rely on `TimelineView` for iOS background execution ([UIKit background docs](https://developer.apple.com/documentation/uikit/extending-your-app-s-background-execution-time); see [apple-services-and-foundation.md](apple-services-and-foundation.md)).

## Geometry, Compositing, Drawing Groups, and Decorative Effects

| Modifier | What It Does | Placement & Constraints |
|---|---|---|
| [`geometryGroup()`](https://developer.apple.com/documentation/swiftui/view/geometrygroup()) | Resolves ancestor position/size animations at one boundary so inserted/removed/replaced descendants move together. | Place around the moving element, *inside* the ancestor modifier that changes placement/alignment. Not a rasterizer. |
| [`compositingGroup()`](https://developer.apple.com/documentation/swiftui/view/compositinggroup()) | Isolates rendering/blending into a compositing stage before outer effects apply. | Place *before* `.opacity(_:)` for unified fades (`content.compositingGroup().opacity(0.5)`), or around a destination + `.destinationOut` eraser. |
| [`drawingGroup(opaque:colorMode:)`](https://developer.apple.com/documentation/swiftui/view/drawinggroup(opaque:colormode:)) | Flattens SwiftUI-rendered graphics into an offscreen Metal texture. | UIKit/AppKit/CA-layer content (web views, media players, complex controls) renders as a placeholder. `opaque: true` is a precondition (all alpha == 1), not a background fill. Measure before adopting. |

### Blend Cutouts and Halo Outlines

- **`.destinationOut` cutouts**: The view carrying [`.blendMode(.destinationOut)`](https://developer.apple.com/documentation/swiftui/view/blendmode(_:)) erases previously drawn destination pixels using its alpha (hue is irrelevant; [`CGBlendMode.destinationOut`](https://developer.apple.com/documentation/coregraphics/cgblendmode/destinationout)). Group *only* the scrim/destination and the eraser inside `.compositingGroup()`, keeping revealed content outside in an outer `ZStack`. Transparency does not create a hit-testing hole—manage [`.allowsHitTesting(_:)`](https://developer.apple.com/documentation/swiftui/view/allowshittesting(_:)) explicitly and mark purely decorative overlays `.accessibilityHidden(true)`.
- **Multicolor glow outline**: Layer a wide blurred [`strokeBorder`](https://developer.apple.com/documentation/swiftui/insettableshape/strokeborder(_:linewidth:antialiased:)) (inner stroke; blur extends outside it without clipping) behind a sharp narrow `strokeBorder` sharing an `AngularGradient`, applied via `.overlay` so host text/controls stay sharp. Clip the host *before* adding the overlay (clipping after cuts off the halo) and reserve outer layout padding because overlays do not expand layout bounds. Mark `.allowsHitTesting(false)` and `.accessibilityHidden(true)`. Static glow doubles as a zero-timer Reduce Motion alternative.

```swift
struct GlowOutline<Outline: InsettableShape>: View {
    let shape: Outline

    var body: some View {
        let gradient = AngularGradient(
            colors: [.purple, .pink, .orange, .purple],
            center: .center
        )
        ZStack {
            shape.strokeBorder(gradient, lineWidth: 10).blur(radius: 8)
            shape.strokeBorder(gradient, lineWidth: 2)
        }
        .allowsHitTesting(false)
        .accessibilityHidden(true)
    }
}
```

## Metal Shader Effects

Prefer built-in gradients and modifiers before reaching for Metal. When custom GPU filters are needed, match the modifier to the `[[ stitchable ]]` MSL signature:

| Modifier | Stitchable MSL Signature | Key Contract |
|---|---|---|
| [`colorEffect`](https://developer.apple.com/documentation/swiftui/view/coloreffect(_:isenabled:)) | `half4 name(float2 position, half4 color, args...)` | Per-pixel color transform; `color` is premultiplied in destination color space. |
| [`distortionEffect`](https://developer.apple.com/documentation/swiftui/view/distortioneffect(_:maxsampleoffset:isenabled:)) | `float2 name(float2 position, args...)` | Returns source coordinate for destination pixel. |
| [`layerEffect`](https://developer.apple.com/documentation/swiftui/view/layereffect(_:maxsampleoffset:isenabled:)) | `half4 name(float2 position, SwiftUI::Layer layer, args...)` | Samples rasterized source layer (requires `<SwiftUI/SwiftUI_Metal.h>`). UIKit/AppKit-backed views may render as placeholders. |

- **Coordinate units**: `position` is in SwiftUI **points**, not physical pixels—do not multiply `proxy.size` by `displayScale` when normalizing UV coordinates inside [`visualEffect(_:)`](https://developer.apple.com/documentation/swiftui/view/visualeffect(_:)).
- **Premultiplied alpha**: Preserve source transparency (`return half4(tint.rgb * level, tint.a) * source.a;`); `.color(...)` uniforms arrive premultiplied ([`Shader.Argument.color(_:)`](https://developer.apple.com/documentation/swiftui/shader/argument/color(_:))).
- **`maxSampleOffset`**: Must cover maximum displacement on *each axis* across all pixels and parameter values (use `.zero` only if sampling never shifts). Does not reserve layout padding.
- **Dynamic lookup & bundles**: [`ShaderLibrary`](https://developer.apple.com/documentation/swiftui/shaderlibrary/subscript(dynamicmember:)-swift.type.subscript) resolves functions dynamically at runtime—Swift typechecking cannot detect misspelled function names or mismatched uniform lists. Use [`ShaderLibrary.bundle(_:)`](https://developer.apple.com/documentation/swiftui/shaderlibrary/bundle(_:)) when the `.metal` file is compiled into a package or framework bundle.
- **Animation & Reduce Motion**: Drive shader phase from `TimelineView` with a bounded periodic phase and provide a static fallback for Reduce Motion.

*Verification notes*: `CustomAnimation` threading probes and `phaseAnimator` full-sequence playback were verified on Xcode 27.1–27.2 / macOS 27 / iOS 27.2 Simulator; `compositingGroup` / `.destinationOut` / `GlowOutline` pixel bounds were verified via `ImageRenderer` on macOS 27; MSL compilation and dynamic `ShaderLibrary` behavior were verified via `swiftc`/`metal` (runtime GPU rendering and iOS physical-device stalls rely on Apple docs and linked source measurements).

## Sources

- https://nilcoalescing.com/blog/AnimationTimingInSwiftUI/
- https://nilcoalescing.com/blog/PhaseAnimationsInSwiftUI/
- https://nilcoalescing.com/blog/TimelineViewInSwiftUI/
- https://aleahim.com/blog/how-swiftui-animates/
- https://appleuiinsider.com/issues/how-an-animation-gets-to-the-screen/
- https://nilcoalescing.com/blog/GeometryCompositingAndDrawingGroupsInSwiftUI/
- https://nilcoalescing.com/blog/BlendModesInSwiftUI/
- https://livsycode.com/swiftui/an-apple-intelligence-style-glow-effect-in-swiftui/
- https://www.createwithswift.com/taking-first-steps-into-metal-shaders/
- https://www.createwithswift.com/custom-parameters-and-animation-with-metal-shaders/
