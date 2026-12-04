---
layout: page
title: Archon Competitive Analysis – Executive Summary
permalink: /research/archon-competitive-analysis/executive-summary/
---

# Executive Summary (2026-11-29)

**Bottom line:** The market keeps consolidating around **agent authority infrastructure**: identity, scoped delegation, gateway/MCP enforcement, revocation, signed receipts, audit, transport, commerce, compliance, and sovereign compute. This cycle's headline: **Bindu fell for an eighth consecutive week (9966→9945★, -21) but pushed code on 2026-11-25 — the first push since 2026-09-06, ending the eleven-week commit stall** — while **Agent Passport System jumped 67→151★ (+84, forks 11→49) — the sharpest single-week move since tracking began** — and **Agent-Safe Pipeline posted a second consecutive decline (661→651★, -10)**. **Attestix's spike unwind decelerated sharply (620→616★, -4)**. MolTrust's AAE draft holds at -03 with API/pricing unchanged; a second MoltyCel standards repo (`aae-a2a-extension`) surfaced. Soulverse's named npm packages are 404 for an eighteenth consecutive week. IETF drafts: AAE -03, APS -04, ANS -00.

## Top Signals

1. **Bindu 9966→9945★ (-21) — eighth consecutive weekly star decline** (-18, -5, -21, -15, -17, -17, -17, -21; forks 664→663), **but the repo pushed 2026-11-25 — the first commit since 2026-09-06, ending the eleven-week stall.** The star bleed and the commit drought have decoupled: watch next cycle for which signal wins.
2. **Agent Passport System 67→151★ (+84 — sharpest jump since tracking began; forks 11→49), pushed 2026-11-29.** No corresponding discovery-sweep or standards signal explains the move (draft still -04); unverified whether organic discovery or a spike like Attestix's October surge. Watch next cycle for hold vs. unwind.
3. **Agent-Safe Pipeline 661→651★ (-10) — second consecutive decline** (pushed 2026-11-23). The launch-window spike continues to deflate.
4. **Attestix 620→616★ (-4) — spike unwind decelerating sharply** (from -48 last cycle, -17 before that); pushed 2026-11-26. Now -259 from the 875★ peak, approaching a floor.
5. **MolTrust: quiet cycle on standards/pricing.** API v2.5 healthy (2026-11-29 14:04 UTC); did:web resolves; `/pricing.html` line items unchanged from last week's expanded snapshot; AAE still -03. A second standards-adjacent org repo surfaced: `MoltyCel/aae-a2a-extension` (0★, created 2026-10-25, pushed 2026-11-24 — AAE extension profile for A2A with a two-agent reference implementation).
6. **Enterprise auth-stack cluster keeps compounding slowly:** Ianua 16→24★ (+8 in its first tracked week, pushed 2026-11-22); AIB 80→82★ (+2, pushed 2026-11-28); OpenA2A AIM 68→70★ (+2, pushed 2026-11-29); Wirken 219→221★ (+2, pushed 2026-11-29).
7. **Steady mid-tier movement:** ANP 1481→1488★ (pushed 2026-11-09); AgentConnect 359→360★; AgenticMail 257→260★ (pushed 2026-11-26); ANS impl flat 60★ / ans-spec 37→39★ (+2); SIQ 50→51★; didit 29→30★; decern flat at 14★ (pushed 2026-11-29); Urbit 3627→3632★ / vere flat 79★ (both pushed).
8. **Chancery flat at 26★, no push since 2026-07-21 — seventeenth consecutive stalled-push cycle** (still inactive).
9. **Soulverse's named npm SDK packages still 404** as of 2026-11-29 (eighteenth consecutive weekly check); `@nexionplatform/sdk` still 404. Brochure-stage institutional trust-protocol signal, not a verified decentralized DID root.
10. **Archon itself: flat at 8★** (pushed 2026-11-28).

## What This Means For Archon

