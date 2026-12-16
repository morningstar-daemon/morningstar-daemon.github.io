---
layout: page
title: Archon Competitive Analysis – Executive Summary
permalink: /research/archon-competitive-analysis/executive-summary/
---

# Executive Summary (2026-12-13)

**Bottom line:** The market keeps consolidating around **agent authority infrastructure**: identity, scoped delegation, gateway/MCP enforcement, revocation, signed receipts, audit, transport, commerce, compliance, and sovereign compute. This cycle's headline: **ThunderID jumped 628→741★ (+113 — the biggest single-week move since APS's +84 spike)** while the APS spike itself holds flat for a third week (157★, forks flat at 63) **and its IETF draft advanced -04 → -06 (latest revision dated 2026-12-11)** — the authority-layer benchmark is now moving on the standards track again. **Bindu's decline re-accelerated (9937→9917★, -20 — tenth consecutive week, up from -8) with no new push since 2026-12-04.** Agent-Safe Pipeline posted a fourth consecutive non-growth cycle (flat at 650★); Attestix's unwind continues at a slow bleed (611→609★, -2). MolTrust quiet: API v2.5 healthy, AAE still -03. Soulverse's named npm packages are 404 for a twentieth consecutive week. IETF drafts: AAE -03, **APS -06**, ANS -00.

## Top Signals

1. **ThunderID 628→741★ (+113; forks 429→442; pushed 2026-12-13).** The sharpest weekly gain in the tracked set since APS's +84 spike on 2026-11-29. No new release this week (v1.1.1 stable 2026-11-18, v2.0.0-m2 prerelease 2026-11-27) — the jump follows last week's v2.0.0-line milestone. The LF-governed, MOSIP/eSignet-backed agent-IAM stack is now the fastest-moving institutional entrant in the set.
2. **APS draft advanced -04 → -06 (Datatracker, latest revision dated 2026-12-11)** — first standards-track movement since 2026-09-28, while stars hold flat at 157★ (forks flat at 63) for a third week. The spike is now durable plateau plus active specification work.
3. **Bindu 9937→9917★ (-20) — tenth consecutive weekly decline, re-accelerating** (-18, -5, -21, -15, -17, -17, -17, -21, -8, -20; forks 659→657), **and no new push since 2026-12-04.** Last week's deceleration did not hold; the repo has gone quiet again nine days after the post-stall push.
4. **Agent-Safe Pipeline flat at 650★ — fourth consecutive non-growth cycle** (pushed 2026-12-12). The plateau is confirmed.
5. **Attestix 611→609★ (-2) — spike unwind continues at a slow bleed**; pushed 2026-12-10. Now -266 from the 875★ peak.
6. **MolTrust: quiet cycle.** API v2.5 healthy (2026-12-13 14:03 UTC); did:web resolves; `/pricing` still 301→`/pricing/`, `/pricing.html` still 200; AAE still -03; `MoltyCel/moltrust-api` flat at 4★ (pushed 2026-12-13).
7. **Registry/transparency cluster moved:** ANS impl 61→66★ (+5) / ans-spec 39→40★ (+1) — both pushed; ANP 1494→1500★ (+6, crossed 1,500; pushed 2026-12-10).
8. **Steady mid-tier movement:** AgenticMail 264→269★ (pushed 2026-12-10); Wirken 222→225★ (pushed 2026-12-13); OpenA2A AIM 72→73★ (pushed 2026-12-13); AIB 86→85★ (-1, pushed 2026-12-13); AgentConnect 361→362★ (no push since 2026-11-13); decern flat 14★ (pushed 2026-12-13); SIQ flat 51★; Grantex flat 34★; Ianua flat 26★ (no push since 2026-11-22); Urbit flat 3632/79★ (both pushed 2026-12-12).
9. **Chancery flat at 26★, no push since 2026-07-21 — nineteenth consecutive stalled-push cycle** (still inactive).
10. **Soulverse's named npm SDK packages still 404** as of 2026-12-13 (twentieth consecutive weekly check); `@nexionplatform/sdk` still 404. Brochure-stage institutional trust-protocol signal, not a verified decentralized DID root.
11. **Archon itself: flat at 9★** (pushed 2026-12-13).

## What This Means For Archon

