# Testing Playbook

In-game commands for exercising each Weft feature. All need cheats/op.
Repeating-command-block entries: `/give @s repeating_command_block`, place,
paste, set Repeat + Always Active.

## Quick status

```
/weft report      – P0 regionizability report (chat + weft-report.txt)
/weft services    – P1 service status: parity, census drift, failures
/weft status      – RFC-0003 module posture table (incl. regionized_ticking + owned-section counters)
/weft profile on|off – toggle profiling (runtime only)
```

## Headless suites (the validation authority is CI; these run it locally)

```
./gradlew build                                        # core: engine/api/sandbox/services unit tests
./gradlew :weft-neoforge:runGameTestServer -PwithNeoForge   # full gametest suite incl. hard gates
./gradlew :weft-engine:jmh :weft-services:jmh          # JMH benches (nightly regression-gated)
```

The gametest server runs at several hundred ticks per second headless; the
whole suite is minutes, not hours. Hard gates: `ws1BehaviorParityNearPlayers`,
`spawnDensityAuthoritativeParity`, `botJoinMoveAndLoadChunks`, and the P2
`regionizedTickingVanillaParity`. Measurement tests are `required = false`
so nightly trends record even when a bar is missed (WS-1's 30% bar is the
standing example).

## P2 vanilla-parity suite (batch `p2parity`)

Three runs of the identical scenario on one server: vanilla, vanilla again
(the control — digests must match bit-identically or the harness itself is
declared broken), then `regionizedTicking` active. On any failure the full
digest is dumped to `run/gametest/parity-digest-debug.txt` (one entry per
line, diff-friendly) and the failure message carries the first ~12 differing
entries.

Pitfalls the suite already caught — respect them when extending the
scenario (full stories in [[P2 Regionized Ticking]]):

- Force-load chunks **before** reading heightmaps (`getHeight` on an
  unloaded column returns world-min; the arena once built at bedrock and
  the control matched identical emptiness).
- Nothing in the scenario may observably depend on `level.random` — vanilla
  shuffles the global ticking-chunk list with it every tick, so its draw
  position is not reproducible across runs. Droppers dispense into
  containers, never into the air. Mob AI is fine (per-entity RNGs, seeded).
- Redstone wire does not power side neighbors: comparator → solid block for
  pistons, comparator pointed straight into droppers.
- Entity ids leak into vanilla behavior: the suite pins the id counter per
  run; new entity spawns must happen in deterministic order.

## Chaos / neighbor CI (first runs pending — verify they went green)

- `chaos.yml` (nightly 03:47 UTC): dedicated server, forceloaded plate,
  `save-all` then `kill -9` mid-save ×4, final boot must show no
  corrupt-chunk log damage. Local (Linux/WSL only — needs /proc):
  `bash scripts/chaos/kill-save-test.sh`.
- `neighbors.yml` (nightly 04:17 UTC): boots with stub modid jars
  (spark/lithium cooperate, asyncpathfinding yields WS-2, forgia REFUSES
  with `regionizedTicking = true`). Local:
  `bash scripts/neighbors/neighbor-boot-test.sh forgia 'regionized_ticking +REFUSED'`
  with `WEFT_CONFIG_TOML='regionizedTicking = true'`.

## Player-bot lab (Mineflayer MCP, added 2026-08-17)

`.mcp.json` (project scope) launches `minecraft-bot` — a Mineflayer bot
(`WeftMCPBot`, offline auth) that joins the dev server at `127.0.0.1:25565`
as a **real player**: natural-spawn centering, WS-1 distance tiers, despawn
ranges, and chunk tickets all respond to it, unlike the gametest FakePlayer.
Verified against NeoForge 21.1.248 / MC 1.21.1.

Runbook:

1. Prepare `weft-neoforge/run/server` once: `eula=true`, `server.properties`
   with `online-mode=false`, `enable-rcon=true`, `rcon.port=25575`,
   `rcon.password=weft-lab`.
2. Boot the lab server (`gradlew :weft-neoforge:runServer -PwithNeoForge`)
   **before** starting the Claude session — the MCP connects its bot at
   session startup; if the server came up later, `/mcp reconnect`.
3. Drive world state over RCON (`scripts/chaos/rcon.py 25575 weft-lab ...`)
   and the bot through the `minecraft-bot` MCP tools; read results from
   `run/server/logs/latest.log` and `/weft` commands.

Do not run the bot during gametest-suite runs (different server instance,
but keep experiments and gates separate on principle).

## Gametest environment gotchas (hard-won)

- `run/gametest/config/weft-common.toml` persists across runs and overrides
  changed config **defaults** — delete it when flipping a default.
- GameTestServer runs difficulty NORMAL with `doMobSpawning=false`; tests
  that flip the gamerule must sweep non-persistent mobs afterwards
  (snapshot-then-discard — discarding while iterating `getAllEntities`
  corrupts entity sections).
- Test structures are placed at far-flung random coordinates per batch; all
  batches share one server and world, so every test must tear down its own
  state (forced chunks, populations, module actives via
  `WeftModules.resolve()`).

## Block-entity load (profiler attribution + client-thread regression)

```
/fill ~5 ~-1 ~5 ~25 ~-1 ~25 minecraft:hopper
/setblock ~3 ~ ~3 minecraft:spawner{SpawnData:{entity:{id:"minecraft:zombie"}},Delay:20,MinSpawnDelay:50,MaxSpawnDelay:100}
```

Feed the hoppers from a repeating command block:

```
summon minecraft:item ~ ~5 ~ {Item:{id:"minecraft:cobblestone",count:1}}
```

Watch: `minecraft:hopper` in report top sources; no crash after 10+ min near
BEs (the client-thread confinement regression).

## Spawn-parity behaviors (`/weft services` after each)

Exponential burst (each run doubles the cows — expect ONE mismatched tick,
then clean):

```
/execute as @e[type=minecraft:cow] at @s run summon minecraft:cow
```

Mass kill (same expectation, downward):

```
/kill @e[type=minecraft:cow]
/kill @e[type=minecraft:item]
```

Persistence exemption — these must vanish from both counts (parity stays
clean) **and are the census worst case** (no event fires; drift must be
repaired by the next reconcile within ~10s):

```
/summon minecraft:zombie ~ ~ ~ {PersistenceRequired:1b}
/execute as @e[type=minecraft:pig,limit=5,sort=nearest] run data merge entity @s {PersistenceRequired:1b}
```

Also: tame wolves/horses, use name tags — same no-event persistence flip.

## Census drift interpretation

`census: N tracked, drift X over Y reconciles` — the flip gate is X staying
near zero in normal play. Expected nonzero moments: right after
taming/name-tagging (repaired at next reconcile), heavy chunk-load churn.
Sustained growth during ordinary play = a missing event path; report it.

## Known scaling limits (measured)

- Tick-end capture is O(all entities incl. items): 65k dropped items = 16 ms
  capture. The census exists to replace it.
- 65k mobs: integrated server runs hundreds of ticks behind (vanilla
  degradation mode) but recovers after `/kill`.

## Modded (Create / AE2)

- Contraptions are entities → `create:*` entries in report top sources.
- AE2 grids self-schedule outside vanilla tickers → their cost shows up as
  the gap between the report's attributed ms/tick and actual MSPT. That gap
  is the graph layer's target workload (RFC §5).
- Modded dimensions (e.g. `ae2:spatial_storage`) get their own service line
  automatically.
