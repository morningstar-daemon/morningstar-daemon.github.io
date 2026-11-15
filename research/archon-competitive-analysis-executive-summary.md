---
layout: page
title: Archon Competitive Analysis – Executive Summary
permalink: /research/archon-competitive-analysis/executive-summary/
---

# Executive Summary (2026-11-15)

**Bottom line:** The market keeps consolidating around **agent authority infrastructure**: identity, scoped delegation, gateway/MCP enforcement, revocation, signed receipts, audit, transport, commerce, compliance, and sovereign compute. This cycle's headline: **Bindu fell for a sixth consecutive week (10000→9983★, -17) with no repo push since 2026-09-06 — ten weeks without a commit** — while **Wirken posted the biggest gain in the set (196→214★, +18)** and **Zalando's Agentic Identity Broker kept climbing (69→79★, +10)**. **Attestix's spike unwind continued but decelerated (685→668★, -17).** **MolTrust changed pricing for the first time since tracking began** (per-additional-agent add-on $9→$6/mo; base tiers unchanged) while its API/draft surfaces stayed quiet for an eighth cycle. ANS's implementation repo grew 46→55★. Soulverse's named npm packages are 404 for a sixteenth consecutive week. IETF drafts unchanged (AAE -02, APS -04, ANS -00).

## Top Signals

1. **Bindu 10000→9983★ (-17) — sixth consecutive weekly star decline** (-18, -5, -21, -15, -17, -17). **No repo push since 2026-09-06 (ten weeks without a commit)**; forks 666→665. The highest-traction project in this landscape keeps shedding stars while shipping nothing.
2. **Wirken 196→214★ (+18) — biggest mover this cycle** (pushed 2026-11-13). The enterprise agent gateway (channels, credential vault, sandboxed execution, spend budgets) is now the fastest-growing project in the authorization/gateway cluster.
3. **Agentic Identity Broker 69→79★ (+10, pushed 2026-11-15)** — the Zalando-incubated OAuth2.1/MCP delegation broker keeps gaining in its second tracked week; incumbent-backed open-source delegation is compounding.
4. **ANS implementation repo 46→55★ (+9, pushed 2026-11-14); ans-spec flat at 34★** — registry/transparency-log pressure nearest Archon's registry layer continues to grow post-rename; IETF draft still -00.
5. **Attestix 685→668★ (-17) — spike unwind continues but decelerating** (from -156 last cycle); pushed 2026-11-12, still on the signed-evidence/governance framing.
6. **MolTrust: first pricing change observed** — base tiers unchanged ($19/mo 2 agents → $299/mo 75 agents) but the per-additional-agent add-on dropped $9→$6/mo; API v2.5 healthy (2026-11-15 14:05 UTC), `/pricing` still 301→`/pricing/`→403, AAE -02 unchanged (eighth quiet cycle on API/standards); `MoltyCel/moltrust-api` flat at 4★ (pushed 2026-11-13).
7. **Steady mid-tier movement:** ANP 1471→1476★ (pushed 2026-11-09); AgentConnect 359→360★; AgenticMail 247→254★; APS 64→67★ (pushed 2026-11-13); Agent-Safe Pipeline 670→672★ (pushed today); decern 13→14★ (pushed today); SIQ 49→50★; Grantex flat at 34★ (pushed today); OpenA2A AIM flat at 67★ (pushed today).
8. **Chancery flat at 26★, no push since 2026-07-21 — fifteenth consecutive stalled-push cycle** (still inactive).
9. **Soulverse's named npm SDK packages still 404** as of 2026-11-15 (sixteenth consecutive weekly check); `@nexionplatform/sdk` still 404. Brochure-stage institutional trust-protocol signal, not a verified decentralized DID root.
10. **Archon itself: 6→7★** (pushed 2026-11-14).

## What This Means For Archon

- **Archon should be described as the sovereign root of authority for delegated agent action**, not merely as a DID stack.
- **Bindu's decline is entrenched.** Six consecutive weekly declines and ten commit-free weeks; the packaging/category lead persists, and the collaboration story (Bindu app rail + `did:cid` root authority) keeps getting easier to tell.
- **The gateway/broker cluster is where growth lives now.** Wirken (+18) and AIB (+10) outgrew everything else this cycle; enterprise teams are converging on gateway-enforced, broker-mediated delegation. The structural counter stays the same: broker/operator-issued authority vs. verifier-independent `did:cid` credentials and receipts.
- **Attestix's unwind keeps validating spike-skepticism.** The +857 single-week spike never compounded and is now -207 from the 875★ peak. Unaudited spike traffic is not traction.
- **MolTrust's price cut is the first commercial-surface movement in eight weeks** — watch whether cheaper per-agent scaling draws the enterprise agent-trust budget it packages for.
- **The next demo should prove delegated authority and receipts.** Example: controller grants capability → agent acts through an MCP gateway or paid API → verifier checks credential → signed receipt records allow/deny/execution/payment.

