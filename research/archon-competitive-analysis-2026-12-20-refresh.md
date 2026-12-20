---
layout: page
title: Archon Competitive Analysis – 2026-12-20 Refresh
permalink: /research/archon-competitive-analysis/2026-12-20-refresh/
---

# Archon Competitive Analysis – 2026-12-20 Refresh

**Refresh timestamp:** 2026-12-20 09:30 EST<br>
**Scope:** Weekly full metadata refresh (GitHub API stars/forks/pushed across all tracked repos), IETF Datatracker draft checks, MolTrust live-surface re-check, Soulverse npm re-check, discovery sweeps. Executive summary updated; no new entrants added.

## Evidence (GitHub API, checked 2026-12-20)

| Project | 2026-12-13/16 → 2026-12-20 | Pushed | Note |
|---|---|---|---|
| Bindu | 9917→9898★ (-19; forks 657→656) | 2026-12-20 | Eleventh consecutive weekly decline; first push since 2026-12-04; PyPI `bindu` 2026.48.4 |
| ANS impl / spec | 66→76★ (+10) / flat 40★ | 2026-12-17 / 2026-12-16 | Biggest mover this cycle |
| ThunderID | 741→750★ (+9; forks 442→449) | 2026-12-20 | v1.1.2 stable 2026-12-16; v2.0.0-m3 prerelease 2026-12-18 |
| APS | 157→161★ (+4; forks flat 63) | 2026-12-20 | Post-spike plateau breaks upward; draft holds at -06 |
| AgenticMail | 269→273★ (+4) | 2026-12-10 | Steady |
| ANP | 1500→1503★ (+3) | 2026-12-17 | |
| Ianua | 26→28★ (+2) | 2026-12-18 | Push drought broken (none since 2026-11-22) |
| Urbit / vere | 3632→3633 / 79→80★ | 2026-12-18 / 2026-12-19 | |
| Wirken | 225→226★ (+1) | 2026-12-18 | |
| Merit (x402scan / OpenInstinct / echo) | 409 flat / 521→524★ (+3) / 543 flat | 2026-12-01 / 2026-11-02 / 2026-06-26 | x402scan tRPC `statistics.overall` endpoint now 404s — stats surface moved |
| AgentConnect | 362→360★ (-2) | 2026-11-13 | Still no push |
| Attestix | 609→608★ (-1) | 2026-12-18 | Spike unwind, slow bleed (-267 from peak) |
| Agent-Safe Pipeline | flat 650★ | 2026-12-20 | Fifth consecutive non-growth cycle |
| OpenA2A AIM / AIB / Grantex / Kestrel / Motebit / MoltyCel | flat 73 / 85 / 34 / 9 / 6 / 4★ | all pushed 2026-12-20 | |
| decern / SIQ / didit / Grove (at_mcp, ident.link) / Hedera / HelixID / A2AL / AgentValet | flat 14 / 51 / 31 / 11+3 / 27+36+69 / 8 / 1 / 2★ | various (12-14 → 12-19) | |
| Chancery | flat 26★ | 2026-07-21 | Twentieth consecutive stalled-push cycle |
| AgentNexus / Airlock | flat 10 / 2★ | 2026-09-23 / 2026-09-25 | Stale |
| agent-identity-hub | — | — | Still 404 |
| Archon | flat 9★ | 2026-12-20 | |

## Live-surface checks

- **MolTrust (2026-12-20 14:02 UTC):** API v2.5 healthy; `did:web` resolves; homepage title/meta unchanged (MolCheck-record branding); `/pricing` 301→`/pricing/`→403, `/pricing.html` 200; `MoltyCel/moltrust-api` flat at 4★.
- **IETF Datatracker:** AAE still -03 (2026-11-15); APS still -06 (2026-12-11); ANS still -00 (2025-11-18). No standards-track movement this cycle.
- **Soulverse:** homepage title unchanged; `@soulverse/soul-id-sdk`, `@soulverse/trust-protocol-sdk`, `@soulverse/soul-ai-agent-sdk` all still 404 (twenty-first consecutive weekly check); `@nexionplatform/sdk` still 404.
- **Discovery:** no new entrant above the profile bar; technocore/$FLOP airdrop-farming cluster is the only "agent identity did" result (stale 0–1★ noise); `verifiable credentials AI agent`, `MCP authorization gateway agent`, and `x402 agent identity` searches returned no qualifying new repos.

## Interpretation

- The registry/transparency-log category had its best week in the set: **ANS +10** — the strongest argument yet that the registry layer (not just the DID method) is where developer attention is going; ANS is CA/DNS-anchored, which keeps the `did:cid` + Hyperswarm sovereignty contrast clean.
- **ThunderID's +113 spike is compounding into cadence**: v1.1.2 stable plus a v2.0.0-m3 milestone in four days. The institutional agent-IAM path has momentum, not just roadmap.
- **APS broke its plateau upward (+4)** while the draft holds at -06 — the delegation-narrowing + receipt pattern is gaining on both the repo and standards fronts.
- **Bindu resumed development** (first push in sixteen days, fresh PyPI release) but the star bleed continued for an eleventh week (-19). Packaging lead intact; trajectory still negative.
- Spike names fully normalized: Attestix bleeds -1, Agent-Safe Pipeline flat a fifth week, Bindu -19. The durable growers are registry/institutional plays.
- Chancery hits twenty stalled-push cycles; treat as inactive permanently unless it revives.

## Watch items for next sweep

- Whether ANS's growth continues and whether the GoDaddy-affiliated deployment gets outside adoption
- ThunderID v2.0.0 milestone progression (m3 → m4 / GA) and any new adopter announcements
- APS star trajectory post-plateau and any -07 draft revision
- Whether Bindu's resumed pushing slows the eleven-week star decline
- x402scan stats surface relocation (old tRPC path dead)
