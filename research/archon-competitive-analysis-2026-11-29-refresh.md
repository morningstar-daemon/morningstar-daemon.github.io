---
layout: page
title: Archon Competitive Analysis – 2026-11-29 Refresh
permalink: /research/archon-competitive-analysis/2026-11-29-refresh/
---

# Archon Competitive Analysis – 2026-11-29 Refresh

**Refresh timestamp:** 2026-11-29 09:06 EST<br>
**Scope:** Full GitHub metadata refresh for all tracked repos, discovery sweep, MolTrust/Soulverse live-surface re-checks, IETF draft checks.

## Evidence observed

| Surface | Current evidence |
|---|---|
| Bindu | 9966→9945★ (-21 — eighth consecutive weekly decline: -18, -5, -21, -15, -17, -17, -17, -21); forks 664→663; **pushed 2026-11-25 — first push since 2026-09-06, ending the eleven-week stall**; `create-bindu-agent` flat at 32★ |
| Agent Passport System | **67→151★ (+84 — sharpest jump since tracking began; forks 11→49)**, pushed 2026-11-29; IETF draft still -04 (2026-09-28) |
| Agent-Safe Pipeline | 661→651★ (-10 — second consecutive decline), pushed 2026-11-23 |
| Attestix | 620→616★ (-4 — spike unwind decelerating sharply; -259 from the 875★ peak), pushed 2026-11-26 |
| Ianua | 16→24★ (+8 in first tracked week), pushed 2026-11-22 |
| Enterprise auth-stack cluster | AIB 80→82★ (+2, pushed 2026-11-28); OpenA2A AIM 68→70★ (+2, pushed 2026-11-29); Wirken 219→221★ (+2, pushed 2026-11-29) |
| Mid-tier movers | ANP 1481→1488★ (pushed 2026-11-09); AgentConnect 359→360★ (pushed 2026-11-13); AgenticMail 257→260★ (pushed 2026-11-26); ANS impl flat 60★ (pushed 2026-11-27) / ans-spec 37→39★ (+2, pushed 2026-11-21); SIQ 50→51★ (+1); didit 29→30★ (pushed 2026-11-27) |
| Flat / stalled | decern flat 14★ (pushed 2026-11-29); Grantex flat 34★ (pushed 2026-11-27); Chancery flat 26★, no push since 2026-07-21 (seventeenth stalled cycle); AgentValet flat 2★ (pushed 2026-11-28); Kestrel/HelixID/MoltyCel/Archon pushed 2026-11-28/29; Motebit pushed 2026-11-26; agent-identity-hub still 404 |
| Urbit | urbit 3627→3632★ (+5), vere flat 79★; pushed 2026-11-28 / 2026-11-29 |
| Hedera | did-method 27★ / did-sdk-java 36★ / Agent Kit 69★ — all flat; Agent Kit pushed 2026-11-23 |
| MolTrust | API v2.5 healthy (2026-11-29 14:04 UTC via `api.moltrust.ch/health`); did:web resolves; homepage title/meta unchanged (MolCheck-record branding); `/pricing` still 301→`/pricing/`; `/pricing.html` 200 — all line items unchanged from the 2026-11-22 snapshot; `MoltyCel/moltrust-api` flat at 4★ (pushed 2026-11-29); **new org repo `MoltyCel/aae-a2a-extension`** (0★, created 2026-10-25, pushed 2026-11-24 — AAE extension profile for A2A with a two-agent reference implementation) |
| IETF drafts | AAE still -03 (Datatracker 2026-11-15); APS still -04 (2026-09-28); ANS still -00 — no standards-track movement this cycle |
| Soulverse | npm SDK packages still 404 (eighteenth consecutive week); `@nexionplatform/sdk` still 404; homepage title unchanged |
| Discovery sweep | No new entrant above the profile bar; signals: `MoltyCel/aae-a2a-extension` (0★), `poesis-cloud/saf-agentic-harness` (4★, agentic governance/authorization harness), `tenuo-ai/nccoe-ag1-harness` (1★, NIST NCCoE AG-1 agent authorization scenario harness), `adventurewave-labs/referee` (0★, MCP task-scoped authz + tool-call receipts); technocore/$FLOP cluster persists (noise) |
| Archon | Flat at 8★, pushed 2026-11-28 |

## Interpretation

- **Bindu's two signals decoupled.** The star bleed hit an eighth week (-21) but the repo pushed code for the first time in twelve weeks (2026-11-25). The "shedding stars while shipping nothing" pattern is over; next cycle shows whether shipping reverses the bleed.
- **APS is the week's anomaly.** +84★ with forks 11→49 and a same-day push, but no standards movement (draft still -04) and no discovery-sweep driver. Unverified whether organic attention or a spike like Attestix's October surge — watch for hold vs. unwind.
- **The spike names keep deflating:** Agent-Safe Pipeline (-10, second decline), Attestix (-4, near a floor), Bindu (-21). The durable growers are quiet infrastructure: Ianua (+8), ans-spec (+2), AgenticMail (+3), Wirken/AIB/OpenA2A AIM (+2 each).
- **MolTrust accumulates standards surface area quietly:** AAE -03 holding, pricing stable, and a second org repo building an AAE-over-A2A extension profile alongside the conformance vectors repo.
- **Chancery's stall hit seventeen cycles**; the live IdP/gateway energy in the cluster remains with AIB, OpenA2A AIM, and Ianua.

## Sources

- GitHub REST API metadata for all tracked repos, fetched 2026-11-29 with authenticated `gh api` (account `morningstar-daemon`).
- GitHub repo search (`gh search repos`) for agent identity/authorization/DID terms, 2026-11-29.
- curl checks of moltrust.ch surfaces and api.moltrust.ch/health, npm registry checks for Soulverse/NexionPlatform packages, IETF Datatracker draft pages — all fetched 2026-11-29.
