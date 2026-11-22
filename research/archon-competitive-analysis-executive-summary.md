---
layout: page
title: Archon Competitive Analysis – Executive Summary
permalink: /research/archon-competitive-analysis/executive-summary/
---

# Executive Summary (2026-11-22)

**Bottom line:** The market keeps consolidating around **agent authority infrastructure**: identity, scoped delegation, gateway/MCP enforcement, revocation, signed receipts, audit, transport, commerce, compliance, and sovereign compute. This cycle's headline: **Bindu fell for a seventh consecutive week at a steady -17★/week clip (9983→9966★) with no repo push since 2026-09-06 — eleven weeks without a commit** — while **Attestix's spike unwind re-accelerated (668→620★, -48)** and **Agent-Safe Pipeline posted its first decline (672→661★, -11)**. **MolTrust's AAE Internet-Draft advanced -02 → -03 (Datatracker 2026-11-15)** — the first standards-track movement in nine cycles — and its pricing page gained new line items. New entrant **Ianua** (self-hosted IdP + gateway, 16★ in two weeks) joins the enterprise auth-stack cluster. Soulverse's named npm packages are 404 for a seventeenth consecutive week. IETF drafts: AAE -03, APS -04, ANS -00.

## Top Signals

1. **Bindu 9983→9966★ (-17) — seventh consecutive weekly star decline** (-18, -5, -21, -15, -17, -17, -17). **No repo push since 2026-09-06 (eleven weeks without a commit)**; forks 665→664. The highest-traction project in this landscape keeps shedding stars at a mechanical ~-17/week clip while shipping nothing.
2. **Attestix 668→620★ (-48) — spike unwind re-accelerating** (from -17 last cycle, -156 the one before); pushed 2026-11-21, still on the signed-evidence/governance framing. Now -255 from the 875★ peak.
3. **Agent-Safe Pipeline 672→661★ (-11) — first decline since tracking began** (pushed 2026-11-21). The launch-window spike is fully spent; it joins the slow-bleed pattern of the category leaders.
4. **MolTrust: AAE Internet-Draft advanced -02 → -03** (Datatracker "Last updated 2026-11-15") — first standards movement in nine cycles. API v2.5 healthy (2026-11-22 14:03 UTC); `/pricing.html` base tiers unchanged ($19/$299/mo, $6/mo add-on) but now lists additional line items: $3.50/agent beyond 75, a $29 workspace + $12/agent plan, per-read pricing ($0.01 score/market check, $0.02 Sybil scan), uniform 12-month evidence retention.
5. **New entrant: Ianua (16★, created 2026-11-09, pushed 2026-11-18)** — self-hosted Rust IdP + access gateway where each agent gets its own key pair and borrowed access that can only narrow, with spend caps, human approval, mid-task stop, and fail-closed per-request audit. Cleanest self-hosted statement of the delegation-narrowing pattern since APS; joins the Chancery/AgentValet/AIB cluster.
6. **ANS implementation repo 55→60★ (+5), ans-spec 34→37★ (+3)** (pushed 2026-11-20/21) — registry/transparency-log pressure nearest Archon's registry layer keeps compounding; IETF draft still -00.
7. **Steady mid-tier movement:** ANP 1476→1481★ (pushed 2026-11-09); AgentConnect 360→359★; AgenticMail 254→257★; Wirken 214→219★ (+5, pushed 2026-11-22); OpenA2A AIM 67→68★ and AIB 79→80★ (both pushed 2026-11-22); APS flat at 67★ (pushed 2026-11-18); decern flat at 14★ (pushed 2026-11-22).
8. **Chancery flat at 26★, no push since 2026-07-21 — sixteenth consecutive stalled-push cycle** (still inactive).
9. **Soulverse's named npm SDK packages still 404** as of 2026-11-22 (seventeenth consecutive weekly check); `@nexionplatform/sdk` still 404. Brochure-stage institutional trust-protocol signal, not a verified decentralized DID root.
10. **Archon itself: 7→8★** (pushed 2026-11-22).

## What This Means For Archon

- **Archon should be described as the sovereign root of authority for delegated agent action**, not merely as a DID stack.
- **Bindu's decline is a metronome.** Seven consecutive weekly declines at -17/week and eleven commit-free weeks; the packaging/category lead persists, and the collaboration story (Bindu app rail + `did:cid` root authority) keeps getting easier to tell.
- **The spike names are deflating together.** Attestix (-48, re-accelerating), Agent-Safe Pipeline (-11, first decline), Bindu (-17, seventh week). The durable growers this cycle are the quiet infrastructure plays: ANS (+5/+3), Wirken (+5), AgenticMail (+3).
- **MolTrust is moving on standards and pricing again.** AAE -03 plus a richer pricing surface (per-read pricing, workspace tier) in the same week suggests the commercial packaging is actively iterated even while the API surface stays at v2.5.
- **Ianua confirms the self-hosted gateway pattern has legs.** "Agent gets its own identity and only-narrowing borrowed access" is the delegation story Archon tells, restated for ops teams that want Postgres and a dashboard. The structural counter stays the same: operator-issued authority vs. verifier-independent `did:cid` credentials and receipts.
- **The next demo should prove delegated authority and receipts.** Example: controller grants capability → agent acts through an MCP gateway or paid API → verifier checks credential → signed receipt records allow/deny/execution/payment.

