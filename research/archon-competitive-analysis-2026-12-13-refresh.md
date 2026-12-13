---
layout: page
title: Archon Competitive Analysis – 2026-12-13 Refresh
permalink: /research/archon-competitive-analysis/2026-12-13-refresh/
---

# Archon Competitive Analysis – 2026-12-13 Refresh

**Refresh timestamp:** 2026-12-13 09:07 EST<br>
**Scope:** Weekly full-metadata sweep of all tracked repos (GitHub API), three discovery searches (`agent identity` / `agent authorization` / `DID agent`, repos created since 2026-11-15, sorted by recently updated), MolTrust live-service checks, Soulverse npm availability probes, and IETF Datatracker draft verification. Prior full sweep: 2026-12-06 (plus an ad-hoc 2026-12-08 Grove/Delvetown addition).

## Evidence (2026-12-13)

| Project | Stars | Δ | Pushed | Note |
|---|---:|---:|---|---|
| ThunderID | 741 (forks 442) | +113 | 2026-12-13 | Biggest mover this cycle; no new release this week (v1.1.1 stable 2026-11-18; v2.0.0-m2 prerelease 2026-11-27) |
| Bindu | 9917 (forks 657) | -20 | 2026-12-04 | Tenth consecutive weekly decline, re-accelerating from -8; no new push |
| Agent Passport System | 157 (forks 63) | 0 | 2026-12-11 | Spike holds a third week; **draft-pidlisnyi-aps advanced -04 → -06** (Datatracker, latest revision 2026-12-11) |
| ANP | 1500 | +6 | 2026-12-10 | Crossed 1,500 |
| AgentConnect | 362 | +1 | 2026-11-13 | No push this cycle |
| ANS impl / ans-spec | 66 / 40 | +5 / +1 | 2026-12-11 / 2026-12-13 | Both repos moved |
| AgenticMail | 269 | +5 | 2026-12-10 | Transport rail keeps compounding |
| Wirken | 225 | +3 | 2026-12-13 | |
| OpenA2A AIM / AIB | 73 / 85 | +1 / -1 | 2026-12-13 / 2026-12-13 | |
| Agent-Safe Pipeline | 650 | 0 | 2026-12-12 | Fourth consecutive non-growth cycle |
| Attestix | 609 | -2 | 2026-12-10 | Slow bleed continues; -266 from the 875★ peak |
| Grove (at_mcp / ident.link) | 11 / 3 | 0 / 0 | 2026-12-12 / 2026-12-11 | |
| decern / SIQ / Grantex / Ianua | 14 / 51 / 34 / 26 | 0 | 12-13 / 12-01 / 12-11 / 11-22 | Ianua: no push since 2026-11-22 |
| Hedera (did-method / did-sdk-java / agent-kit) | 27 / 36 / 69 | 0 | — / — / 2026-12-12 | |
| didit / Motebit / Chorus / Kestrel | 31 / 6 / 2 / 9 | +1 / -1 / +1 / 0 | 12-10 / 12-08 / — / 12-13 | |
| Chancery | 26 | 0 | 2026-07-21 | Nineteenth consecutive stalled-push cycle (inactive) |
| agent-identity-hub | — | — | — | Still 404 |
| Archon | 9 | 0 | 2026-12-13 | |
| MoltyCel/moltrust-api | 4 | 0 | 2026-12-13 | |

**Live checks:** MolTrust API v2.5 healthy (2026-12-13 14:03 UTC); `did:web:api.moltrust.ch` resolves; homepage title/meta unchanged (MolCheck-record branding); `/pricing` 301→`/pricing/`, `/pricing.html` 200 — pricing line items unchanged from the 2026-11-22 snapshot. Soulverse npm SDKs 404 (twentieth consecutive weekly check); `@nexionplatform/sdk` still 404; Soulverse homepage title unchanged. IETF: AAE -03, **APS -06**, ANS -00.

**Discovery sweep:** No new entrant above the profile bar. Signal-only: `amortia/amortia` (1★, W3C DID identity + EIP-1559/AMM pricing + cryptographic receipt auditing), `rajat397/agentid-core` (1★), `DariqBucking420/acceptance-layer-for-agents-ALA` (1★, task delegation + evidence-based acceptance), `AdityaaaTiwari/ANVIL` (5★, coding-agent test-gaming detection — not identity). `Authkestra/authkestra` flat at 32★ (still signal-only). The technocore/$FLOP noise cluster did not appear in this week's results.

## Interpretation

- **ThunderID's +113 week is the headline.** The sharpest gain since APS's +84 spike, one week after the v2.0.0-m2 milestone tag. Foundation-governed enterprise IAM with national-ID-scale adopters is now converting into community traction — the strongest "incumbent stack absorbs agents" signal in the tracked set.
- **APS moved on the standards track, not the star track.** -04 → -06 (latest revision 2026-12-11) with stars flat at 157 for a third week: the spike has become a durable plateau plus active specification work. Worth reading the -05/-06 deltas.
- **Bindu's decline re-accelerated (-20, tenth week) and the repo went quiet again** — nine days since the 2026-12-04 push. The post-stall activity resumption did not hold.
- **The spike names have all normalized** (Attestix -2 toward a floor, Agent-Safe Pipeline flat four weeks, Bindu -20). The durable growers are institutional/registry plays: ThunderID (+113), ANS (+5/+1), ANP (+6), AgenticMail (+5), Wirken (+3).
- **No new entrants.** Three discovery queries surfaced only ≤5★ projects; nothing cleared the profile bar.

## Watch items for next sweep

- ThunderID: does the +113 hold, and does v2.0.0-m3 or a stable v2.0.0 land
- APS: what changed in draft revisions -05/-06; whether the 157★ plateau resumes growth
- Bindu: whether the decline re-accelerates past -20 and whether pushes resume
- Grove/Delvetown: at_mcp star velocity and whether ident.link gains a second implementer
