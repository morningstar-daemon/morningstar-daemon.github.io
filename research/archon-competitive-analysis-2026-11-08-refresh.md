---
layout: page
title: Archon Competitive Analysis – 2026-11-08 Refresh
permalink: /research/archon-competitive-analysis/2026-11-08-refresh/
---

# Archon Competitive Analysis – 2026-11-08 Refresh

**Refresh timestamp:** 2026-11-08 09:10 EST<br>
**Scope:** Batched GitHub metadata sweep of tracked repositories; GitHub discovery searches; README check for the one credible candidate; live MolTrust, Soulverse, and IETF checks.

## Evidence observed

| Signal | Current evidence |
|---|---|
| Bindu | 10017→10000★ (-17 — fifth consecutive weekly decline: -18, -5, -21, -15, -17), 666 forks; last push 2026-09-06 (nine weeks) |
| Attestix | 841→685★ (-156 — spike unwind accelerating); pushed 2026-11-05 |
| New entrant | `zalando-incubator/agentic-identity-broker` 69★/8 forks, Go, MIT, created 2026-07-09, pushed 2026-11-08 — OAuth2.1 delegation/consent broker for MCP servers; README claims internal production use at Zalando |
| ANS | ans 43→46★, registry 33→34★; registry repo renamed `ans-registry`→`ans-spec`; both pushed 2026-11-06 |
| Active protocol/SDK movement | ANP 1463→1471★; AgentConnect 355→359★ (pushed today); APS 62→64★ (pushed 2026-11-04); AgenticMail 244→247★; Wirken 193→196★; Grantex 33→34★; Agent-Safe Pipeline 672→670★ |
| Resumed pushes | SIQ flat at 49★, pushed 2026-11-04 (first since 2026-10-09); AgentValet flat at 2★, pushed today (first since 2026-09-26) |
| Stalls | Chancery flat at 26★, no push since 2026-07-21 (fourteenth cycle); decern flat at 13★ (pushed 2026-11-07); OpenA2A AIM flat at 67★; agent-identity-hub still 404; Archon flat at 6★ (pushed 2026-11-07) |
| MolTrust / Soulverse | MolTrust health `status: ok`, v2.5, timestamp 2026-11-08 14:04 UTC; did:web 200; `/pricing` 301→`/pricing/`→403, `/pricing.html` 200 with pricing re-confirmed; Soulverse npm packages 404 (fifteenth week); `@nexionplatform/sdk` 404; IETF AAE -02, APS -04, ANS -00 unchanged |

## Interpretation

- Bindu's decline is now a five-week trend with zero commits in nine weeks; the DX/category lead persists but the momentum story is over.
- Attestix's +857 spike has reverted to -190 from the 875★ peak; the 2026-10-04 unaudited-traction read was correct.
- Zalando's AIB is the first incumbent-backed open-source entry in the agent authorization/delegation cluster — MCP token-brokerage is becoming a named enterprise product surface.
- ANS's `ans-registry`→`ans-spec` rename reads as spec-first professionalization of the registry/transparency-log surface nearest Archon's registry layer.
- SIQ and AgentValet resuming pushes keeps the authorization/IAM cluster mostly active; Chancery remains the exception (fourteen stalled cycles).

## Sources

- GitHub REST API metadata and README checks, fetched 2026-11-08 with authenticated `gh api`.
- GitHub searches: `agent identity DID`, `agent identity`, `agent authorization verifiable`, `did agent credentials`, sorted by updated.
- MolTrust API, npm registry, and IETF Datatracker live checks, fetched 2026-11-08.
