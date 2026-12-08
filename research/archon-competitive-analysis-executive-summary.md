---
layout: page
title: Archon Competitive Analysis – Executive Summary
permalink: /research/archon-competitive-analysis/executive-summary/
---

# Executive Summary (2026-12-06)

**Bottom line:** The market keeps consolidating around **agent authority infrastructure**: identity, scoped delegation, gateway/MCP enforcement, revocation, signed receipts, audit, transport, commerce, compliance, and sovereign compute. This cycle's headline: **the APS spike is holding, not unwinding** (151→157★, +6; forks 49→63) while **Bindu's decline decelerated sharply (9945→9937★, -8 — ninth consecutive week, down from -21) with a second post-stall push on 2026-12-04**, and **ThunderID shipped stable v1.1.1 (2026-11-18) plus the v2.0.0-m2 milestone prerelease (2026-11-27) while gaining 619→628★ (+9)** — the foundation-governed IAM line is advancing. Agent-Safe Pipeline posted a third consecutive decline but nearly flat (651→650★, -1); Attestix's unwind continues at a slow bleed (616→611★, -5). MolTrust quiet: API v2.5 healthy, AAE still -03. Soulverse's named npm packages are 404 for a nineteenth consecutive week. IETF drafts: AAE -03, APS -04, ANS -00.

## Top Signals

1. **APS 151→157★ (+6; forks 49→63; pushed 2026-12-04).** Last week's +84 spike is holding rather than unwinding like Attestix's October surge — the authority-layer benchmark position is reasserting. Draft still -04.
2. **Bindu 9945→9937★ (-8) — ninth consecutive weekly decline but decelerating** (-18, -5, -21, -15, -17, -17, -17, -21, -8; forks 663→659), **with a second push (2026-12-04) since the eleven-week commit stall ended.** Activity resumed; the star bleed is slowing.
3. **ThunderID 619→628★ (+9; forks 413→429; pushed 2026-12-06): stable v1.1.1 shipped 2026-11-18 and the v2.0.0 milestone line advanced to m2 (tagged 2026-11-27).** The LF-governed, MOSIP/eSignet-backed agent-IAM stack is the most active institutional entrant in the set.
4. **Agent-Safe Pipeline 651→650★ (-1) — third consecutive decline, nearly flat** (pushed 2026-12-05). The launch-spike deflation has bottomed into a plateau.
5. **Attestix 616→611★ (-5) — spike unwind continues at a slow bleed**; pushed 2026-12-06. Now -264 from the 875★ peak.
6. **MolTrust: quiet cycle.** API v2.5 healthy (2026-12-06 14:02 UTC); did:web resolves; `/pricing` still 403 with browser UA, `/pricing.html` still 200; AAE still -03; `MoltyCel/moltrust-api` flat at 4★ (pushed 2026-12-06).
7. **Enterprise auth-stack cluster keeps compounding slowly:** AIB 82→86★ (+4, pushed 2026-12-06); OpenA2A AIM 70→72★ (+2, pushed 2026-12-05); Ianua 24→26★ (+2); Wirken 221→222★ (+1, pushed 2026-12-05).
8. **Steady mid-tier movement:** ANP 1488→1494★ (pushed 2026-11-09); AgentConnect 360→361★; AgenticMail 260→264★; ANS impl 60→61★ / ans-spec flat 39★; decern flat 14★ (pushed 2026-12-03); SIQ flat 51★ (pushed 2026-12-01); Grantex flat 34★ (pushed 2026-12-04); Urbit flat 3632/79★ (both pushed).
9. **Chancery flat at 26★, no push since 2026-07-21 — eighteenth consecutive stalled-push cycle** (still inactive).
10. **Soulverse's named npm SDK packages still 404** as of 2026-12-06 (nineteenth consecutive weekly check); `@nexionplatform/sdk` still 404. Brochure-stage institutional trust-protocol signal, not a verified decentralized DID root.
11. **Archon itself: 8→9★** (pushed 2026-12-06).

## What This Means For Archon

