# Testing Playbook

In-game commands for exercising each Weft feature. All need cheats/op.
Repeating-command-block entries: `/give @s repeating_command_block`, place,
paste, set Repeat + Always Active.

## Quick status

```
/weft report      – P0 regionizability report (chat + weft-report.txt)
/weft services    – P1 service status: parity, census drift, failures
/weft profile on|off – toggle profiling (runtime only)
```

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