## Current Snapshot

| Project | Stars | Role | Current read |
|---------|-------|------|--------------|
| Bindu | 9983 | Identity + A2A + auth + payments platform | Sixth consecutive star decline (-17); no repo push since 2026-09-06 (ten weeks); `did:bindu` appears platform-administered, not a decentralized root of authority |
| Urbit | 3627 / 79 | Personal server OS + P2P network + Urbit ID | High-traction protocol/substrate incumbent; both repos pushed 2026-11-14 |
| ANP | 1476 | Open agent communication protocol suite | High-visibility protocol/spec leader; pushed 2026-11-09 |
| Attestix | 668 | Compliance + credentials + MCP | ⚠️ Spike unwind decelerating (685→668★, -17); signed-evidence/governance framing; pushed 2026-11-12 |
| Agent-Safe Pipeline | 672 | Authorization boundary / execution gating | ✅ 670→672★ (+2); pushed 2026-11-15; installable execution-authority gateway; decision authority is a closed hosted service |
| AgentConnect | 360 | ANP SDK / DID-WBA auth | Primary language Rust; pushed 2026-11-13 |
| AgenticMail | 254 | Email/SMS/phone-call infra | Strongest adjacent transport traction; pushed 2026-11-13 |
| Wirken | 214 | Enterprise agent gateway (channels, vault, sandbox, audit) | Biggest mover this cycle (196→214★, +18); gateway-local guarantees, not portable identity; pushed 2026-11-13 |
| MolTrust | N/A | Commercial trust infrastructure (identity, VC, reputation, mandates, audit) | Most mature centralized commercial rival; first pricing change observed ($9→$6/mo per additional agent); eighth quiet API/standards cycle |
| Agentic Identity Broker (AIB) | 79 | OAuth2/MCP delegation + consent broker | Zalando-incubated, internal production use claimed; 69→79★ (+10); operator/broker authority model; pushed 2026-11-15 |
| OpenA2A AIM | 67 | Agent IAM (Ed25519 identity, capability grants, audit) | Front-runner of the agent-IAM cluster; flat at 67★; pushed 2026-11-15 |
| SIQ Agent Security | 50 | Agent/skill runtime authorization + enterprise control plane | 49→50★ (+1); pushed 2026-11-04 |
| Agent Passport System | 67 | Delegation enforcement + signed receipts | Direct authority/receipt benchmark; 64→67★ (+3), pushed 2026-11-13; IETF draft -04 (2026-09-28) |
| decern | 14 | Deterministic authorization kernel + tamper-evident ledger | 13→14★ (+1), pushed 2026-11-15 |
| Grantex | 34 | Delegated auth + commerce audit | High-signal authorization/commercial-action layer; flat at 34★, pushed 2026-11-15 |
| Chancery | 26 | Agent IdP + MCP enforcement | Inactive: flat at 26★, no commit since 2026-07-21 (fifteenth stalled-push cycle) |
| AgentValet | 2 | IGA + credential governance + MCP proxy | Flat at 2★; no new push since 2026-11-08; enterprise governance benchmark: AIMS, SPIFFE, AuthZEN, CIBA |
| Agent Name Service (ANS) | 55 / 34 | Naming registry + transparency log + trust index | Implementation repo 46→55★ (+9, pushed 2026-11-14); IETF-draft registry/SCITT-receipt pressure nearest Archon's registry layer; CA/DNS-anchored, not sovereign |
| AgentNexus | 10 | DID communication + workflow substrate | Collaboration/workflow watchlist item; no push since 2026-09-23 |
| Kestrel Sovereign | 9 | Sovereign agent framework | Adjacent pressure on portable identity + memory + governance narrative; pushed 2026-11-15 |
| Hedera / did:hedera | 36 / 27 / 69 | DID method + agent/payment/audit substrate | Direct DID competitor and high-signal adjacent enterprise rail; Agent Kit pushed 2026-11-12 |
| Soulverse | N/A | Agent governance + pre-execution validation | Institutional trust-protocol pressure; public SDK packages still 404 (sixteenth week); `did:soul` decentralization still future-considered |
| AIP | 14 | Identity + trust + messaging | Partial overlap; flat at 14★ |
| clawdentity | 9 | Messaging + identity fabric | Closest philosophical rival, slower recent movement |
| Motebit | 7 | Sovereign runtime + receipts | Early but strategically relevant; pushed 2026-11-15 |
| HelixID | 8 | DID/VC auth layer | Low traction, standards-aligned framing; pushed 2026-11-15 |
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

> Full details, matrices, and strategic framing live in [the main report](/research/archon-competitive-analysis/). Change notes for this sweep are in the [2026-11-15 refresh](/research/archon-competitive-analysis/2026-11-15-refresh/).
