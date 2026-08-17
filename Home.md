# Weft

**A multithreaded server engine for modded Minecraft** — regionized world
ticking + a graph layer for cross-chunk mod networks + a compat sandbox that
keeps unverified mods on exact single-threaded semantics.

The design authority is [RFC-0001](https://github.com/Panda-GGuy/weft/blob/main/docs/RFC-0001-weft-architecture.md)
(kept in-repo, versioned with the code). This wiki holds everything else:
design notes, decisions, findings, and playbooks.

## Pages

- [[P1 Async Services]] — the off-thread service layer: design decisions,
  shadow-mode methodology, parity evidence, and the road to the
  authoritative spawn-density flip.
- [[Testing Playbook]] — in-game commands for stress-testing and verifying
  each Weft feature, plus what to watch for.

## Current state (2026-08-16)

| Phase | Status |
|---|---|
| P0 profiler (`/weft report`) | ✅ shipped, verified in-game, stress-tested to 65k entities |
| P1 async services (`/weft services`) | ✅ shadow mode live; census in drift measurement |
| P1 authoritative spawn scan | 🔜 gated on census drift data from real play |
| P2 regionized ticking + legacy lane | 📋 designed (RFC §4, §7), not started |

Releases are built by CI on `v*` tags — see
[Releases](https://github.com/Panda-GGuy/weft/releases). Requires
**NeoForge 21.1.x on Minecraft 1.21.1**.
