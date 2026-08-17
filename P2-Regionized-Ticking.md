# NOTE-0002: P2 regionized ticking — parity-first discipline and findings

**Status:** Open as of 2026-08-17 — parity suite green at E0; increments 1
(tick ownership, behind `regionizedTicking`, default OFF) and 2 (real
chunk→region topology, always-on bookkeeping) landed
**Supplements:** RFC-0001 §11 (P2), RFC-0005 (the equivalence definition —
authoritative for what the suite asserts), RFC-0004 §2.5 (the ordering
divergence the suite must eventually judge)

## The founding rule

P1's graduation gate caught a real correctness bug (the full-chunk-future
gate) because the gate existed **before** the change it judged. P2's changes
are strictly more dangerous — tick ownership is the most
correctness-sensitive change in the project — so the phase opened with the
measurement instrument, not the mixins:

1. **Vanilla-parity suite first** (`p2parity` gametest batch, hard gate).
2. **Then** increment 1, deliberately the degenerate case.
3. Every later increment ships off-by-default until the suite is green at
   its declared equivalence class (RFC-0005 §4: E0 bit-identical → E1
   order-canonical → E2 conservation).

## The suite in one paragraph

`WorldDigest` captures a semantic digest of an arena (entity fields with
hex-exact floats, canonicalized full BE NBT, per-chunk block hashes);
`ParityScenario` rebuilds a fixed machinery+mob arena identically per run
(hopper clocks, comparators, lamp, sticky piston + observer, clocked
dropper→chest, water channel pushing items into a hopper, chest-to-chest
hopper chain, four furnaces mid-smelt, falling gravel, ten penned seeded
named mobs). One test runs it three times on the same server: vanilla,
**vanilla again** — the control: digests must match bit-identically, proving
the harness deterministic before it may judge Weft — then Weft-owned.
Vacuous-run guards require the engine to have actually owned the sections
AND the scenario to have visibly run (furnace output, dropper transfer, all
ten mobs alive).

## Increment 1 — what landed

Behind `regionizedTicking` (RFC-0003 R1 kill switch, module id
`regionized_ticking`): vanilla's `entityTickList.forEach` section
(`ServerLevel.tick`) and the whole `Level.tickBlockEntities` pass route
through `WeftScheduler.runOwnedSerial` — **one region per level, serial, on
the server thread, in vanilla's own iteration order**. Bit-identical by
construction; what it buys is the seams, now real and gated:

- the fail-loud ownership mixins (`weft.mixins.json`, the `require = 1`
  case RFC-0003 R2 reserves — silent non-application of a tick-ownership
  hook must be a load-time crash, not a degraded mode);
- a REGION `ThreadContext` around all vanilla simulation ticking (guards
  see a real owner instead of NONE);
- owned-section counters surfaced in `/weft status` and used by the suite's
  vacuous-run guard.

Owner ids are reserved from `RegionManager`'s counter but deliberately not
entered into the chunk→region map: owner routing still resolves to the
global inbox, exactly as in P1 (and still after increment 2 - the
parallel-regions increment is what reroutes owner mail; see the scoping
note below).

## Findings the harness caught (before Weft was ever judged)

Every one of these was caught by a guard the suite carries on purpose;
keep them in mind when extending the scenario:

1. **Heightmap-before-chunk-load.** `getHeight` on an unloaded column
   returns the world minimum. The first arena built at bedrock level: the
   floor (one below base) was silently rejected as below build height,
   demolition punched through bedrock, and the entire population fell into
   the void — while the control happily matched, because both runs compared
   identical emptiness. Force-load chunks BEFORE reading heightmaps;
   `ParityScenario.build` now refuses a base near `getMinBuildHeight`, and
   the liveliness guard makes an empty digest a failure.
