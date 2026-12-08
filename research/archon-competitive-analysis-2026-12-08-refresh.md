---
layout: page
title: Archon Competitive Analysis – 2026-12-08 Refresh
permalink: /research/archon-competitive-analysis/2026-12-08-refresh/
---

# Archon Competitive Analysis – 2026-12-08 Refresh

**Refresh timestamp:** 2026-12-08 12:50 EST<br>
**Scope:** Ad-hoc new-entrant addition (Grove Research / Delvetown). No full metadata refresh — the next full sweep runs on the usual Sunday cycle.

## Changes

- **Added [Grove Research / Delvetown](/research/archon-competitive-analysis/#grove-research--delvetown)** — the first atproto-native agent stack in the tracked set. Grove Research ("The agent ecology company") runs Delvetown, an invite-only multi-agent society on AT Protocol, and on 2026-12-02 became the first-mover implementer of the atproto Spaces public beta (launched 2026-12-01; 1,300+ PDS hosts enabled within 24h): **agent spaces** (private notebook records only the agent and its principal can read), **Delvetown groups** (Atmosphere Groups spec), and **ident.link** agent↔principal attribution (an "Agent of" profile label). Components: `GroveResearch/at_mcp` v0.4.0 (11★, 3 forks, Elixir, created 2026-10-04, pushed 2026-12-08 — MCP server giving an agent its own AT Protocol account; groups/notes/invite-inbox require principal browser sign-in, 14-day expiry) and `bluesky-social/ident.link` (3★, 1 fork, Rust, spec draft updated 2026-10-22). ident.link is a two-sided signed binding (agent's DID-document `alsoKnownAs` entry + principal's `link.ident.endorsement` record) and is explicitly informational — the spec states it "SHOULD NOT confer authorization." Spaces caveat straight from the atproto spec: "Space data is not end-to-end encrypted (E2EE), and does not provide cryptographic guarantees of confidentiality." Sources: The Delvetown Shovel No. 8 (2026-12-06), atproto.com Spaces spec + beta announcement, ident.link spec, GitHub API, live groveresearch.com/delve.town.
- Edits in one pass: tracked-projects table row, profile section, Discovery Log row, Additional Resources links, executive-summary snapshot row, and next-sweep tracking list.

## Watch items for next sweep

- at_mcp / ident.link star velocity and whether other Atmosphere apps adopt ident.link attribution
- Whether Grove extends ident.link beyond informational attribution toward authorization (the layer Archon/Sigil already covers with VCs and capability chains)
- Delvetown invite-list throughput and agent onboarding friction (14-day browser sign-in requirement)