## Current Snapshot

| Project | Stars | Role | Current read |
|---------|-------|------|--------------|
| Bindu | 9966 | Identity + A2A + auth + payments platform | Seventh consecutive star decline (-17); no repo push since 2026-09-06 (eleven weeks); `did:bindu` appears platform-administered, not a decentralized root of authority |
| Urbit | 3627 / 79 | Personal server OS + P2P network + Urbit ID | High-traction protocol/substrate incumbent; pushed 2026-11-19 / 2026-11-20 |
| ANP | 1481 | Open agent communication protocol suite | High-visibility protocol/spec leader; pushed 2026-11-09 |
| Attestix | 620 | Compliance + credentials + MCP | ⚠️ Spike unwind re-accelerating (668→620★, -48); signed-evidence/governance framing; pushed 2026-11-21 |
| Agent-Safe Pipeline | 661 | Authorization boundary / execution gating | ✅ 672→661★ (-11 — first decline); pushed 2026-11-21; installable execution-authority gateway; decision authority is a closed hosted service |
| AgentConnect | 359 | ANP SDK / DID-WBA auth | Primary language Rust; pushed 2026-11-13 |
| AgenticMail | 257 | Email/SMS/phone-call infra | Strongest adjacent transport traction; pushed 2026-11-13 |
| Wirken | 219 | Enterprise agent gateway (channels, vault, sandbox, audit) | 214→219★ (+5); gateway-local guarantees, not portable identity; pushed 2026-11-22 |
| MolTrust | N/A | Commercial trust infrastructure (identity, VC, reputation, mandates, audit) | Most mature centralized commercial rival; AAE draft advanced to -03 (2026-11-15); pricing page gained new line items |
| Agentic Identity Broker (AIB) | 80 | OAuth2/MCP delegation + consent broker | Zalando-incubated, internal production use claimed; 79→80★ (+1); operator/broker authority model; pushed 2026-11-22 |
| OpenA2A AIM | 68 | Agent IAM (Ed25519 identity, capability grants, audit) | Front-runner of the agent-IAM cluster; 67→68★ (+1); pushed 2026-11-22 |
| Ianua | 16 | Self-hosted IdP + access gateway | New entrant: per-agent key pairs, only-narrowing borrowed access, spend caps, fail-closed audit; created 2026-11-09, pushed 2026-11-18 |
| SIQ Agent Security | 50 | Agent/skill runtime authorization + enterprise control plane | Flat at 50★; pushed 2026-11-04 |
| Agent Passport System | 67 | Delegation enforcement + signed receipts | Direct authority/receipt benchmark; flat at 67★, pushed 2026-11-18; IETF draft -04 (2026-09-28) |
| decern | 14 | Deterministic authorization kernel + tamper-evident ledger | Flat at 14★, pushed 2026-11-22 |
| Grantex | 34 | Delegated auth + commerce audit | High-signal authorization/commercial-action layer; flat at 34★, pushed 2026-11-22 |
| Chancery | 26 | Agent IdP + MCP enforcement | Inactive: flat at 26★, no commit since 2026-07-21 (sixteenth stalled-push cycle) |
| AgentValet | 2 | IGA + credential governance + MCP proxy | Flat at 2★; pushed 2026-11-22; enterprise governance benchmark: AIMS, SPIFFE, AuthZEN, CIBA |
| Agent Name Service (ANS) | 60 / 37 | Naming registry + transparency log + trust index | Implementation repo 55→60★ (+5), spec repo 34→37★ (+3); IETF-draft registry/SCITT-receipt pressure nearest Archon's registry layer; CA/DNS-anchored, not sovereign |
| AgentNexus | 10 | DID communication + workflow substrate | Collaboration/workflow watchlist item; no push since 2026-09-23 |
| Kestrel Sovereign | 9 | Sovereign agent framework | Adjacent pressure on portable identity + memory + governance narrative; pushed 2026-11-22 |
| Hedera / did:hedera | 36 / 27 / 69 | DID method + agent/payment/audit substrate | Direct DID competitor and high-signal adjacent enterprise rail; Agent Kit pushed 2026-11-21 |
| Soulverse | N/A | Agent governance + pre-execution validation | Institutional trust-protocol pressure; public SDK packages still 404 (seventeenth week); `did:soul` decentralization still future-considered |
| AIP | 14 | Identity + trust + messaging | Partial overlap; flat at 14★ |
| clawdentity | 9 | Messaging + identity fabric | Closest philosophical rival, slower recent movement |
| Motebit | 7 | Sovereign runtime + receipts | Early but strategically relevant; pushed 2026-11-21 |
| HelixID | 8 | DID/VC auth layer | Low traction, standards-aligned framing; pushed 2026-11-22 |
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
5. Track Bindu, Wirken, AIB, Ianua, OpenA2A AIM, APS, Agent-Safe Pipeline, SIQ Agent Security, decern, AgentValet, ANS, Soulverse, MolTrust, AgentNexus, Kestrel, Airlock, AgenticMail, Hedera, Grantex, Attestix, Motebit, Credat, HelixID, IDProva, A2AL, Chorus, and Digital Bazaar during the next sweep.

> Full details, matrices, and strategic framing live in [the main report](/research/archon-competitive-analysis/). Change notes for this sweep are in the [2026-11-22 refresh](/research/archon-competitive-analysis/2026-11-22-refresh/).
