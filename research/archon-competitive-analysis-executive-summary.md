---
layout: page
title: Archon Competitive Analysis – Executive Summary
permalink: /research/archon-competitive-analysis/executive-summary/
---

# Executive Summary (2026-11-08)

**Bottom line:** The market keeps consolidating around **agent authority infrastructure**: identity, scoped delegation, gateway/MCP enforcement, revocation, signed receipts, audit, transport, commerce, compliance, and sovereign compute. This cycle's headline: **Bindu fell for a fifth consecutive week (10017→10000★, -17) with no repo push since 2026-09-06 — nine weeks without a commit** — while **Attestix's anomalous spike unwind accelerated (841→685★, -156)**. The clearest new entrant is **Zalando's Agentic Identity Broker (69★)**, the first incumbent-backed open-source OAuth2/MCP delegation broker in the set, reportedly in internal production use. **Agent Name Service renamed its registry repo (`ans-registry`→`ans-spec`) and grew to 46/34★.** SIQ Agent Security resumed pushing after a month-long stall; AgentValet pushed for the first time since 2026-09-26. MolTrust posted a seventh consecutive quiet live-surface cycle; Soulverse's named npm packages are 404 for a fifteenth consecutive week. IETF drafts unchanged (AAE -02, APS -04, ANS -00).

## Top Signals

1. **Bindu 10017→10000★ (-17) — fifth consecutive weekly star decline** (-18, -5, -21, -15, -17). **No repo push since 2026-09-06 (nine weeks without a commit)**; forks 667→666. The highest-traction project in this landscape keeps shedding stars while shipping nothing.
2. **Attestix 841→685★ (-156) — the spike unwind is accelerating.** The unverified +857 spike of 2026-10-04 has now almost fully reverted; the repo remains on the signed-evidence/governance framing adopted 2026-10-25 and pushed 2026-11-05.
3. **New entrant: Agentic Identity Broker (`zalando-incubator/agentic-identity-broker`, 69★, Go, MIT)** — OAuth2.1 delegation/consent broker in front of MCP servers (agent registration, scoped revocable grants, centralized token exchange/vaulting, tool-approval prompts, audit). README states internal production use at Zalando. First incumbent-backed open-source entry in the agent authorization/delegation cluster.
4. **ANS renamed its registry repo `ans-registry`→`ans-spec`** and grew 43/33→46/34★ (both pushed 2026-11-06); IETF draft still -00. Registry/transparency-log pressure nearest Archon's registry layer continues to professionalize.
5. **ANP 1463→1471★; AgentConnect 355→359★ (pushed today)**; AgenticMail 244→247★; Wirken 193→196★; APS 62→64★ (pushed 2026-11-04); Grantex 33→34★; decern flat at 13★ (pushed 2026-11-07); OpenA2A AIM flat at 67★ (pushed 2026-11-06); Agent-Safe Pipeline 672→670★ (-2, pushed 2026-11-03).
6. **SIQ Agent Security flat at 49★ but resumed pushing** (2026-11-04, first push since 2026-10-09); **AgentValet pushed today — first since 2026-09-26**.
7. **MolTrust: seventh consecutive quiet live-surface cycle** — API v2.5 healthy (2026-11-08 14:04 UTC), did:web resolves, meta unchanged (MolCheck-record branding), `/pricing` still 301→`/pricing/`→403, `/pricing.html` still 200 with pricing re-verified, AAE -02 unchanged; `MoltyCel/moltrust-api` pushed today, flat at 4★.
8. **Chancery flat at 26★, no push since 2026-07-21 — fourteenth consecutive stalled-push cycle** (still inactive).
9. **Soulverse's named npm SDK packages still 404** as of 2026-11-08 (fifteenth consecutive weekly check); `@nexionplatform/sdk` still 404. Brochure-stage institutional trust-protocol signal, not a verified decentralized DID root.
10. **Archon itself: flat at 6★** (pushed 2026-11-07).

## What This Means For Archon