- **Archon should be described as the sovereign root of authority for delegated agent action**, not merely as a DID stack.
- **APS holding its spike matters more than the spike itself.** A second week of growth (plus forks 49→63) says the delegation-narrowing + receipt pattern is recruiting durable attention, not just launch-window noise. Archon needs its own equally legible authority/receipt story.
- **ThunderID is the institutional pacing threat.** Foundation governance, national-ID-scale adopters (MOSIP/eSignet 2.0), weekly releases, and an advancing v2.0.0 line — the "enterprise IAM absorbs agents" path is shipping on schedule. Its OpenID4VCI/VP bridge remains the concrete `did:cid` interop point.
- **Bindu's bleed decelerated and commits resumed.** Nine consecutive declines but the slope halved and the repo is active again; the packaging/category lead persists, and the collaboration story (Bindu app rail + `did:cid` root authority) keeps getting easier to tell.
- **The spike names have all normalized.** Attestix (-5, bleeding toward a floor), Agent-Safe Pipeline (-1, plateaued), Bindu (-8, decelerating). The durable growers this cycle are the quiet infrastructure plays: ThunderID (+9), APS (+6), AIB (+4), AgenticMail (+4), Ianua (+2), OpenA2A AIM (+2).
- **The next demo should prove delegated authority and receipts.** Example: controller grants capability → agent acts through an MCP gateway or paid API → verifier checks credential → signed receipt records allow/deny/execution/payment.

## Current Snapshot

