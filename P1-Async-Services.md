# NOTE-0001: P1 async services — design decisions and findings

**Status:** P1 COMPLETE as of 2026-08-17 (see closing section at the end)
**Supplements:** RFC-0001 §11 (P1), §2 (Pufferfish/Petal row)
**Rule:** RFC-0001 stays authoritative; this note records the concrete design
chosen for P1 and the evidence gathered, for eventual folding into RFC draft 2.

## The service execution model

`AsyncService<I, R>` (weft-api) + `AsyncServiceRunner` (weft-engine) implement
the service-side mirror of the graph layer's snapshot → compute → commit:

- **Snapshot:** the owner thread captures an immutable input at a safe point
  (tick end). Compute never touches live world state.
- **Coalescing single-flight:** `refresh()` never blocks beyond a CAS; at most
  one compute runs; mid-compute inputs replace the pending slot (latest wins).
  A slow service can never queue a backlog behind the tick.
- **Atomic publish:** consumers read the last completed result and accept one
  tick (or more, under load) of staleness — the same latency vanilla exhibits
  for most cross-chunk observation (RFC §5.2 argument, reused).
- **Failure isolation:** a throwing compute keeps the previous published
  result; failures are counted and surfaced, never propagated into the tick.

## First consumer: spawn-density scanning (shadow mode)

Vanilla's `NaturalSpawner.createState` walks every entity every tick on the
server thread. The service recomputes the same category counts off-thread and
diffs against vanilla's authoritative result every tick (`/weft services`).

Two rules that MUST be mirrored exactly (cross-checked against the decompiled
1.21.1 source after live parity data exposed a systematic undercount):

1. Classification is NeoForge's `entity.getClassification(true)` — mods can
   override how entities count toward caps. Not `getType().getCategory()`.
2. An entity only counts if its chunk resolves as a full chunk (vanilla's
   `ChunkGetter.query` gate).

### Evidence collected (single-player + a Create/AE2 instance)

- Parity: 100% clean ticks in steady state; every mismatch traced to the
  designed one-tick staleness (chunk-load churn; a 65k mass-spawn burst
  converged the next tick). Modded dimensions (ae2:spatial_storage) are
  covered automatically and hold 100%.
- Cost: capture ~30–200 µs/tick normally; compute ~20–90 µs off-thread;
  vanilla's own scan (timed via `NaturalSpawnerMixin` into the P0 report as
  `minecraft:natural_spawner/create_state`) measured at ~4.5% of an
  animal-farm tick — the prize for going authoritative.
- Scaling limit found: the tick-end capture is O(all entities including
  MISC); 65k dropped items pushed it to 16 ms. Hence the census below.

## Incremental census (authoritative-flip prerequisite)

`EntityCensus` (weft-engine) maintains the counts from entity add/remove/
chunk-crossing events — O(changes) per tick. Known hole: **persistence flips
(taming, name-tagging) fire no event**, so the census drifts. Mitigation:
`reconcile()` against a periodic full scan (default every 200 ticks) repairs
and *reports* drift (missing/stale/moved). The flip gate is sustained
near-zero drift in real play, surfaced live in `/weft services`.

## Hard-won correctness lessons (general Weft rules)

1. **Client thread intrusion:** in single player the client level ticks its
   block entities through the same `LevelChunk$BoundTickingBlockEntity` our
   mixin hooks. Any shared mutable hook state must be owner-thread-confined
   (the profiler crash: corrupted `ArrayDeque` after client-thread pushes).
   This generalizes: every future hook must assume it can be reached from
   non-server threads.
2. **Report text is a protocol:** chat consumers split on `\n` (`%n` leaks
   `\r` on Windows) and `§` is a formatting prefix — engine-produced text is
   bare-newline ASCII by contract, with a regression test.

## Open items toward the authoritative flip

- `LocalMobCapCalculator` construction touches `ChunkMap` (player-range
  queries): rebuild it on-thread from the census per-chunk counts (cheap:
  chunks-with-mobs, not entities), or snapshot player positions into the
  service input. Decide when flipping.
- `PotentialCalculator` (biome mob-spawn costs) is position-sensitive and only
  applies to rare entity types (e.g. soul-sand-valley skeletons); plan is a
  registry scan at startup for affected types, computed on-thread over that
  (usually tiny) subset.
- Second service target: async mob pathfinding — per-request rather than
  per-tick-refresh; validates the API shape against a harder workload.
  **Done — see below (2026-08-16).**

## Second consumer: async pathfinding (WS-2, commit e3c1274)

Per-request, not per-tick-refresh, so it got its own runtime instead of
`AsyncServiceRunner`: `PathService` (weft-services) — dedicated daemon
workers, **per-requester single-flight** (a newer submit for the same mob
supersedes a queued older one; superseded jobs are dropped without
delivery), and an **owner-post channel**: a computed result is never
delivered on a worker; it is posted as a `Message.Task` into the Weft
scheduler's global inbox and runs at the next tick's INGEST on the server
thread. Smoke-checked: computed off-thread, not applied before the
boundary, applied exactly once, owner thread only.