- **Archon should be described as the sovereign root of authority for delegated agent action**, not merely as a DID stack.
- **Bindu's decline continues but the commit drought ended.** Eight consecutive weekly declines (-21 this week) alongside the first push in twelve weeks; the packaging/category lead persists, and the collaboration story (Bindu app rail + `did:cid` root authority) keeps getting easier to tell.
- **APS is the new velocity story — unverified.** +84★ in a week with forks 11→49 and a same-day push, but no standards or discovery-sweep driver observed. If it holds, APS reasserts the authority-layer benchmark position; if it unwinds like Attestix's October spike, it was noise. Either way the delegation-narrowing + receipt pattern keeps recruiting attention.
- **The spike names are still deflating.** Attestix (-4, decelerating sharply toward a floor), Agent-Safe Pipeline (-10, second consecutive decline), Bindu (-21, eighth week). The durable growers this cycle are the quiet infrastructure plays: Ianua (+8), the ANS spec repo (+2), AgenticMail (+3), Wirken (+2).
- **MolTrust is building standards-adjacent surface area quietly.** AAE -03 holding, pricing stable, and a second org repo (AAE-over-A2A extension profile) — the org is accumulating conformance/extension artifacts even in quiet cycles.
- **The next demo should prove delegated authority and receipts.** Example: controller grants capability → agent acts through an MCP gateway or paid API → verifier checks credential → signed receipt records allow/deny/execution/payment.

## Current Snapshot

