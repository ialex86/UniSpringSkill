# Background computations

Frame time is for drawing and for what Unity can only do on the main thread. Everything
else is worked out in the background, through UniSpring's one mechanism
(`UniSpring.Background`; the package's `Documentation~/background.md` is the API
reference). The rule is not tied to a subsystem: it holds for all code under `<Src>`.

## 1. When it applies

Logic goes to the background when at least one is true:

* it runs every frame or on a timer and walks a collection (its cost grows with the
  number of objects);
* one call of it costs noticeable time: a search, a sort, a walk over a graph or a grid, a
  choice among many candidates, preparing or converting data, generation;
* its result does not have to be there in the same frame.

Only what cannot leave stays on the main thread: Unity API calls that need it, reactions
to input, events that must take effect in the same frame. Keep those cheap and name them
in the module's README.

Background is the starting design, the main thread is the exception to justify. Don't put
the move off "until we measure" or "if it becomes a problem".

## 2. The forms

| Need | Form | Layer |
| --- | --- | --- |
| A regular computation | `[Background]` + `IBackground<TInput, TOutput>` | `Service` (pure data) or `Integration` (a component) |
| The same work for every element | `[Background(Chunk = N)]` + `IBackgroundEach<TInput, TOutput, TWorker>` | `Service` |
| Several passes inside one compute | `IBackgroundParallel.For` from `Compute` | `Service` |
| Flat native arrays, Burst | `[Background]` + `IBackgroundJob` | `Integration` |
| Work done once in a while | `[Async]` on a bean method returning `Pending<T>` | `Service` |
| One-off Unity jobs | `IBackgroundRegistry.Once(jobs, done)` | `Integration` |

```csharp
[Background(Every = 0.25f)]
internal sealed class LampReach : AutowiredMonoBehaviour, IBackground<LampInput, LampOutput>
{
    public bool Gather(LampInput input)   { /* main thread: the scene -> input */ }
    public void Compute(LampInput input, LampOutput output) { /* a pool thread */ }
    public void Apply(LampOutput output)  { /* main thread, a later frame */ }
}
```

The class holds no code of the mechanism: no registration, no "is the last round done",
no threads, no failure bookkeeping. An application bean is found by the container; an
`AutowiredMonoBehaviour` joins when it is injected and leaves when it is destroyed; a
plain object or a Scene bean is added through `IBackgroundRegistry.Add` and removed by
disposing the result.

## 3. How to build one

* **Gather is the only reader of the world.** It copies what the round needs — positions,
  the camera, whose turn it is — into the input. Returning `false` means "nothing to do
  now".
* **Compute is a pure function of its buffers.** It reads the input and immutable data
  (tables, the baked world) and writes the output. No Unity API, no live objects, no
  static mutable state, no shared buffers. Every thread has its own scratch and its own
  `Random` (the `TWorker` of `IBackgroundEach`, or an array indexed by the `worker`
  argument of `IBackgroundParallel.For`, sized by `IBackgroundParallel.Slots`).
* **Apply decides.** A round may take several frames, and the object lived on meanwhile.
  Apply checks every result against the present — the object is still there, it is still
  in the state the result was worked out for, the main thread has not changed the fields
  the result writes (a version counter or a snapshot of those fields taken in Gather) —
  and drops what is stale, so the next round does it again. Shared structures are changed
  only here.
* **Split "work out" from "do".** Compute returns results and intents (what to change in
  shared structures); Apply validates the intents against the present state and carries
  them out or drops them.
* **While a round is in flight the object goes on with the last result.** When the result
  has run out and no new one has come, it rests in a safe state; it does not act blind.
  `IBackgroundRounds.SinceApplied(this)` tells how late the pool is, for a cheap
  fallback on the main thread.
* **Size the output on the main thread.** In `IBackgroundEach` that is `Count(input,
  output)`: threads write elements side by side and cannot grow a buffer.
* **Buffers are reused.** No allocation per round: clear and refill lists, keep arrays,
  keep delegates in fields (a lambda written at the call allocates every time). Without
  `KeepOutput = true` the output given to Apply is the next round's as soon as Apply
  returns; a renderer that draws the last result every frame sets `KeepOutput`.