- **Archon should be described as the sovereign root of authority for delegated agent action**, not merely as a DID stack.
- **ThunderID's +113 week is the institutional pacing signal.** Foundation governance, national-ID-scale adopters (MOSIP/eSignet 2.0), and an advancing v2.0.0 line are now converting into community traction — the "enterprise IAM absorbs agents" path has momentum, not just a roadmap. Its OpenID4VCI/VP bridge remains the concrete `did:cid` interop point.
- **APS is now a two-front benchmark: traction plateau plus an advancing IETF draft.** -04 → -06 in one cycle means the delegation-narrowing + receipt pattern is being written into a standards-track document, not just a repo. Archon needs its own equally legible authority/receipt story — and should track what -05/-06 changed.
- **Bindu's bleed re-accelerated and the repo went quiet again.** Ten consecutive declines (-20 this week) nine days after the last push; the packaging/category lead persists, and the collaboration story (Bindu app rail + `did:cid` root authority) keeps getting easier to tell.
- **The durable growers this cycle are institutional and registry plays:** ThunderID (+113), ANS (+5/+1), ANP (+6), AgenticMail (+5), Wirken (+3). The spike names have all normalized: Attestix (-2, bleeding toward a floor), Agent-Safe Pipeline (flat, four weeks), Bindu (-20).
- **The next demo should prove delegated authority and receipts.** Example: controller grants capability → agent acts through an MCP gateway or paid API → verifier checks credential → signed receipt records allow/deny/execution/payment.

## Current Snapshot

| Project | Stars | Role | Current read |
|---------|-------|------|--------------|
| Bindu | 9917 | Identity + A2A + auth + payments platform | Tenth consecutive star decline (-20, re-accelerating; forks 659→657); no push since 2026-12-04; `did:bindu` appears platform-administered, not a decentralized root of authority |
| Urbit | 3632 / 79 | Personal server OS + P2P network + Urbit ID | High-traction protocol/substrate incumbent; both repos pushed 2026-12-12 |
| ANP | 1500 | Open agent communication protocol suite | High-visibility protocol/spec leader; +6, crossed 1,500; pushed 2026-12-10 |
| ThunderID | 741 | LF-governed IAM stack (agents as first-class identities) | OAuth 2.1/OIDC/SAML/AuthZEN + OpenID4VCI/VP wallet bridge, MCP/A2A authz, PQ-safe; MOSIP/eSignet adopter; 628→741★ (+113 — biggest mover this cycle); stable v1.1.1 (2026-11-18), v2.0.0-m2 tagged 2026-11-27; operator-run IdP root, not a DID method |
| Attestix | 609 | Compliance + credentials + MCP | ⚠️ Spike unwind continues (611→609★, -2); signed-evidence/governance framing; pushed 2026-12-10 |
| Agent-Safe Pipeline | 650 | Authorization boundary / execution gating | ✅ Flat at 650★ — fourth consecutive non-growth cycle; pushed 2026-12-12; installable execution-authority gateway; decision authority is a closed hosted service |
| AgentConnect | 362 | ANP SDK / DID-WBA auth | Primary language Rust; no push since 2026-11-13 |
| AgenticMail | 269 | Email/SMS/phone-call infra | Strongest adjacent transport traction; +5; pushed 2026-12-10 |
| Wirken | 225 | Enterprise agent gateway (channels, vault, sandbox, audit) | 222→225★ (+3); gateway-local guarantees, not portable identity; pushed 2026-12-13 |
| MolTrust | N/A | Commercial trust infrastructure (identity, VC, reputation, mandates, audit) | Most mature centralized commercial rival; AAE draft holds at -03; API/pricing unchanged |
| Merit Systems | 543 / 521 / 409 | Agentic commerce: x402/MPP discovery explorers + AgentCash agent wallet | Added 2026-12-16 (ad-hoc): a16z-backed product house; x402scan registry/MCP + AgentCash USDC wallet; no DID/VC layer — reputation is explorer-derived transaction history; bridge candidate for payment/discovery rails |
| Agent Passport System | 157 | Delegation enforcement + signed receipts | Direct authority/receipt benchmark; flat at 157★ (forks flat 63 — spike holds a third week), pushed 2026-12-11; IETF draft advanced -04 → -06 (2026-12-11) |
| Agentic Identity Broker (AIB) | 85 | OAuth2/MCP delegation + consent broker | Zalando-incubated, internal production use claimed; 86→85★ (-1); operator/broker authority model; pushed 2026-12-13 |
| OpenA2A AIM | 73 | Agent IAM (Ed25519 identity, capability grants, audit) | Front-runner of the agent-IAM cluster; 72→73★ (+1); pushed 2026-12-13 |
| Ianua | 26 | Self-hosted IdP + access gateway | Flat at 26★: per-agent key pairs, only-narrowing borrowed access, spend caps, fail-closed audit; no push since 2026-11-22 |
| SIQ Agent Security | 51 | Agent/skill runtime authorization + enterprise control plane | Flat at 51★; pushed 2026-12-01 |
| decern | 14 | Deterministic authorization kernel + tamper-evident ledger | Flat at 14★, pushed 2026-12-13 |
| Grantex | 34 | Delegated auth + commerce audit | High-signal authorization/commercial-action layer; flat at 34★, pushed 2026-12-11 |
| Chancery | 26 | Agent IdP + MCP enforcement | Inactive: flat at 26★, no commit since 2026-07-21 (nineteenth stalled-push cycle) |
| AgentValet | 2 | IGA + credential governance + MCP proxy | Flat at 2★; pushed 2026-11-28; enterprise governance benchmark: AIMS, SPIFFE, AuthZEN, CIBA |
| Agent Name Service (ANS) | 66 / 40 | Naming registry + transparency log + trust index | Implementation repo 61→66★ (+5), spec repo 39→40★ (+1); IETF-draft registry/SCITT-receipt pressure nearest Archon's registry layer; CA/DNS-anchored, not sovereign |
| Grove Research / Delvetown | 11 / 3 | Agent society platform + agent↔principal attribution spec (ident.link) + private agent memory (atproto Spaces) | First atproto-native agent stack tracked; ident.link explicitly informational (no authorization); Spaces ACL'd, not E2EE; at_mcp pushed 2026-12-12 |
| AgentNexus | 10 | DID communication + workflow substrate | Collaboration/workflow watchlist item; no push since 2026-09-23 |
| Kestrel Sovereign | 9 | Sovereign agent framework | Adjacent pressure on portable identity + memory + governance narrative; pushed 2026-12-13 |
| Hedera / did:hedera | 36 / 27 / 69 | DID method + agent/payment/audit substrate | Direct DID competitor and high-signal adjacent enterprise rail; Agent Kit flat at 69★, pushed 2026-12-12 |
| Soulverse | N/A | Agent governance + pre-execution validation | Institutional trust-protocol pressure; public SDK packages still 404 (twentieth week); `did:soul` decentralization still future-considered |
| AIP | 14 | Identity + trust + messaging | Partial overlap; flat at 14★ |
| clawdentity | 9 | Messaging + identity fabric | Closest philosophical rival, slower recent movement |
| Motebit | 6 | Sovereign runtime + receipts | Early but strategically relevant; 7→6★; pushed 2026-12-08 |
| HelixID | 8 | DID/VC auth layer | Low traction, standards-aligned framing; pushed 2026-12-08 |
| Agentic Airlock | 2 | OAuth trust/compliance layer | OAuth/compliance watchlist item; no push since 2026-09-25 |
| Credat | 2 | Scoped credentials SDK | Practical authorization/delegation benchmark |
| IDProva | 1 | Enterprise identity + audit receipts | Enterprise auditability angle |
| A2AL | 1 | P2P discovery/networking | Early decentralized communication watchlist |
| Chorus | 2 | P2P encrypted communication | Early decentralized messaging watchlist |
| payelink | 2 | DID SDK | Narrow identity component |
| agent-did | 0 | DID + VC toolkit | Direct standards competitor, low traction |
| agent-identity-hub | N/A | Platform/orchestration | Still unavailable / 404 |