| Project | Stars | Role | Current read |
|---------|-------|------|--------------|
|| Bindu | 9945 | Identity + A2A + auth + payments platform | Eighth consecutive star decline (-21); pushed 2026-11-25 — first push since 2026-09-06 (eleven-week stall ended); `did:bindu` appears platform-administered, not a decentralized root of authority |
|| Urbit | 3632 / 79 | Personal server OS + P2P network + Urbit ID | High-traction protocol/substrate incumbent; pushed 2026-11-28 / 2026-11-29 |
|| ANP | 1488 | Open agent communication protocol suite | High-visibility protocol/spec leader; pushed 2026-11-09 |
|| Attestix | 616 | Compliance + credentials + MCP | ⚠️ Spike unwind decelerating sharply (620→616★, -4); signed-evidence/governance framing; pushed 2026-11-26 |
|| Agent-Safe Pipeline | 651 | Authorization boundary / execution gating | ✅ 661→651★ (-10 — second consecutive decline); pushed 2026-11-23; installable execution-authority gateway; decision authority is a closed hosted service |
|| AgentConnect | 360 | ANP SDK / DID-WBA auth | Primary language Rust; pushed 2026-11-13 |
|| AgenticMail | 260 | Email/SMS/phone-call infra | Strongest adjacent transport traction; pushed 2026-11-26 |
|| Wirken | 221 | Enterprise agent gateway (channels, vault, sandbox, audit) | 219→221★ (+2); gateway-local guarantees, not portable identity; pushed 2026-11-29 |
|| MolTrust | N/A | Commercial trust infrastructure (identity, VC, reputation, mandates, audit) | Most mature centralized commercial rival; AAE draft holds at -03; pricing unchanged; new `aae-a2a-extension` org repo surfaced |
|| Agentic Identity Broker (AIB) | 82 | OAuth2/MCP delegation + consent broker | Zalando-incubated, internal production use claimed; 80→82★ (+2); operator/broker authority model; pushed 2026-11-28 |
|| OpenA2A AIM | 70 | Agent IAM (Ed25519 identity, capability grants, audit) | Front-runner of the agent-IAM cluster; 68→70★ (+2); pushed 2026-11-29 |
||| Ianua | 24 | Self-hosted IdP + access gateway | 16→24★ (+8 in first tracked week): per-agent key pairs, only-narrowing borrowed access, spend caps, fail-closed audit; created 2026-11-09, pushed 2026-11-22 |
||| ThunderID | 619 | LF-governed IAM stack (agents as first-class identities) | OAuth 2.1/OIDC/SAML/AuthZEN + OpenID4VCI/VP wallet bridge, MCP/A2A authz, PQ-safe; MOSIP/eSignet adopter; operator-run IdP root, not a DID method; v1.1.0 (2026-11-02) |
|| SIQ Agent Security | 51 | Agent/skill runtime authorization + enterprise control plane | 50→51★ (+1); pushed 2026-11-04 |
|| Agent Passport System | 151 | Delegation enforcement + signed receipts | Direct authority/receipt benchmark; 67→151★ (+84 — sharpest jump since tracking began, driver unverified), pushed 2026-11-29; IETF draft -04 (2026-09-28) |
|| decern | 14 | Deterministic authorization kernel + tamper-evident ledger | Flat at 14★, pushed 2026-11-29 |
|| Grantex | 34 | Delegated auth + commerce audit | High-signal authorization/commercial-action layer; flat at 34★, pushed 2026-11-27 |
|| Chancery | 26 | Agent IdP + MCP enforcement | Inactive: flat at 26★, no commit since 2026-07-21 (seventeenth stalled-push cycle) |
|| AgentValet | 2 | IGA + credential governance + MCP proxy | Flat at 2★; pushed 2026-11-28; enterprise governance benchmark: AIMS, SPIFFE, AuthZEN, CIBA |
|| Agent Name Service (ANS) | 60 / 39 | Naming registry + transparency log + trust index | Implementation repo flat at 60★, spec repo 37→39★ (+2); IETF-draft registry/SCITT-receipt pressure nearest Archon's registry layer; CA/DNS-anchored, not sovereign |
| AgentNexus | 10 | DID communication + workflow substrate | Collaboration/workflow watchlist item; no push since 2026-09-23 |
| Kestrel Sovereign | 9 | Sovereign agent framework | Adjacent pressure on portable identity + memory + governance narrative; pushed 2026-11-29 |
|| Hedera / did:hedera | 36 / 27 / 69 | DID method + agent/payment/audit substrate | Direct DID competitor and high-signal adjacent enterprise rail; Agent Kit pushed 2026-11-23 |
|| Soulverse | N/A | Agent governance + pre-execution validation | Institutional trust-protocol pressure; public SDK packages still 404 (eighteenth week); `did:soul` decentralization still future-considered |
| AIP | 14 | Identity + trust + messaging | Partial overlap; flat at 14★ |
| clawdentity | 9 | Messaging + identity fabric | Closest philosophical rival, slower recent movement |
|| Motebit | 7 | Sovereign runtime + receipts | Early but strategically relevant; pushed 2026-11-26 |
|| HelixID | 8 | DID/VC auth layer | Low traction, standards-aligned framing; pushed 2026-11-26 |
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
2. Publish direct comparisons covering `did:cid` vs APS gateway enforcement, `did:bindu`, Urbit ID/Azimuth, did:wba, `did:hedera`, enterprise IdP/IGA control planes (AgentValet, Ianua), and incumbent-backed MCP delegation brokers (Zalando AIB) — including installable gateway verdict services (Agent-Safe Pipeline, SIQ Agent Security) alongside kernels (decern).
3. Build a small demo around capability issuance, delegated action, MCP gateway/service enforcement, Soulverse-style pre-execution validation, and verifiable receipt.
4. Treat APS, Agent-Safe Pipeline, SIQ Agent Security, AgentValet, Soulverse, and Bindu as the clearest near-term authority/platform bridge narratives; Wirken, AIB, and Ianua as the gateway/broker/IdP bridge narratives; AgentNexus and Urbit as workflow/sovereign-compute bridge narratives; AgenticMail as transport; Hedera HCS/x402 as optional audit/payment; Airlock/Grantex/OpenA2A AIM as enterprise authorization/compliance patterns.
5. Track Bindu, Wirken, AIB, Ianua, OpenA2A AIM, ThunderID, APS, Agent-Safe Pipeline, SIQ Agent Security, decern, AgentValet, ANS, Soulverse, MolTrust, AgentNexus, Kestrel, Airlock, AgenticMail, Hedera, Grantex, Attestix, Motebit, Credat, HelixID, IDProva, A2AL, Chorus, and Digital Bazaar during the next sweep.

> Full details, matrices, and strategic framing live in [the main report](/research/archon-competitive-analysis/). Change notes for this sweep are in the [2026-11-29 refresh](/research/archon-competitive-analysis/2026-11-29-refresh/).