* **Free native memory in `OnReleased`, not in `OnDestroy`.** A component leaves the
  scheduler at the first step after Unity destroyed it, and a round may still be in
  flight inside `OnDestroy`. Implement `IBackgroundReleased`: `OnReleased()` is called on
  the main thread when no work of the computation runs any more (also when the container
  stops) — dispose `NativeArray`s and return pooled buffers there. A bean does the same
  instead of freeing in `ILifecycle.Stop`.
* **A world that went away:** `IBackgroundRounds.Discard(this)` so the round in flight is
  not applied; a long Compute checks `IsCancelled(this)` between steps.
* **Failures are the mechanism's.** Don't wrap Gather or Compute in try/catch to keep the
  computation alive: by default a failed round is dropped, reported through `GameLog` (at
  most once in the report period) and the next round runs. `OnFailure = Stop` with
  `IBackgroundStopped` is for a computation that must hand over to a fallback.
* **A removed computation is released later, not at once.** Removing never waits on the
  main thread; `OnReleased` comes when its last round has ended. A `Pending<T>` whose work
  never ran because the game was quitting is `IsCancelled` — not an error.
* **`[Async]` is for one-off work** — a structure built ahead, a file parsed, a warm-up.
  It allocates and goes through a proxy: never call it every frame. Calls are advised only
  through the bean's interface; after adding one, regenerate the IL2CPP proxies.

## 4. Forbidden in new code

* `Task.Run`, `Task.Factory.StartNew`, `Parallel.For/ForEach/Invoke`, `new Thread`,
  `ThreadPool` — every computation runs on UniSpring's pool, sized by one settings object.
  The gate reports them as `THREAD:` (a file that really needs a thread of its own — a
  socket reader — is listed in `background.allow` of `unispring-skill.json`).
* An `ITickable` / `Update` / `LateUpdate` / `FixedUpdate` that walks a collection and
  works something out for every element.
* Searching, sorting, walking graphs and grids, choosing among many candidates on the main
  thread.
* Waiting for background work on the main thread (`Wait`, `Result`, `Complete` in a
  frame).
* A "no background" branch in the computation (`RunNow`, "sort here when there is no
  mechanism"): inline mode and the test harness are that branch.

## 5. Settings

One `BackgroundSettings` object (`Resources/UniSpring/Background.json`, optional) sets the
threads of the pool, their priority, inline mode, Unity's job workers, the frame budget
(`frameBudgetMs`: gathers, applies and `[Async]` callbacks; `High` computations are outside
it, so keep `High` rare) and per-computation overrides (`every`, `priority`, `enabled`). The game's
settings screen changes it through `IBackgroundSettings`. Don't hard-code a thread count
in a module, and don't read the core count yourself.

## 6. Tests

`BackgroundTestHarness` (`UniSpring.Background.Testing`, referenced by the module's test
assembly) runs computations without a container or a player loop:

```csharp
using (var harness = new BackgroundTestHarness())
{
    var minds = new DriverMinds(brain, roads, scene);
    harness.Add(minds);
    harness.Pump();            // inline: gather, compute and apply in one frame
    harness.Delay = 2;         // a round lands two frames late: test the staleness check
    harness.Hold = true;       // the pool never answers: test the fallback
}
```

Every computation has tests for: a round applied; a stale result dropped (change the
object between two pumps with `Delay`); the behaviour while the pool is late (`Hold`).
Compute itself is a plain method over buffers — test its rules directly too.

## 7. Measuring

* The main-thread cost of a computation does not grow with the number of objects, apart
  from applying results; 0 bytes allocated per frame.
* Measure on real data under real load. A test double with cheap queries gives numbers
  that are too low and is not a measurement.
* `IBackgroundStats` and the profiler markers (`Background.Gather|Compute|Apply <Name>`)
  give gather, compute and apply times and the latency of a round in frames.
* Write the numbers into the module's README, marked "bench" or "game".