- **Archon should be described as the sovereign root of authority for delegated agent action**, not merely as a DID stack.
- **Bindu's decline is now a trend, not noise.** Five consecutive weekly declines and nine commit-free weeks make the "fastest-moving competitor" framing dead; the packaging/category lead persists, and the collaboration story (Bindu app rail + `did:cid` root authority) keeps getting easier to tell.
- **The authorization/delegation cluster just gained an incumbent.** Zalando's AIB proves enterprise platform teams are shipping MCP token-brokerage in the open. The structural counter stays the same: broker/operator-issued authority vs. verifier-independent `did:cid` credentials and receipts.
- **Attestix's unwind validates the spike-skepticism discipline.** The +857 single-week spike never compounded and is now -190 from the 875★ peak with a reposition toward evidence/governance language. Unaudited spike traffic is not traction.
- **The next demo should prove delegated authority and receipts.** Example: controller grants capability → agent acts through an MCP gateway or paid API → verifier checks credential → signed receipt records allow/deny/execution/payment.

## Current Snapshot

| Project | Stars | Role | Current read |
|---------|-------|------|--------------|
| Bindu | 10000 | Identity + A2A + auth + payments platform | Fifth consecutive star decline (-17); no repo push since 2026-09-06 (nine weeks); `did:bindu` appears platform-administered, not a decentralized root of authority |
| Urbit | 3628 / 80 | Personal server OS + P2P network + Urbit ID | High-traction protocol/substrate incumbent; both repos pushed 2026-11-06 |
| ANP | 1471 | Open agent communication protocol suite | High-visibility protocol/spec leader; pushed 2026-10-30 |
| Attestix | 685 | Compliance + credentials + MCP | ⚠️ Spike unwind accelerating (841→685★, -156); signed-evidence/governance framing; pushed 2026-11-05 |
| Agent-Safe Pipeline | 670 | Authorization boundary / execution gating | ⚠️ 672→670★ (-2); pushed 2026-11-03; installable execution-authority gateway; decision authority is a closed hosted service |
| AgentConnect | 359 | ANP SDK / DID-WBA auth | Primary language Rust; pushed 2026-11-08 |
| AgenticMail | 247 | Email/SMS/phone-call infra | Strongest adjacent transport traction; pushed 2026-11-01 |
| Wirken | 196 | Enterprise agent gateway (channels, vault, sandbox, audit) | Strongest authorization/gateway-cluster traction after ASP; gateway-local guarantees, not portable identity; pushed 2026-11-04 |
| MolTrust | N/A | Commercial trust infrastructure (identity, VC, reputation, mandates, audit) | Most mature centralized commercial rival; seventh consecutive quiet live-surface cycle |
| Agentic Identity Broker (AIB) | 69 | OAuth2/MCP delegation + consent broker | 🆕 Zalando-incubated, internal production use claimed; operator/broker authority model; pushed 2026-11-08 |
| OpenA2A AIM | 67 | Agent IAM (Ed25519 identity, capability grants, audit) | Front-runner of the agent-IAM cluster; operator-server authority model; pushed 2026-11-06 |
| SIQ Agent Security | 49 | Agent/skill runtime authorization + enterprise control plane | Flat at 49★; resumed pushing 2026-11-04 |
| Agent Passport System | 64 | Delegation enforcement + signed receipts | Direct authority/receipt benchmark; 62→64★ (+2), pushed 2026-11-04; IETF draft -04 (2026-09-28) |
| decern | 13 | Deterministic authorization kernel + tamper-evident ledger | Flat at 13★, pushed 2026-11-07 |
| Grantex | 34 | Delegated auth + commerce audit | High-signal authorization/commercial-action layer; 33→34★, pushed 2026-11-07 |
| Chancery | 26 | Agent IdP + MCP enforcement | Inactive: flat at 26★, no commit since 2026-07-21 (fourteenth stalled-push cycle) |
| AgentValet | 2 | IGA + credential governance + MCP proxy | Flat at 2★; pushed 2026-11-08 (first since 2026-09-26); enterprise governance benchmark: AIMS, SPIFFE, AuthZEN, CIBA |
| Agent Name Service (ANS) | 46 / 34 | Naming registry + transparency log + trust index | Registry repo renamed `ans-registry`→`ans-spec`; IETF-draft registry/SCITT-receipt pressure nearest Archon's registry layer; CA/DNS-anchored, not sovereign |
| AgentNexus | 10 | DID communication + workflow substrate | Collaboration/workflow watchlist item; no push since 2026-09-23 |
| Kestrel Sovereign | 9 | Sovereign agent framework | Adjacent pressure on portable identity + memory + governance narrative; pushed 2026-11-08 |
| Hedera / did:hedera | 36 / 27 / 69 | DID method + agent/payment/audit substrate | Direct DID competitor and high-signal adjacent enterprise rail; Agent Kit pushed 2026-11-05 |
| Soulverse | N/A | Agent governance + pre-execution validation | Institutional trust-protocol pressure; public SDK packages still 404 (fifteenth week); `did:soul` decentralization still future-considered |
| AIP | 14 | Identity + trust + messaging | Partial overlap; flat at 14★ |
| clawdentity | 9 | Messaging + identity fabric | Closest philosophical rival, slower recent movement |
| Motebit | 7 | Sovereign runtime + receipts | Early but strategically relevant; pushed 2026-11-08 |
| HelixID | 8 | DID/VC auth layer | Low traction, standards-aligned framing; pushed 2026-10-26 |
| Agentic Airlock | 2 | OAuth trust/compliance layer | OAuth/compliance watchlist item; no push since 2026-09-25 |
| Credat | 2 | Scoped credentials SDK | Practical authorization/delegation benchmark |
| IDProva | 1 | Enterprise identity + audit receipts | Enterprise auditability angle |
| A2AL | 1 | P2P discovery/networking | Early decentralized communication watchlist |
| Chorus | 1 | P2P encrypted communication | Early decentralized messaging watchlist |
| payelink | 2 | DID SDK | Narrow identity component |
| agent-did | 0 | DID + VC toolkit | Direct standards competitor, low traction |
| agent-identity-hub | N/A | Platform/orchestration | Still unavailable / 404 |