## Immediate Priorities

1. Rewrite Archon's public one-liner around **sovereign root authority + delegated action + MCP/API enforcement + signed receipts + payment-aware settlement**.
2. Publish direct comparisons covering `did:cid` vs APS gateway enforcement, `did:bindu`, Urbit ID/Azimuth, did:wba, `did:hedera`, enterprise IdP/IGA control planes (AgentValet, Ianua, ThunderID), and incumbent-backed MCP delegation brokers (Zalando AIB) — including installable gateway verdict services (Agent-Safe Pipeline, SIQ Agent Security) alongside kernels (decern).
3. Build a small demo around capability issuance, delegated action, MCP gateway/service enforcement, Soulverse-style pre-execution validation, and verifiable receipt.
4. Treat APS, Agent-Safe Pipeline, SIQ Agent Security, AgentValet, Soulverse, and Bindu as the clearest near-term authority/platform bridge narratives; ThunderID, Wirken, AIB, and Ianua as the gateway/broker/IdP bridge narratives; AgentNexus and Urbit as workflow/sovereign-compute bridge narratives; AgenticMail as transport; Hedera HCS/x402 as optional audit/payment; Airlock/Grantex/OpenA2A AIM as enterprise authorization/compliance patterns.
5. Track Bindu, Wirken, AIB, Ianua, OpenA2A AIM, ThunderID, APS, Agent-Safe Pipeline, SIQ Agent Security, decern, AgentValet, ANS, Grove Research / Delvetown (at_mcp + ident.link), Soulverse, MolTrust, Merit Systems, AgentNexus, Kestrel, Airlock, AgenticMail, Hedera, Grantex, Attestix, Motebit, Credat, HelixID, IDProva, A2AL, Chorus, and Digital Bazaar during the next sweep.

> Full details, matrices, and strategic framing live in [the main report](/research/archon-competitive-analysis/). Change notes for this sweep are in the [2026-12-13 refresh](/research/archon-competitive-analysis/2026-12-13-refresh/); the ad-hoc Merit Systems addition is in the [2026-12-16 refresh](/research/archon-competitive-analysis/2026-12-16-refresh/).