### Design decisions

- **Vanilla evaluator, Weft scheduling.** The adapter does not replace node
  evaluation: `PathNavigationAsyncMixin` wraps the `PathFinder.findPath`
  call inside `createPath(Set,...)` and runs *vanilla's own* per-mob
  `PathFinder` on a path worker, over the `PathNavigationRegion` vanilla
  already captured on the server thread. Modded `NodeEvaluator` overrides
  keep working; per-navigation instances + single-flight per mob id mean no
  instance is ever touched by two threads.
- **`AsyncPath` continuation.** The wrap returns a `Path` subclass
  immediately; while pending it delegates every read to the mob's previous
  path (chase repaths do not stutter) or a one-node stand-still stub;
  `fill()` (server thread, tick boundary) swaps in the result. `sameAs()`
  is identity — `moveTo` must adopt the new object or fills would go
  nowhere. A no-path result becomes an empty, immediately-done path:
  vanilla's own "null path" recovery behavior.
- **Accepted staleness:** the captured region reads live chunk sections; a
  block changed mid-compute can leave one stale node — self-corrects on the
  next repath (same call Pufferfish/Petal made). Known quirk: `/debug`
  profiling logs thread warnings from off-thread computes.
- **Engine-native pathfinder landed alongside** (`dev.weft.services.path`,
  pure Java, for P2 when the engine owns ticking): `GridPathfinder` (A*),
  `HierarchicalPathfinder` (coarse chunk-corridor A* + per-leg refinement +
  flat-grid fallback — the fallback bears the correctness burden, so probes
  can be cheap), `FlowField`/`FlowFieldCache` (one Dijkstra flood serves a
  horde). 20 unit tests.

### Evidence (JMH, 16-core)

- Hierarchical vs flat A*, 430-block path over 8%-obstructed ground:
  **480 µs vs 14.6 ms (30x)**.
- 300-mob horde to one target: shared flow field **10.0 ms vs 41.0 ms**
  per-mob A* (4.1x), recomputing the flood every call — cache reuse across
  ticks widens it.
- A* facts worth remembering: on open ground a *straight-line* query is
  A*'s best case (visits ≈ path length; the hierarchy cannot beat it — the
  wins are on diagonals, ties, and obstructions), and Manhattan is the
  exact heuristic for a 4-connected grid (euclidean under-estimates and
  explodes the tie band).

### Open toward acceptance

- In-game: 300-zombie stress world main-thread reduction + behavior sanity
  (goal flicker from optimistic `canReach()` while pending is the thing to
  watch). Ships off (`asyncPathfinding = false`) until then.
- Flow-field + hierarchical wiring into the adapter is deliberately NOT
  done: vanilla-evaluator parity first, engine-native compute at P2.

## P1 closed out (2026-08-17)

Everything the sections above left open is now resolved; recorded here so
this note is a finished story rather than a stale plan.

- **Spawn-density went authoritative by default** (`spawnDensityMode =
  AUTHORITATIVE`): the previous tick's off-thread result is handed to
  vanilla as a real `SpawnState`; any tick the result is not exactly one
  tick fresh falls back to vanilla's synchronous scan (fail-soft), and a
  verify tick every 200 runs vanilla anyway and diffs, so parity evidence
  keeps accumulating in production.
- **The graduation gate caught a real bug before ship** -- the founding
  lesson for P2's parity-suite-first discipline: the capture originally
  gated chunks on `getChunkNow` (chunk STATUS), but vanilla's scan gates on
  the completed **full-chunk future** (`getFullChunk`). On a freshly
  force-loaded world that over-counted 400 vs 115. The capture now queries
  through vanilla's own gate, quirks included.
- **WS-2 async pathfinding shipped ON** after its acceptance world: the
  300-zombie sealed-keep maze (every horde repath runs A* to its
  visited-node budget) measured **~50-59% entity-phase reduction** same-run
  A/B; the flat-world trend line stays ~0-6% (the earlier cross-run
  "-18.3% alone" reading was mostly run-to-run variance) and doubles as
  the "async costs nothing where it cannot help" watchdog.
- **P1 exit criterion met**: same-run end-to-end A/B on the stock benchmark
  world (2500 cap-countable passive mobs), full-tick MSPT:
  **25.35 -> 24.08 ms/tick (-5.0%), p95 31.5 -> 29.3 ms** with P1 services
  at shipping defaults vs all-off; 298/300 ticks served async. Honest
  framing: the win scales with how much of the tick the scan + pathfinding
  are; a real Create pack itemizes `create_state` at 12.3% of attributed
  cost.
- The engine-native pathfinder (hierarchical + flow fields) remains staged
  for P2, where the engine owns real ticking -- see
  [[P2 Regionized Ticking]].
