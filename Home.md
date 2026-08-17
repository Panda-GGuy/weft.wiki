# Weft

**A multithreaded server engine for modded Minecraft** — regionized world
ticking + a graph layer for cross-chunk mod networks + a compat sandbox that
keeps unverified mods on exact single-threaded semantics.

The design authority is [RFC-0001](https://github.com/Panda-GGuy/weft/blob/main/docs/RFC-0001-weft-architecture.md)
(kept in-repo, versioned with the code, alongside RFC-0002 workstreams,
RFC-0003 coexistence, RFC-0004 entity sharding, and RFC-0005 vanilla-parity
testing). This wiki holds everything else: design notes, decisions,
findings, and playbooks.

## Pages

- [[P1 Async Services]] — the off-thread service layer: design decisions,
  shadow-mode methodology, the authoritative graduation, and the P1 exit
  numbers. **P1 is complete**; the page ends with the closing evidence.
- [[P2 Regionized Ticking]] — the tick-ownership phase: parity-suite-first
  discipline, increment plan, and the findings the harness caught before
  Weft was ever judged.
- [[Testing Playbook]] — in-game commands and headless-suite runbooks for
  stress-testing and verifying each Weft feature, plus known pitfalls.

## Current state (2026-08-17)

| Phase | Status |
|---|---|
| P0 profiler (`/weft report`) | ✅ shipped, verified in-game, stress-tested to 65k entities |
| P1 async services (`/weft services`) | ✅ **complete** — spawn-density scan authoritative by default, async pathfinding on by default; exit measured at −5.0% full-tick MSPT (p95 −7%) same-run A/B |
| P2 regionized ticking + legacy lane | 🔨 **open** — vanilla-parity suite (RFC-0005) green at bit-identical E0; tick-ownership increment 1 landed behind `regionizedTicking` (default OFF) |
| WS-10 entity sharding | engine-proven (6.5x, one region), ships off until the parity suite judges it at class E2 |
| Kill −9 save recoverability + R7 neighbor CI | ✅ first runs green (dispatched 2026-08-17): clean recovery from 4 torn saves; all 4 neighbor cells asserted |

Releases are built by CI on `v*` tags — see
[Releases](https://github.com/Panda-GGuy/weft/releases). Requires
**NeoForge 21.1.x on Minecraft 1.21.1**.