## Immediate Priorities

1. Rewrite Archon's public one-liner around **sovereign root authority + delegated action + MCP/API enforcement + signed receipts + payment-aware settlement**.
2. Publish direct comparisons covering `did:cid` vs APS gateway enforcement, `did:bindu`, Urbit ID/Azimuth, did:wba, `did:hedera`, enterprise IdP/IGA control planes (AgentValet), and incumbent-backed MCP delegation brokers (Zalando AIB) — including installable gateway verdict services (Agent-Safe Pipeline, SIQ Agent Security) alongside kernels (decern).
3. Build a small demo around capability issuance, delegated action, MCP gateway/service enforcement, Soulverse-style pre-execution validation, and verifiable receipt.
4. Treat APS, Agent-Safe Pipeline, SIQ Agent Security, AgentValet, Soulverse, and Bindu as the clearest near-term authority/platform bridge narratives; Wirken and AIB as the gateway/broker bridge narratives; AgentNexus and Urbit as workflow/sovereign-compute bridge narratives; AgenticMail as transport; Hedera HCS/x402 as optional audit/payment; Airlock/Grantex/OpenA2A AIM as enterprise authorization/compliance patterns.
5. Track Bindu, Wirken, AIB, OpenA2A AIM, APS, Agent-Safe Pipeline, SIQ Agent Security, decern, AgentValet, ANS, Soulverse, MolTrust, AgentNexus, Kestrel, Airlock, AgenticMail, Hedera, Grantex, Attestix, Motebit, Credat, HelixID, IDProva, A2AL, Chorus, and Digital Bazaar during the next sweep.

> Full details, matrices, and strategic framing live in [the main report](/research/archon-competitive-analysis/). Change notes for this sweep are in the [2026-11-08 refresh](/research/archon-competitive-analysis/2026-11-08-refresh/).