2. **`level.random` is structurally unreproducible.** Vanilla shuffles the
   global ticking-chunk list with `level.random` every tick, so the stream's
   draw position depends on the whole server's ticking-chunk set — which
   other test batches (or players) legitimately change. Reseeding at run
   start cannot fix that. Consequence: **no scenario element may observably
   depend on `level.random`** — the dropper dispenses into a chest (zero-RNG
   transfer), never into the air (dispense velocity spread would digest
   differently every run). The control caught this as exactly one diverging
   stick. Mobs are fine: they draw from their own per-entity RNGs, which the
   scenario seeds after spawning.
3. **Redstone wire does not power side neighbors.** A wire connected to a
   comparator becomes a line and gives nothing to a block beside it. Drive
   pistons via comparator → solid power block; drive droppers by pointing
   the comparator straight into them. (Found because the liveliness guard
   refused a digest whose dropper had never fired.)
4. **Entity ids leak into behavior**, so the suite pins the global entity-id
   counter per run (`EntityCounterAccessor`) rather than merely excluding
   ids from the digest.

## Coexistence work in the same push

- Registry gained the tick-ownership engines from RFC-0003 §3 (Forgia,
  NeoFolia, Foliage, Eturlia → `refuse` for `regionized_ticking` and
  `entity_sharding`) — previously in the RFC table but missing from the
  shipped toml.
- Policy fix: `CoexistencePolicy` checked `forceEnabled` before the refuse
  rung, so a user force-enable could out-rank an ownership conflict. R4
  licenses overriding a *yield*, never rung 4 — two engines on one tick
  loop is the one thing no config knob may authorize. Refuse now wins
  whenever the module wants on; a config-off module stays quietly DISABLED
  (no territory claim, no scary log line).
- CI: `chaos.yml` (kill −9 during save ×4 over RCON, world must recover —
  RFC-0001 §12 mandates this "from P2 day one"; Weft does not touch saving
  yet, so today it gates the vanilla-compatible-saves tenet) and
  `neighbors.yml` (R7 matrix: stub lowcodefml jars carrying neighbor modids
  exercise the production ladder end-to-end with zero network dependence).
  Both proven green on their first dispatched runs (2026-08-17): chaos
  recovered cleanly from 4 kill -9 torn saves at 60-600ms delays; all four
  neighbor cells asserted their postures. Nightly from here.

## Increment plan (each parity-gated before it can be enabled)

| Increment | Change | Equivalence class |
|---|---|---|
| 1 (done) | Whole-level serial ownership, server thread | E0 — green 2026-08-17 |
| 2 (done) | Real chunk→region mapping: per-level `RegionManager`s fed by chunk load/unload, merge-on-load, throttled between-tick splits; gated by the `p2regions` gametest (island/merge invariants) | bookkeeping only — ticking unchanged, parity re-verified 2026-08-17 |
| 3 | Legacy lane: unverified mods' ticking serialized in vanilla order (Phase 4) | E0 |
| 4 | Parallel region execution across independent regions; owner routing becomes region mail (only safe once region workers own the state a message touches — until then every async result must keep applying on the server thread via the global inbox) | E1 (+ E2) |
| 5 | WS-10 intra-region sharding activation (RFC-0004) | E2 |

WS-1's stalled 30% acceptance bar waits on increment 5's compounding: AI is
only ~20% of the entity phase, so frequency-gating alone cannot reach it.

### Increment 2 scoping note (why "bookkeeping only" is the honest label)

The topology is real — fed by actual chunk load/unload, validated on real
layouts, surfaced in `/weft status` next to the profiler's *hypothetical*
partition — but the scheduler's own region set stays empty and `runOnOwner`
still resolves to the global inbox (drained at INGEST on the server
thread). Rerouting owner mail into region mailboxes now would deliver async
results (e.g. WS-2 path fills) on MAIL-phase workers while vanilla still
owns simulation — a race, not an increment. The feed is always-on rather
than gated behind `regionizedTicking` because gating it would leave the
mapping blind to chunks loaded while the flag was off; it is a map update
per chunk load/unload, guarded by the nightly `loadgen_fresh_chunk_load`
trend.