| Project | Stars | Role | Current read |
|---------|-------|------|--------------|
| Bindu | 9937 | Identity + A2A + auth + payments platform | Ninth consecutive star decline (-8, decelerating); pushed 2026-12-04 — second push since the eleven-week stall ended; `did:bindu` appears platform-administered, not a decentralized root of authority |
| Urbit | 3632 / 79 | Personal server OS + P2P network + Urbit ID | High-traction protocol/substrate incumbent; pushed 2026-12-03 / 2026-12-05 |
| ANP | 1494 | Open agent communication protocol suite | High-visibility protocol/spec leader; pushed 2026-11-09 |
| ThunderID | 628 | LF-governed IAM stack (agents as first-class identities) | OAuth 2.1/OIDC/SAML/AuthZEN + OpenID4VCI/VP wallet bridge, MCP/A2A authz, PQ-safe; MOSIP/eSignet adopter; 619→628★ (+9); stable v1.1.1 (2026-11-18), v2.0.0-m2 tagged 2026-11-27; operator-run IdP root, not a DID method |
| Attestix | 611 | Compliance + credentials + MCP | ⚠️ Spike unwind continues (616→611★, -5); signed-evidence/governance framing; pushed 2026-12-06 |
| Agent-Safe Pipeline | 650 | Authorization boundary / execution gating | ✅ 651→650★ (-1 — third consecutive decline, nearly flat); pushed 2026-12-05; installable execution-authority gateway; decision authority is a closed hosted service |
| AgentConnect | 361 | ANP SDK / DID-WBA auth | Primary language Rust; pushed 2026-11-13 |
| AgenticMail | 264 | Email/SMS/phone-call infra | Strongest adjacent transport traction; pushed 2026-11-26 |
| Wirken | 222 | Enterprise agent gateway (channels, vault, sandbox, audit) | 221→222★ (+1); gateway-local guarantees, not portable identity; pushed 2026-12-05 |
| MolTrust | N/A | Commercial trust infrastructure (identity, VC, reputation, mandates, audit) | Most mature centralized commercial rival; AAE draft holds at -03; API/pricing unchanged |
| Agent Passport System | 157 | Delegation enforcement + signed receipts | Direct authority/receipt benchmark; 151→157★ (+6 — spike holding; forks 49→63), pushed 2026-12-04; IETF draft -04 (2026-09-28) |
| Agentic Identity Broker (AIB) | 86 | OAuth2/MCP delegation + consent broker | Zalando-incubated, internal production use claimed; 82→86★ (+4); operator/broker authority model; pushed 2026-12-06 |
| OpenA2A AIM | 72 | Agent IAM (Ed25519 identity, capability grants, audit) | Front-runner of the agent-IAM cluster; 70→72★ (+2); pushed 2026-12-05 |
| Ianua | 26 | Self-hosted IdP + access gateway | 24→26★ (+2): per-agent key pairs, only-narrowing borrowed access, spend caps, fail-closed audit; created 2026-11-09, pushed 2026-11-22 |
| SIQ Agent Security | 51 | Agent/skill runtime authorization + enterprise control plane | Flat at 51★; pushed 2026-12-01 |
| decern | 14 | Deterministic authorization kernel + tamper-evident ledger | Flat at 14★, pushed 2026-12-03 |
| Grantex | 34 | Delegated auth + commerce audit | High-signal authorization/commercial-action layer; flat at 34★, pushed 2026-12-04 |
| Chancery | 26 | Agent IdP + MCP enforcement | Inactive: flat at 26★, no commit since 2026-07-21 (eighteenth stalled-push cycle) |
| AgentValet | 2 | IGA + credential governance + MCP proxy | Flat at 2★; pushed 2026-11-28; enterprise governance benchmark: AIMS, SPIFFE, AuthZEN, CIBA |
| Agent Name Service (ANS) | 61 / 39 | Naming registry + transparency log + trust index | Implementation repo 60→61★ (+1), spec repo flat at 39★; IETF-draft registry/SCITT-receipt pressure nearest Archon's registry layer; CA/DNS-anchored, not sovereign |
| Grove Research / Delvetown | 11 / 3 | Agent society platform + agent↔principal attribution spec (ident.link) + private agent memory (atproto Spaces) | 🆕 First atproto-native agent stack tracked; ident.link explicitly informational (no authorization); Spaces ACL'd, not E2EE; at_mcp pushed 2026-12-08 |
| AgentNexus | 10 | DID communication + workflow substrate | Collaboration/workflow watchlist item; no push since 2026-09-23 |
| Kestrel Sovereign | 9 | Sovereign agent framework | Adjacent pressure on portable identity + memory + governance narrative; pushed 2026-12-06 |
| Hedera / did:hedera | 36 / 27 / 69 | DID method + agent/payment/audit substrate | Direct DID competitor and high-signal adjacent enterprise rail; Agent Kit pushed 2026-11-23 |
| Soulverse | N/A | Agent governance + pre-execution validation | Institutional trust-protocol pressure; public SDK packages still 404 (nineteenth week); `did:soul` decentralization still future-considered |
| AIP | 14 | Identity + trust + messaging | Partial overlap; flat at 14★ |
| clawdentity | 9 | Messaging + identity fabric | Closest philosophical rival, slower recent movement |
| Motebit | 7 | Sovereign runtime + receipts | Early but strategically relevant; pushed 2026-12-06 |
| HelixID | 8 | DID/VC auth layer | Low traction, standards-aligned framing; pushed 2026-12-01 |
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
2. Publish direct comparisons covering `did:cid` vs APS gateway enforcement, `did:bindu`, Urbit ID/Azimuth, did:wba, `did:hedera`, enterprise IdP/IGA control planes (AgentValet, Ianua, ThunderID), and incumbent-backed MCP delegation brokers (Zalando AIB) — including installable gateway verdict services (Agent-Safe Pipeline, SIQ Agent Security) alongside kernels (decern).
3. Build a small demo around capability issuance, delegated action, MCP gateway/service enforcement, Soulverse-style pre-execution validation, and verifiable receipt.
4. Treat APS, Agent-Safe Pipeline, SIQ Agent Security, AgentValet, Soulverse, and Bindu as the clearest near-term authority/platform bridge narratives; ThunderID, Wirken, AIB, and Ianua as the gateway/broker/IdP bridge narratives; AgentNexus and Urbit as workflow/sovereign-compute bridge narratives; AgenticMail as transport; Hedera HCS/x402 as optional audit/payment; Airlock/Grantex/OpenA2A AIM as enterprise authorization/compliance patterns.
5. Track Bindu, Wirken, AIB, Ianua, OpenA2A AIM, ThunderID, APS, Agent-Safe Pipeline, SIQ Agent Security, decern, AgentValet, ANS, Grove Research / Delvetown (at_mcp + ident.link), Soulverse, MolTrust, AgentNexus, Kestrel, Airlock, AgenticMail, Hedera, Grantex, Attestix, Motebit, Credat, HelixID, IDProva, A2AL, Chorus, and Digital Bazaar during the next sweep.

> Full details, matrices, and strategic framing live in [the main report](/research/archon-competitive-analysis/). Change notes for this sweep are in the [2026-12-06 refresh](/research/archon-competitive-analysis/2026-12-06-refresh/).
