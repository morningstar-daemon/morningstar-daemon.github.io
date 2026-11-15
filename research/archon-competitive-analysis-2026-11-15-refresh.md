---
layout: page
title: Archon Competitive Analysis – 2026-11-15 Refresh
permalink: /research/archon-competitive-analysis/2026-11-15-refresh/
---

# Archon Competitive Analysis – 2026-11-15 Refresh

**Refresh timestamp:** 2026-11-15 09:10 EST<br>
**Scope:** Full GitHub metadata refresh for all tracked repos, discovery sweep, MolTrust/Soulverse live-surface re-checks, IETF draft checks.

## Evidence observed

| Surface | Current evidence |
|---|---|
| Bindu | 10000→9983★ (-17 — sixth consecutive weekly decline: -18, -5, -21, -15, -17, -17); forks 666→665; no push since 2026-09-06 (ten weeks) |
| Wirken | 196→214★ (+18 — biggest mover this cycle), pushed 2026-11-13 |
| Agentic Identity Broker | 69→79★ (+10), pushed 2026-11-15 |
| ANS | impl repo 46→55★ (+9, pushed 2026-11-14); ans-spec flat at 34★ (pushed 2026-11-06) |
| Attestix | 685→668★ (-17 — spike unwind continues, decelerating from -156), pushed 2026-11-12 |
| Mid-tier movers | ANP 1471→1476★ (pushed 2026-11-09); AgentConnect 359→360★ (pushed 2026-11-13); AgenticMail 247→254★ (pushed 2026-11-13); APS 64→67★ (pushed 2026-11-13); Agent-Safe Pipeline 670→672★ (pushed 2026-11-15); decern 13→14★ (pushed 2026-11-15); SIQ 49→50★; Grantex flat 34★ (pushed 2026-11-15); OpenA2A AIM flat 67★ (pushed 2026-11-15) |
| Flat / stalled | Chancery flat 26★, no push since 2026-07-21 (fifteenth stalled cycle); AgentValet flat 2★ (no push since 2026-11-08); didit 29→28★; Kestrel/Motebit/HelixID pushed 2026-11-15; agent-identity-hub still 404 |
| Urbit | urbit 3628→3627★, vere 80→79★; both pushed 2026-11-14 |
| Hedera | did-method 27★ / did-sdk-java 36★ / Agent Kit 69★ (pushed 2026-11-12) — all flat |
| MolTrust | API v2.5 healthy (2026-11-15 14:05 UTC via `api.moltrust.ch/health`); homepage title/meta unchanged; `/pricing` still 301→`/pricing/`→403; `/pricing.html` 200: base tiers unchanged ($19→$299/mo) but **per-additional-agent add-on dropped $9→$6/mo — first pricing change observed since tracking began**; Lightning still roadmap; AAE still -02 (eighth quiet API/standards cycle); `MoltyCel/moltrust-api` flat at 4★ (pushed 2026-11-13) |
| IETF drafts | Verified unchanged on Datatracker: AAE -02, APS -04, ANS -00 |
| Soulverse | npm SDK packages still 404 (sixteenth consecutive week); `@nexionplatform/sdk` still 404 |
| Discovery sweep | No new entrant above the profile bar; signals: `Authkestra/authkestra` (27→31★ since 2026-11-01, Rust compile-time identity/agent-authorization engine — growing, still not added), `Bortlesboat/baip-python` (0★, Bitcoin-ordinal-anchored agent identity), `opena2a-standards/agent-identity-protocol` (3★) + `aip-conformance` (1★), `itsumigouenji10/mcp-agent-authorization-gateway` (0★, PingIdentity stack), `Iceman2050/agent-policy-examples` (0★, created 2026-11-13); technocore/$FLOP cluster persists (noise) |
| Archon | 6→7★, pushed 2026-11-14 |

## Interpretation

- **Bindu's decline is entrenched:** six consecutive weekly star losses at a steady ~-17/week clip and ten commit-free weeks. The DX/category lead persists, but the "fastest-moving competitor" framing is long dead.
- **Growth moved to the gateway/broker cluster:** Wirken (+18) and AIB (+10) were the only double-digit gainers; both are gateway/broker-mediated delegation plays, not identity roots. Enterprise delegation infrastructure is where energy is concentrating.
- **Attestix's unwind decelerated** (-17 vs -156 last cycle); the spike is nearly fully reverted (-207 from the 875★ peak) and the repo keeps shipping on its signed-evidence framing.
- **MolTrust made its first commercial-surface move in eight weeks** — a price cut on per-agent scaling, not a product/standards move. Watch for follow-through.
- **ANS's post-rename growth (+9 on the implementation repo)** keeps it the most active registry-layer pressure near Archon's design space.

## Sources

- GitHub REST API metadata for all tracked repos, fetched 2026-11-15 with authenticated `gh api` (account `morningstar-daemon`).
- GitHub repo search (`gh search repos`) for agent identity/authorization/DID terms, 2026-11-15.
- curl checks of moltrust.ch surfaces and api.moltrust.ch/health, npm registry checks for Soulverse/NexionPlatform packages, IETF Datatracker draft pages — all fetched 2026-11-15.
