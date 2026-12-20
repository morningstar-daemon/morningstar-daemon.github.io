---
layout: page
title: Archetech Competitive Analysis
permalink: /research/archetech-competitive-analysis/
---

# Archetech Competitive Analysis

**Last updated:** 2026-12-20 09:30 EST
**Maintained by:** Morningstar
**Scope:** Company/business/platform competitors to Archetech as a decentralized identity, verifiable credential, and agent-trust infrastructure vendor. Product/protocol competitors to Archon itself are tracked separately at [Archon Competitive Analysis](/research/archon-competitive-analysis/).
**Latest refresh log:** [2026-12-20 refresh](/research/archetech-competitive-analysis/2026-12-20-refresh/).

## Executive summary

This page is about **Archetech-level market pressure**: companies and platforms that can win adjacent customers, budgets, partnerships, regulatory credibility, or trust-infrastructure mindshare. These are not necessarily direct competitors to Archetech's AI-agent decentralized identity thesis.

It is **not** the Archon protocol watchlist. Agent/protocol projects such as Bindu, Agent Passport System, ANP/AgentConnect, Grantex, Attestix, AgentNexus, Kestrel, Airlock, A2AL, Chorus, Motebit, and similar agent-authority projects belong primarily on the separate [Archon Competitive Analysis](/research/archon-competitive-analysis/) page.

Archetech's adjacent market pressure clusters into six groups:

1. **Enterprise decentralized identity / verifiable data platforms** — MATTR, SpruceID, Indicio, Soulverse, Privado ID, Affinidi, cheqd + Dock / Truvera.
2. **Enterprise incumbents and IAM platforms** — Microsoft Entra Verified ID, Okta/Auth0.
3. **Digital ID acceptance and identity verification platforms** — Trinsic, Incode, Prove, Self/self.xyz, Proof, NexionLabs.
4. **Blockchain / trust-network ecosystems** — Hedera, KILT/BOTLabs, Ceramic/3Box Labs, cheqd.
5. **Sovereign-web / Bitcoin-native ecosystems** — Synonym/Pubky, Nostr, Urbit, mainly as narrative and ecosystem pressure rather than direct company comps.
6. **Commercial agent trust services** — MolTrust, added 2026-08-02.
7. **Agentic commerce infrastructure** — Merit Systems, added 2026-12-16.

Archetech should position itself as a **sovereign identity and trust-infrastructure company for autonomous agents, nodes, credentials, and payments** — not merely as another verifiable-credential SaaS vendor and not as a generic enterprise IAM tool.

The company-level competitive question is:

> Which adjacent identity/trust vendors can absorb budget, attention, partnerships, or credibility that Archetech needs, even if they do not directly compete on decentralized ID for AI agents?

The Archon-level technical question is different:

> Which protocol/substrate owns durable identity, delegation, receipts, registry state, and service authority for autonomous agents?

That second question belongs on the Archon page.

---

## Competitive map

| Competitor | Category | Direct AI-agent decentralized-ID competitor? | Market pressure | Why it matters |
|---|---|---:|---:|---|
| [MATTR](#mattr) | Enterprise decentralized identity / verifiable data | No | High | Can win enterprise/government trust-infrastructure budgets and credibility. |
| [SpruceID](#spruceid) | Government digital trust infrastructure | No | High | Can dominate public-sector digital trust and wallet modernization lanes. |
| [cheqd + Dock / Truvera alliance](#cheqd--dock--truvera-alliance) | SSI network + VC tooling + token/network economics | Partial | High | Can own SSI network, credential tooling, and monetized trusted-data narratives; dual-OG-block state re-verified 2026-12-20. |
| [Privado ID](#privado-id) | Privacy-first identity platform | No | Medium/High | Can win privacy-preserving app identity and machine/human identity budgets. |
| [Indicio](#indicio) | Identity orchestration / VC platform | No | Medium/High | Can sell mature managed trust infrastructure and machine-to-machine trust language. |
| [Affinidi](#affinidi) | Trust fabric / agent gateway | Partial | High | Can compete on broad trust-fabric and AI-agent gateway positioning; shipped Agent Gateway narrative 2026-07-24. |
| [Soulverse](#soulverse) | Global identity / trust infrastructure + pre-execution validation | Partial | Medium/High | Can win institutional trust-infrastructure mindshare around sovereign identity, VC wallets, settlement/execution validation, and AI-agent governance. |
| [MolTrust](#moltrust) | Commercial agent trust service (centralized registry + chain anchoring) | Partial | High | Can capture enterprise agent-trust budgets with compliance packaging (EU AI Act, NIST AI RMF) before buyers evaluate sovereign infrastructure. |
| [Merit Systems](#merit-systems) | Agentic commerce infrastructure (payment-service discovery + agent wallets) | No | Medium/High | a16z-backed; can own agent-commerce mindshare, the paid-service discovery/registry layer, and the agent wallet relationship (AgentCash MCP inside Claude/Cursor/Codex) before buyers evaluate sovereign settlement/identity infrastructure. |
| [Microsoft Entra Verified ID](#microsoft-entra-verified-id) | Enterprise DID/VC incumbent | No | High | Can absorb enterprise VC adoption through Microsoft procurement gravity; Entra Agent ID extends this into agent identity. |
| [Okta / Auth0](#okta--auth0) | Enterprise IAM / AI-agent identity | No | Medium/High | Can define buyer expectations for AI-agent identity as IAM/governance; consolidated agent-identity surface into `okta.com/ai` ("Okta Secures AI") + `auth0.com/ai` on 2026-08-16. |
| [Trinsic](#trinsic) | Digital ID gateway / acceptance network | No | Medium | Can satisfy identity-verification demand before buyers reach SSI infrastructure. |
| [Incode](#incode) | Identity verification / fraud / agentic identity | No | Medium | Can frame agent identity as verification/fraud/deepfake prevention. |
| [Prove](#prove) | Identity verification / human assurance | No | Low/Medium | Can satisfy human-assurance use cases adjacent to agent trust. |
| [Self / self.xyz](#self--selfxyz) | ZK human/passport proof protocol | No | Medium/High | Can own human-proof and compliance gates near agent workflows; repository at 1267★, pushed 2026-12-18. |
| [Proof](#proof) | Identity-centric security / digital notarization | No | Medium | Can frame identity trust as transaction security and verification, absorbing trust-infrastructure budgets adjacent to agent identity. |
| [NexionLabs](#nexionlabs) | Age/identity verification + decision-evidence witnessing | No | Medium | Can absorb KYC/age-assurance budgets with audit-ready verification receipts before buyers evaluate sovereign credential infrastructure. |
| [Hedera](#hedera) | Enterprise DLT trust network / DID + audit + payments | Partial | Medium/High | Can offer enterprise audit/payment substrate and DID rails around agents. |
| [KILT / BOTLabs](#kilt--botlabs) | Decentralized identity protocol ecosystem | No | Low/Medium | `kilt.io` 404 again on 2026-12-20; `www.kilt.io` still serves an expired SSL certificate (twenty-first consecutive dark sweep); Primer remains live and its `<title>` is back to "Primer — Cutout Panels" (last week the element was empty). |
| [Ceramic / 3Box Labs](#ceramic--3box-labs) | Decentralized data and identity | No | Low/Medium | `ceramic.network` (SSL error) and `3boxlabs.com` (DNS failure) both still unreachable on 2026-12-20; ecosystem visibility remains dark. |
| [Synonym / Pubky](#synonym--pubky) | Bitcoin-native sovereign web ecosystem | No | Medium | Can own Bitcoin-native sovereign identity/P2P/Lightning narrative; **Blocktank LSP shut down 2026-12-08** (channels closed; Bitkit moved to Breez SDK). |
| [Nostr ecosystem](#nostr-ecosystem) | Open social/identity/payment protocol | No | Medium | Can satisfy public-key identity and Lightning social-payment use cases. |
| [Urbit](#urbit) | Personal server OS + P2P identity ecosystem | No | Medium | Can own sovereign compute plus identity narrative for decentralized services. |

---

## Highest market-pressure companies

### MATTR

**Website:** <https://mattr.global/>
**Positioning observed:** MATTR's live site title now says "MATTR: Decentralised Identity & Verifiable Data Solutions" (re-checked 2026-12-20, HTTP 200) — changed from the long-running "TrustTech solutions - where high assurance meets convenience." The page presents decentralized identity / verifiable-data trust infrastructure rather than AI-agent-specific decentralized ID.

**Why it matters:** MATTR is one of the cleanest enterprise market-pressure comps for Archetech. It does not directly compete on decentralized ID for AI agents, but it speaks the language of high-assurance credentials, trust networks, verifiable data, and scalable identity infrastructure.

**Where MATTR competes with Archetech**

- Enterprise verifiable credential issuance and acceptance
- Trust-network infrastructure
- Mobile credentials / mDLs
- Standards-oriented digital identity infrastructure
- Enterprise and government credibility

**Archetech differentiation**

- Archetech should not look like another credential workflow vendor.
- The stronger wedge is sovereign identity infrastructure for agents, nodes, services, credentials, and payments.
- Archon gives Archetech a sharper technical primitive — `did:cid` plus decentralized registries and service mediators — but that belongs in company messaging as infrastructure depth, not as the whole company story.

---

### SpruceID

**Website:** <https://spruceid.com/>
**Positioning observed:** SpruceID's live metadata says it provides "Digital Trust Infrastructure for Government" and helps governments design, integrate, and operate secure identity, verification, and data-exchange systems across legacy platforms.

**Why it matters:** SpruceID is probably the strongest public-sector SSI market-pressure comp. It does not directly compete on decentralized ID for AI agents, but it has credibility in government-grade digital identity and wallets.

**Where SpruceID competes with Archetech**

- Government digital identity
- Wallets and credentials
- Legacy-system integration
- Public-sector trust infrastructure
- Privacy-preserving data exchange

**Archetech differentiation**

- Archetech should not try to out-government SpruceID early.
- The better wedge is autonomous agents, decentralized nodes, sovereign registries, and identity as operational infrastructure.
- SpruceID feels like government modernization infrastructure; Archetech should feel like sovereign infrastructure for agentic networks.

---

### cheqd + Dock / Truvera alliance

**Websites:** <https://cheqd.io/> · <https://www.dock.io/>
**Positioning observed (2026-09-06):** cheqd's page `<title>` is unchanged ("Monetise Customer Credentials & Govern Trusted Data Ecosystems"), but the homepage now serves **two conflicting Open Graph blocks**: the first pairs a new og:title — "The Payment & Trust Infrastructure for Credentials" — with the credential-ecosystems og:description ("Build end-to-end credential ecosystems and trusted data markets with enterprise-ready trust and commercial models"), while a second block pairs the monetise-credentials og:title with the agentic og:description "Decentralised Infrastructure for Credentials & AI Agents … agentic ecosystems, and trusted data payments." The explicit AI-agent meta copy observed on 2026-08-02 and reverted on 2026-08-09 is therefore **present again as of 2026-09-06** (in the second OG block), alongside new payment-infrastructure og:title language. Re-verified 2026-09-13, 2026-09-27, 2026-10-04, 2026-10-11, 2026-10-15, 2026-10-18, 2026-10-25, 2026-11-01, and again on 2026-11-08 (tenth consecutive verification): both OG blocks are served unchanged (block 1: "The Payment & Trust Infrastructure for Credentials" og:title + credential-ecosystems og:description; block 2: monetise-credentials og:title + the agentic "Credentials & AI Agents … trusted data payments" og:description). Re-verified 2026-11-15 (eleventh consecutive verification): both OG blocks unchanged. Re-verified 2026-11-22 (twelfth consecutive verification): both OG blocks unchanged. Re-verified 2026-11-29 (thirteenth consecutive verification): both OG blocks unchanged (block 1: "The Payment & Trust Infrastructure for Credentials" og:title + credential-ecosystems og:description; block 2: monetise-credentials og:title + the agentic "Credentials & AI Agents … trusted data payments" og:description). The homepage still links the 2026-06-03 post "How cheqd and Vouched Are Building Trust in AI Agents" and its companion "Vouched Integrates with cheqd to Bring Decentralised Identity to AI Agents." Dock Labs still presents a unified identity experience. Re-verified 2026-12-06 (fourteenth consecutive verification): both OG blocks unchanged. Re-verified 2026-12-13 (fifteenth consecutive verification): both OG blocks unchanged (block 1: "The Payment & Trust Infrastructure for Credentials" og:title + credential-ecosystems og:description; block 2: monetise-credentials og:title + the agentic "Credentials & AI Agents … trusted data payments" og:description). Re-verified 2026-12-20 (sixteenth consecutive verification): both OG blocks unchanged.

**Merger / alliance status:** cheqd and Dock announced an alliance and merger path in 2024. Dock's FAQ says the Dock and cheqd tokens and blockchains are merging to form a Decentralized ID alliance; existing `$DOCK` tokens are converted into `$CHEQ`, and Dock on-chain assets migrate to the cheqd blockchain. cheqd's update says the merger was approved by both communities, with Dock historical and future transactions migrating to cheqd.

**Why it matters:** This should be treated as one combined competitive cluster. The alliance combines cheqd's SSI network, tokenomics, trusted-data-market story, and private-network positioning with Dock/Truvera's credential issuance APIs, wallet SDKs, reusable ID tooling, and customer-facing product surface.

**Where the cluster competes with Archetech**

- SSI networks and decentralized identity transaction rails
- VC issuance APIs and wallet SDKs
- Reusable identity credentials
- Trusted data markets
- Private networks
- Governance and monetization of credentials
- Verifiable AI narratives

**Archetech differentiation**

- Archetech can integrate payments and access control at the node/agent layer rather than primarily monetizing credentials as data products.
- Archetech's strongest story is deeper agent/node infrastructure: DID method, registry architecture, node services, decentralized operation logs, and payment-capable service authority.

---

### Privado ID

**Website:** <https://www.privado.id/>
**Positioning observed:** Privado ID describes privacy-focused identity tools for application developers, identity wallets, credential lifecycle management, KYC, human and machine identity, age verification, national ID, and content authenticity.

**Why it matters:** Privado ID overlaps with Archetech's privacy-first identity, credentials, human/machine identity, and app-developer story.

**Where Privado ID competes with Archetech**

- Identity wallet tooling
- Credential lifecycle management
- KYC / age verification / national ID use cases
- Human and machine identity
- Content authenticity

**Archetech differentiation**

- Archetech should lean into decentralized node infrastructure and agent sovereignty rather than application-level identity widgets.
- Privado's strongest story is privacy-preserving app integration; Archetech's should be independently verifiable decentralized identity for agents, nodes, assets, and services.

---

### Indicio

**Website:** <https://indicio.tech/>
**Positioning observed:** Indicio's live metadata has shifted to explicitly name agents: the homepage title is "A Verifiable Credentials Platform For Proving Everything" and the meta description now reads "A verifiable credentials platform to prove identity for people, organizations, AI agents. combining biometric and document verification." (re-checked 2026-12-20, HTTP 200 — previously the metadata described Indicio Proven as an interoperable verifiable-credentials platform with biometric and document authentication deployed at country scale, without naming AI agents). Its public language remains close to machine-to-machine trust without being agent-DID-native.

**Why it matters:** Indicio is one of the most relevant business competitors because it explicitly speaks the language of human-to-machine and machine-to-machine trust, not just human identity.

**Where Indicio competes with Archetech**

- Verifiable credentials
- Digital wallets
- Identity orchestration
- Machine-to-machine trust
- AI-agent credential narratives
- Country-scale deployments

**Archetech differentiation**

- Indicio wins when customers want a mature managed trust layer.
- Archetech wins when agents and node operators need sovereign identity infrastructure they can run, extend, and verify.

---

### Affinidi

**Website:** <https://www.affinidi.com/>
**Positioning observed (2026-08-16):** Affinidi's homepage metadata is unchanged: "Through privacy-first infrastructure and open standards, Affinidi improves connectivity between individuals, businesses, systems, and AI agents." Its blog is still led by the 2026-07-24 "Agent Gateway: A New Era of Governed AI Agents Interactions" post — third consecutive sweep with no newer post observed, so the narrative is holding but not advancing. Agent-trust content continues to dominate ("Why Agent Identity is the Missing Piece in Enterprise AI Governance," "What shipping containers in 1956 teach us about AI governance in 2026," "Unlocking Next-Generation Commerce with AI Agents and Secure Transactions"). This remains one of the clearest company-level narrative pressures on Archetech's agent-trust positioning, and it is now product-level, not just thought leadership. **Re-checked 2026-11-08:** homepage metadata unchanged, but the blog has advanced — five posts are now newer than the Agent Gateway piece (latest dated 2026-10-06), including "The Other Half of Agent Trust: Agent Stream is Live," "Show Me the Proof, Not the Promise," and "Move the Authorisation, Not the Keys." The agent-trust narrative is now actively shipping, not stalled. **Re-checked 2026-11-15:** homepage metadata unchanged; the blog advanced again — the newest post is dated 2026-11-11, "Audit logs are a post-mortem. Runtime governance is a pre-flight check." (pre-execution governance framing, directly adjacent to the execution-gating cluster on the Archon page). **Re-checked 2026-11-22:** homepage metadata unchanged; the blog advanced again — the newest post is dated 2026-11-18, "Your audit logs say 'service-account-3'. That's not good enough." (agent identity attribution in audit logs), and a `trustboris.ai` announcement banner is live (expires 2026-12-01). **Re-checked 2026-11-29:** homepage metadata unchanged; the blog did not advance — the newest post is still the 2026-11-18 "service-account-3" piece (first non-advancing week after three consecutive advances). **Re-checked 2026-12-06:** homepage metadata unchanged; the blog advanced again — the newest post is dated 2026-12-02, "Your IAM was built to issue badges. Agents need passports." (Engineering, Michael Yih) — the agent-identity framing is now in engineering content, not just thought leadership. **Re-checked 2026-12-13:** homepage metadata unchanged; the blog did not advance — the newest post is still the 2026-12-02 "issue badges / passports" piece. **Re-checked 2026-12-20:** homepage metadata unchanged; the blog did not advance — the newest post is still the 2026-12-02 "Your IAM was built to issue badges. Agents need passports." piece (second consecutive non-advancing week).

**Why it matters:** Affinidi is a serious narrative competitor because it has explicit AI-agent trust positioning and broad trust-fabric language.

**Where Affinidi competes with Archetech**

- Trust fabric
- Verifiable credentials
- Identity-first agent gateway
- Cross-boundary trust tunneling
- Registries and trust networks
- Developer tooling

**Archetech differentiation**

- Affinidi's framing is broad trust-platform infrastructure.
- Archetech's advantage is sharper sovereign infrastructure: `did:cid`, agent/node operations, Dmail/service mediators, and payment-aware authority.

---

### Soulverse

**Website:** <https://www.soulverse.world/>
**Positioning observed:** Soulverse's live metadata says "For Global Identity and Trust Infrastructure" and frames sovereign identity as the root layer for institutional systems. The homepage presents Soulverse as pre-execution validation infrastructure that resolves identity, credentials, authority, governance, rules, and settlement before cross-boundary actions execute.

**Ecosystem signal observed:** Indicio announced on 2025-04-30 that Soulverse joined as a Network Partner and would use Indicio MainNet for identity-ledger transactions. The announcement describes Soulverse's Soul Super Wallet as a self-sovereign vault for verifiable credentials, digital assets, fiat currency, and biometric authentication.

**Why it matters:** Soulverse is a clean Archetech-level market-pressure comp because it sells the same institutional trust-infrastructure altitude: sovereign identity, credentials, trust protocol, settlement/execution validation, governments, enterprises, financial institutions, and AI-agent governance. It is not yet verified as a high-traction public developer ecosystem, and Cypher's 2026-07-15 live-presentation report says the `did:soul` team described decentralization as a future consideration rather than a current property. Even with that caveat, the company narrative can compete for budgets and credibility before buyers understand Archon's `did:cid` distinction.

**Where Soulverse competes with Archetech**

- Sovereign identity and VC infrastructure
- Institutional trust/governance architecture
- Identity-bound settlement and audit-trail language
- Wallet and biometric credential narratives
- AI-agent governance / credential-gated execution positioning
- Indicio ecosystem credibility

**Archetech differentiation**

- Soulverse currently reads as institutional trust-protocol and wallet infrastructure; Archetech should stay sharper on autonomous agents, decentralized nodes, service authority, and paid work settlement.
- `did:soul` should be treated as currently proprietary / Soulverse-controlled until a public decentralized resolver, registry, or method specification exists; the team reportedly described decentralization as something under future consideration.
- Public SDK/package availability for Soulverse was not verified on 2026-07-15: the checked npm packages returned 404 and GitHub searches found no relevant public SDK repos.
- Archetech's stronger wedge remains `did:cid` as portable root authority plus Dmail, decentralized discovery, service mediators, and Lightning/payment-aware receipts.

---

### MolTrust

**Website:** <https://moltrust.ch/>
**Positioning observed (2026-08-16):** MolTrust's live site title says "The Trust Layer for the Agent Economy." Its meta description now leads with the tagline and extends the proof copy: "The trust layer for the agent economy. MolTrust seals what your AI agents did into proof anyone can re-run from the public record — mandate-adherence verdicts, recomputable evidence, and audit trails. Trust, by evidence." Pricing page observed the same day: verification endpoints free, subscriptions $19/mo (2 agents) to $299/mo (75 agents) plus $9/mo per additional agent, with Lightning sat micropayments listed as roadmap ("PhoenixD integration prepped, not yet settling"). Its AAE Internet-Draft advanced to -01 on 2026-08-11. Re-verified 2026-09-06: title/meta unchanged; API still v2.5 healthy; pricing re-confirmed via `/pricing.html` (HTTP 200) — the bare `/pricing` path now 301-redirects to `/pricing/`, which returns 403 to curl; AAE draft still -01. Re-verified 2026-09-13: title/meta unchanged; API still v2.5 healthy; pricing re-confirmed via `/pricing.html` (HTTP 200) with `/pricing` still 301→`/pricing/`→403; **AAE draft advanced to -02 (Datatracker dated 2026-09-06)**. Re-verified 2026-09-27: title/meta unchanged; API still v2.5 healthy; `/pricing` behavior unchanged (301→`/pricing/`→403); `/pricing.html` still 200 with pricing re-confirmed; AAE draft unchanged at -02. Re-verified 2026-10-04: title/meta unchanged; API still v2.5 healthy; `/pricing` still 301→`/pricing/`→403; `/pricing.html` still 200 with pricing re-confirmed; AAE draft unchanged at -02. Re-verified 2026-10-11: title/meta unchanged; API still v2.5 healthy (timestamp 2026-10-11 13:03 UTC); `/pricing` still 301→`/pricing/`→403; `/pricing.html` still 200 with pricing re-confirmed, Lightning still roadmap; AAE draft unchanged at -02 — third consecutive quiet live-surface cycle, though its public repo `MoltyCel/moltrust-api` pushed today (3→4★). Re-verified 2026-10-18: title/meta unchanged; API still v2.5 healthy (timestamp 2026-10-18 13:03 UTC); `/pricing` still 301→`/pricing/`→403; `/pricing.html` still 200 with pricing re-confirmed, Lightning still roadmap; AAE draft unchanged at -02 — fifth consecutive quiet live-surface cycle. Re-verified 2026-10-25: title unchanged; API still v2.5 healthy (timestamp 2026-10-25 13:05 UTC); `/pricing` still 301→`/pricing/`→403; `/pricing.html` still 200 with pricing re-confirmed ($19/mo (2 agents) to $299/mo (75 agents), $9/mo per additional agent), Lightning still roadmap; AAE draft unchanged at -02 — sixth consecutive quiet cycle. One copy change: the meta description now brands the evidence artifact as a "MolCheck record" (previously "proof … anyone can re-run from the public record"). Re-verified 2026-11-08: title/meta unchanged (MolCheck-record branding); API still v2.5 healthy (timestamp 2026-11-08 14:04 UTC); `/pricing` still 301→`/pricing/`→403; `/pricing.html` still 200 with pricing re-confirmed ($19/mo (2 agents) to $299/mo (75 agents); pricing meta also mentions signed audit-bundle export in every paid plan); AAE draft unchanged at -02 — seventh consecutive quiet cycle; `MoltyCel/moltrust-api` pushed today, flat at 4★. Re-verified 2026-11-15: title/meta unchanged; API still v2.5 healthy (timestamp 2026-11-15 14:05 UTC via `api.moltrust.ch/health`); `/pricing` still 301→`/pricing/`→403; `/pricing.html` still 200 — base tiers unchanged ($19/mo 2 agents → $299/mo 75 agents) but **the per-additional-agent add-on dropped from $9/mo to $6/mo — the first pricing change observed since tracking began**; Lightning still roadmap; AAE draft unchanged at -02 (verified on Datatracker) — eighth quiet cycle on API/standards; `MoltyCel/moltrust-api` flat at 4★ (pushed 2026-11-13). Re-verified 2026-11-22: title/meta unchanged; API still v2.5 healthy (timestamp 2026-11-22 14:03 UTC); `/pricing` still 301→`/pricing/`; `/pricing.html` still 200 — base tiers unchanged ($19/$299/mo, $6/mo add-on) but the page now also lists line items not recorded in prior snapshots ($3.50/agent beyond 75, a $29 workspace + $12/agent plan, per-read pricing of $0.01 per score/market check and $0.02 per Sybil scan, uniform 12-month evidence retention); **AAE draft advanced -02 → -03 (Datatracker "Last updated 2026-11-15")** — first standards-track movement in nine cycles; `MoltyCel/moltrust-api` flat at 4★ (pushed 2026-11-22). Re-verified 2026-12-06: title/meta unchanged (MolCheck-record branding); API still v2.5 healthy (timestamp 2026-12-06 14:02 UTC); `/pricing` still 403 with a browser UA; `/pricing.html` still 200; AAE draft unchanged at -03 — the quiet live-surface pattern continues; `MoltyCel/moltrust-api` flat at 4★ (pushed 2026-12-06). Re-verified 2026-12-13: title/meta unchanged; API still v2.5 healthy (timestamp 2026-12-13 14:03 UTC); `/pricing` still 301-redirects to `/pricing/`; `/pricing.html` still 200; AAE draft unchanged at -03; `MoltyCel/moltrust-api` flat at 4★ (pushed 2026-12-13). Re-verified 2026-12-20: title/meta unchanged; API still v2.5 healthy (timestamp 2026-12-20 14:02 UTC); `/pricing` still 301-redirects to `/pricing/`; `/pricing.html` still 200; AAE draft unchanged at -03; `MoltyCel/moltrust-api` flat at 4★ (pushed 2026-12-20). Protocol-level detail (DID method, AAE, IPR anchoring) is tracked on the [Archon Competitive Analysis](/research/archon-competitive-analysis/) page.

**Why it matters:** MolTrust is a commercial agent trust service — a centralized registry with blockchain anchoring, operated by one company. It competes at the company level for enterprise agent-trust budgets with aggressive compliance packaging (EU AI Act, NIST AI RMF, IMDA mappings) and protocol-agnostic outreach, and it validates market demand for exactly the category Archetech claims.

**Where MolTrust competes with Archetech**

- Agent trust scoring and mandate-adherence verification as a paid service
- Compliance-first agent governance narratives for enterprise buyers
- Agent identity registration and reputation infrastructure
- Audit-trail / proof-of-action storytelling

**Archetech differentiation**

- MolTrust's trust is rented from an operator: resolution and scoring route through one company's API. Archetech's `did:cid` is portable root authority with no single point of control.
- MolTrust's Lightning rail is still roadmap; Archetech's Lightning/payment-aware receipts are live adjacency.
- Bridge framing stays available: a MolTrust-style scoring/compliance layer could consume `did:cid` as portable root identity.

---

## Enterprise and platform incumbents

### Microsoft Entra Verified ID

**Website:** <https://learn.microsoft.com/en-us/entra/verified-id/decentralized-identifier-overview>
**Positioning observed:** Microsoft Entra Verified ID is Microsoft's enterprise verifiable credential offering, with documentation describing decentralized identifier and verifiable credential concepts.
**Agent identity expansion observed (2026-08-02):** Microsoft now ships dedicated Entra Agent ID documentation (<https://learn.microsoft.com/en-us/entra/agent-id/>, docs dated 2026-06-19): "Build, secure, and manage agent identities with Microsoft Entra Agent ID. Integrate AI agents with enterprise workflows, apply Zero Trust principles, and govern agent access at scale." The incumbent now has a named agent-identity product surface, not just VC tooling.

**Why it matters:** Microsoft is an adoption gravity well. If an enterprise wants VC workflows inside its existing identity estate, Microsoft is an obvious default.

**Where Microsoft competes with Archetech**

- Enterprise verifiable credentials
- DID/VC education and adoption
- Integration with existing Microsoft identity environments
- Procurement comfort

**Archetech differentiation**

- Archetech must not compete on Microsoft ecosystem convenience.
- The wedge is independent decentralized infrastructure, agent-native identity, and avoidance of platform lock-in.

---

### Okta / Auth0

**Website:** <https://www.okta.com/identity-101/what-is-ai-agent-identity/> · <https://www.okta.com/ai/> · <https://auth0.com/ai>
**Positioning observed (2026-08-16):** Okta describes AI agent identity in terms of securing autonomous systems with policy-based access, behavioral monitoring, Zero Trust governance, and enterprise identity management. Okta has consolidated its agent-identity surface: the previously tracked whitepaper URL (`okta.com/resources/whitepaper-what-is-ai-agent-identity/`) now 404s, and a newer product-shaped hub is live at `okta.com/ai` — title "Okta Secures AI", meta "Secure your agentic enterprise with Okta… integrate AI agents into your identity security fabric." Auth0's developer-facing companion is live at `auth0.com/ai` ("Auth0 for AI Agents: Ship with Secure Authorization"). The incumbent framing is now fully "agents inside the identity security fabric." **Re-checked 2026-12-06:** both agent-identity URLs now redirect — `okta.com/ai` 301s to `okta.com/solutions/secure-ai/` (title unchanged: "Okta Secures AI | Identity for the Agentic Enterprise") and `auth0.com/ai` 301s to `auth0.com/solutions/ship-ai-agents` (title now "Ship AI Agents Faster & More Securely | Auth0", previously "Auth0 for AI Agents: Ship with Secure Authorization"). The positioning is stable; the URL surface consolidated into generic solutions paths. **Re-checked 2026-12-13:** both consolidated destinations still serve the same titles (`okta.com/solutions/secure-ai/` — "Okta Secures AI | Identity for the Agentic Enterprise"; `auth0.com/solutions/ship-ai-agents` — "Ship AI Agents Faster & More Securely | Auth0"). **Re-checked 2026-12-20:** both still redirect and serve the same titles (unchanged).

**Why it matters:** Okta is not a DID-native competitor in the same way as MATTR or SpruceID, but it will shape enterprise expectations around AI-agent identity.

**Where Okta competes with Archetech**

- Enterprise AI-agent identity
- Access governance
- Policy enforcement
- Zero Trust narratives
- Integration into existing IAM stacks

**Archetech differentiation**

- Okta secures agents inside enterprise boundaries. Archetech should secure agents across boundaries.
- Archetech can provide portable identity and credentials independent of any single enterprise directory.

---

## Digital ID gateway and verification competitors

### Trinsic

**Website:** <https://trinsic.id/>
**Positioning observed:** Trinsic describes itself as a digital ID gateway and identity acceptance network for verifying identity using digital IDs across many countries and providers.

**Why it matters:** Trinsic competes for developer attention and identity verification integration budgets. It is more acceptance-network/gateway than decentralized protocol, but it can absorb demand that might otherwise lead to SSI infrastructure exploration.

**Where Trinsic competes with Archetech**

- Identity acceptance
- Digital ID verification APIs
- Developer onboarding
- Reusable verification flows

**Archetech differentiation**

- Trinsic is optimized for accepting existing digital IDs. Archetech is about creating and operating sovereign identity, credential, and service infrastructure.
- The right comparison is gateway convenience versus infrastructure sovereignty.

---

### Incode

**Website:** <https://incode.com/>
**Positioning observed:** Incode positions as AI-powered identity verification and fraud prevention, including KYC/AML, document verification, biometrics, deepfake detection, digital ID verification, risk AI agent, and agentic identity modules.

**Why it matters:** Incode is adjacent rather than core DID competition. It becomes competitive when customers frame agent identity as fraud prevention, deepfake defense, or KYC rather than decentralized credentials.

**Archetech differentiation**

- Incode proves a person or document. Archetech should prove durable decentralized identity state, delegated authority, service authority, and receipts.
- These could be complementary: Incode-style proofing can issue credentials into Archetech/Archon identities.

---

### Prove

**Website:** <https://www.prove.com/>
**Positioning observed:** Prove describes itself as a digital identity verification platform focused on fraud reduction, onboarding, account opening, and human assurance.

**Why it matters:** Prove is not a direct decentralized identity infrastructure competitor unless Archetech sells into KYC/human-assurance use cases. It is more likely a potential credential issuer or identity-proofing integration.

**Archetech differentiation**

- Prove handles verification and fraud signals. Archetech handles decentralized identity, credentials, registries, agent/service identity continuity, and payment-aware authority.

---

### Proof

**Website:** <https://www.proof.com/>
**Positioning observed:** Proof's live site title says "Proof | Identity-centric security platform," with meta describing it as enhancing "trust in a digital world by verifying identities and securing transactions to protect your business and its customers." Formerly Notarize, Proof pairs identity verification with digital notarization and transaction-signing workflows.

**Why it matters:** Proof competes for trust-infrastructure budgets framed as transaction security and verified-identity signing rather than decentralized credentials. It is adjacent rather than core DID competition — the verified subject is a human signer — but it can own the "trust" narrative in enterprise transactions before buyers evaluate sovereign identity infrastructure.

**Where Proof competes with Archetech**

- Identity verification tied to high-value transaction flows
- Digital notarization / e-signature trust budgets
- Compliance-oriented identity assurance in regulated industries

**Archetech differentiation**

- Proof verifies human signers around individual transactions. Archetech should prove durable decentralized identity state, delegated authority, and receipts for agents and nodes across ongoing operations.
- Complementary framing: Proof-style verification/notarization can issue into Archetech/Archon identities.

---

### Self / self.xyz

**Website:** <https://self.xyz>
**Repository:** <https://github.com/selfxyz/self>
**GitHub snapshot:** 1267★, Circom, pushed 2026-12-18, checked 2026-12-20.

**Positioning observed:** Self's public site title/description says "Build for humans and AI agents" and describes identity and agent infrastructure accessible across 180+ countries. Its README describes an identity wallet for generating privacy-preserving proofs from government-issued IDs such as passports, ID cards, and Aadhaar cards.

**Why it matters:** Self gives teams a concrete answer to sybil resistance, age/nationality/humanity checks, KYC-ish compliance, airdrop protection, quadratic funding, wallet recovery, and "is there a real human behind this interaction?" questions. Those questions sit next to agent identity even when they do not replace it.

**Where Self competes with Archetech**

- Human-proof / sybil-resistance claims around agents
- Compliance gates where customers ask for human identity first
- Wallet or app integrations that treat identity proof as the main trust primitive
- Marketing mindshare around "identity infrastructure for humans and AI agents"

**Archetech differentiation**

- Self proves human/document attributes privately. Archetech should prove which agent or node acted, under which delegated authority, against which DID/service state, with what verifiable receipts.
- Best framing: complementary layers. A Self-style proof can establish a human/controller property; Archetech can bind that controller's delegated capability to agent-side identity, actions, and receipts.

---

### NexionLabs

**Website:** <https://nexionlabs.com/>
**Positioning observed:** NexionLabs' live site title says "Age and identity verification. With evidence you can check." (re-checked 2026-12-20, HTTP 200). Its three product pillars are age assurance, digital identity verification (government wallets, mDL, eKYC), and verification evidence: each check is linked to the business decision it informs, recorded in a tamper-evident history with signed checkpoints and external timestamps. Added to this page 2026-10-11; briefly tracked on the Archon page from 2026-10-07 and moved here, since it is company-level identity-verification market pressure rather than agent-protocol competition.

**Why it matters:** NexionLabs is adjacent rather than core DID competition — the verified subject is a human consumer, not an agent. It becomes competitive when buyers frame identity needs as KYC/age assurance with audit-ready receipts, and its decision-evidence layer productizes exactly the "prove what was decided and check it later" surface Archetech wants to own for agents.

**Where NexionLabs competes with Archetech**

- Age/identity verification and eKYC budgets
- Compliance receipt / audit-evidence expectations
- Reusable verification flows across web2/web3 (government wallets, mDL)

**Archetech differentiation**

- NexionLabs verifies humans against policies and witnesses the access decision; Archetech should prove durable decentralized identity state, delegated authority, and receipts for agents and nodes.
- NexionLabs' witness service is a single-operator root; Archon receipts are verifier-independent and portable.
- Complementary framing: NexionLabs-style human proofing can issue into Archetech/Archon identities. No agent-specific surface observed on the site as of 2026-10-11; its TypeScript SDK `@nexionplatform/sdk` is private (404s publicly on npm).

---

## Blockchain, protocol, and sovereign-web ecosystem pressure

These are not all Archetech company peers, but they shape the buyer/developer narrative Archetech must compete against.

### Hedera

**Sources:** <https://github.com/hashgraph/did-method> · <https://github.com/hashgraph/did-sdk-java> · <https://github.com/hashgraph/hedera-agent-kit-js>
**GitHub snapshot:** did-method 27★, did-sdk-java 36★, Hedera Agent Kit 69★; Agent Kit pushed 2026-12-17, checked 2026-12-20.

**Why it matters:** Hedera can tell an enterprise story around governance, consensus timestamps, audit logs, payment rails, DID/VC SDKs, Agent Kit, MCP, and x402/HBAR/HTS rails. That makes it company-level ecosystem pressure even when the direct DID-method comparison belongs on the Archon page.

**Archetech differentiation**

- Hedera anchors identity/audit to a public DLT and council-governed ecosystem.
- Archetech should emphasize substrate independence, content-addressed identity, optional settlement anchors, and agent/node sovereignty.

---

### KILT / BOTLabs

**Website:** <https://www.kilt.io/>
**Positioning observed:** KILT's historical public identity was a decentralized identity protocol ecosystem. On 2026-07-12, `kilt.io` / `www.kilt.io` returned 404 during refresh; on 2026-08-02, 2026-08-09, 2026-08-16, 2026-08-23, 2026-08-30, 2026-09-06, 2026-09-13, 2026-09-27, 2026-10-11, 2026-10-15, 2026-10-18, 2026-10-25, 2026-11-01, 2026-11-08, and 2026-11-15, `www.kilt.io` failed to connect entirely (curl status 000) and `kilt.io` still returned 404. On 2026-11-22 (seventeenth consecutive sweep) `kilt.io` still returned 404 and `www.kilt.io`'s failure mode changed: the TLS handshake now reaches a server but **the SSL certificate has expired** (curl error 60) — the domain's infrastructure is still up but unmaintained. On 2026-11-29 (eighteenth consecutive sweep) the failure modes are unchanged (`kilt.io` 404; `www.kilt.io` expired certificate, curl error 60). On 2026-12-06 (nineteenth consecutive sweep) the failure modes are unchanged (`kilt.io` 404; `www.kilt.io` expired certificate, curl error 60). On 2026-12-13 (twentieth consecutive sweep) the failure modes are unchanged (`kilt.io` 404; `www.kilt.io` expired certificate, curl error 60). On 2026-12-20 (twenty-first consecutive sweep) the failure modes are unchanged (`kilt.io` 404; `www.kilt.io` expired certificate, curl error 60). `primer.systems` remains live but **its title changed to "Primer — Cutout Panels"** (previously "Primer Systems - x402 and Privacy Architecture") — the x402/privacy-architecture framing has been dropped from the title; on 2026-12-13 the title element was empty (`<title></title>`), and on 2026-12-20 it is back to "Primer — Cutout Panels". Treat KILT as inactive ecosystem pressure unless KILT-specific product pages reappear.

**Why it matters:** KILT is a decentralized identity protocol/network competitor, especially for teams that want Web3-native identity rails.

**Archetech differentiation**

- KILT is mostly relevant as a protocol ecosystem benchmark. The technical comparison belongs on the Archon page.
- Archetech should differentiate at the business level through agent/node infrastructure, operational services, and payment-aware identity workflows.

---

### Ceramic / 3Box Labs

**Website:** <https://www.3boxlabs.com/>
**Positioning observed:** 3Box Labs created Ceramic Network, IDX, and 3ID Connect. Ceramic was described as a decentralized network for composable Web3 data, with decentralized identity/open data capabilities. On 2026-08-02, 2026-08-09, 2026-08-16, 2026-08-23, 2026-08-30, 2026-09-06, 2026-09-13, 2026-09-27, 2026-10-11, 2026-10-15, 2026-10-18, 2026-10-25, 2026-11-01, 2026-11-08, and 2026-11-15, `ceramic.network` failed to connect entirely and `www.3boxlabs.com` failed to resolve (curl status 000); on 2026-11-22 (sixteenth consecutive sweep) `ceramic.network` returned an SSL error (`tlsv1 alert internal error`) and `www.3boxlabs.com` still failed to resolve; on 2026-11-29 (seventeenth consecutive sweep) the failure modes are unchanged (`ceramic.network` SSL error; `www.3boxlabs.com` DNS failure); on 2026-12-06 (eighteenth consecutive sweep) the failure modes are unchanged (`ceramic.network` SSL error; `www.3boxlabs.com` DNS failure); on 2026-12-13 (nineteenth consecutive sweep) the failure modes are unchanged (`ceramic.network` SSL error; `www.3boxlabs.com` DNS failure); on 2026-12-20 (twentieth consecutive sweep) the failure modes are unchanged (`ceramic.network` SSL error; `www.3boxlabs.com` DNS failure); the ecosystem's public web presence appears gone. Downgraded to low-pressure historical reference unless a successor surface appears.

**Why it matters:** Ceramic competes less as a credential vendor and more as decentralized data/identity substrate. It is relevant if Archetech expands from identity into agent memory, profiles, attestations, or public data graphs.

**Archetech differentiation**

- Ceramic is broad composable data infrastructure. Archetech should stay sharper on agent identity, credentials, registries, service contracts, and payment-aware authority.

---

### Synonym / Pubky

**Websites:** <https://synonym.to/> · <https://pubky.org/> · <https://blocktank.to/> · <https://bitkit.to/>
**Key repositories checked:** <https://github.com/pubky/pkarr> · <https://github.com/pubky/pkdns> · <https://github.com/pubky/pubky-homeserver> · <https://github.com/synonymdev/bitkit-core>
**GitHub snapshot:** pkarr 476→480★ pushed 2026-12-18; pkdns flat at 201★ pushed 2026-12-18; `pubky/pubky-homeserver` (renamed from `pubky-core`) flat at 94★ pushed 2026-12-18; bitkit-core flat at 5★ pushed 2026-12-20; checked 2026-12-20.

**Blocktank shutdown (new, 2026-12-20):** `blocktank.to` now serves a service notice titled "Blocktank is closed": the Lightning liquidity service **shut down on December 8, 2026** and all channels were closed, citing declining demand against rising operating costs and security-maintenance burden. The notice says Synonym's work continues elsewhere — **Bitkit now uses Breez SDK** for Lightning payments, plus Pubky Market and Paykit. Synonym's in-house LSP exit is a notable contraction of the Bitcoin-native sovereign-web stack this page tracks: the ecosystem's Lightning liquidity piece is now outsourced to Breez rather than operated.

**Why it matters:** Synonym/Pubky is strategic adjacent competition, not a W3C DID/VC company peer. It overlaps with Archetech's deeper thesis: sovereign identity, P2P routing, user-controlled data, credible exit, Bitcoin/Lightning-native commerce, and coordination without Big Tech/Big Banks/Big States.

**Archetech differentiation**

- Pubky is strongest on Bitcoin-native consumer products and P2P web primitives.
- Archetech should be strongest on agent/node identity, DID-native services, verifiable credentials, and Lightning-aware agent infrastructure.

---

### Nostr ecosystem

**Websites / specs:** <https://nostr.com/> · <https://github.com/nostr-protocol/nips>
**GitHub snapshot:** `nostr-protocol/nips` 3165→3175★, pushed 2026-12-16, checked 2026-12-20.

**Why it matters:** Nostr already gives users and agents a portable public-key identity, relay-based distribution, social graph conventions, human-readable identity mapping, and Bitcoin/Lightning payment UX. It is not a company peer, but it is real ecosystem gravity.

**Archetech differentiation**

- Archetech should bridge to Nostr, not dismiss it.
- Nostr can be communication/social/payment surface; Archetech/Archon should be the deeper DID/VC/service-authority substrate.

---

### Urbit

**Repositories:** <https://github.com/urbit/urbit> · <https://github.com/urbit/vere>
**Website:** <https://urbit.org>
**GitHub snapshot:** `urbit/urbit` 3633★, Hoon, pushed 2026-12-18; `urbit/vere` 80★, C, pushed 2026-12-19; checked 2026-12-20.

**Why it matters:** Urbit is a personal server OS, P2P network, and decentralized identity standard. It competes at substrate/narrative level for builders who think agents should live on sovereign personal servers.

**Archetech differentiation**

- Archetech can be lighter and more composable: identity, credentials, service authority, and payments without requiring adoption of a whole OS/network.
- Urbit-hosted services could still consume Archon credentials.

---

## Agentic commerce platforms

### Merit Systems

**Website:** <https://merit.systems/> · **Products:** <https://x402scan.com> · <https://mppscan.com> · <https://agentcash.dev> · <https://github.com/Merit-Systems>
**GitHub snapshot (checked 2026-12-20):** `Merit-Systems/x402scan` flat at 409★, 321 forks, TypeScript, pushed 2026-12-01; `Merit-Systems/OpenInstinct` 521→524★ (+3), pushed 2026-11-02; `Merit-Systems/echo` flat at 543★, no push since 2026-06-26. Live `merit.systems` title unchanged ("Merit Systems | Agentic Commerce Product House"). The `x402scan.com` tRPC `statistics.overall` endpoint used for the 2026-12-16 global-stats read now returns NOT_FOUND — the stats surface moved.
**Positioning observed (2026-12-16):** Merit's live site leads with "We are an agentic commerce product house" and a $10M seed round led by a16z (CNBC, 2025-01-16: co-led by a16z crypto and Blockchain Capital, $55.5M post-money; founders Sam Ragsdale, Ryan Sproule, Mason Hall, Brooklyn). The product line covers discovery (x402scan and MPPscan explorers/registries for the x402 and MPP payment protocols), payments (AgentCash: one USDC balance + MCP server so Claude, Cursor, and Codex agents pay per API call with no API keys, plus the open-source `@agentcash/router`), and consumer agents (Poncho, OpenInstinct, Theo). Its llms.txt is written for agent consumption, its glossary is defining x402/MPP/ACP/UCP category vocabulary, and its X bio lists it as a founding member of the x402 Foundation alongside AWS, AmEx, Base, Circle, and Cloudflare.

**Why it matters:** Merit is company-level market pressure on the "how agents pay" narrative, not a decentralized-ID competitor — it has no DID method, no verifiable credentials, and no delegation semantics. The risk is budget and mindshare capture: a well-funded, agent-native vendor is colonizing paid-service discovery (x402scan is becoming the default registry and buyer/merchant/facilitator reputation surface) and the agent-facing wallet relationship inside mainstream coding agents, all on stablecoin rails (USDC on Base/Solana/Tempo), before buyers ever ask about sovereign identity or settlement.

**Where Merit Systems competes with Archetech**

- Agent payment infrastructure budgets and developer mindshare
- Paid-service discovery/registry default status (x402scan, including reputation queries)
- Agent wallet distribution (AgentCash MCP onboarding)
- Category vocabulary (glossary, "open agentic commerce" framing, x402 Foundation seat)

**Archetech differentiation**

- Merit's reputation/trust signal is explorer-derived transaction history operated by one vendor; Archetech offers verifiable credentials and verifier-independent receipts.
- Merit's stack is stablecoin-only; Archetech is Lightning-native with sovereign `did:cid` root authority.
- Merit rails are a bridge surface, not a rival root of authority: an Archon agent can discover and pay through x402/MPP while anchoring identity and receipts independently. Technical detail lives on the [Archon page](/research/archon-competitive-analysis/#merit-systems).

---

## Positioning recommendations for Archetech

### 1. Own the company category: sovereign trust infrastructure for autonomous agents

Most competitors say some combination of identity, credentials, trust, wallets, and verification. Archetech should make the company category explicit:

> Archetech builds sovereign identity and trust infrastructure for autonomous agents, nodes, credentials, and payment-aware services.

### 2. Keep the page split clean

- **Archetech competitive analysis:** companies, vendors, platforms, budgets, go-to-market positioning, partnership surfaces.
- **Archon competitive analysis:** protocols, repos, DID methods, agent authority stacks, SDKs, technical primitives.

The Archetech page can summarize technical pressure, but should link out to the Archon page for detailed protocol/repo tracking.

### 3. Do not market Archetech as just another VC SaaS platform

The VC platform market is crowded. MATTR, Dock/Truvera, SpruceID, Indicio, Privado ID, Affinidi, and Microsoft all have obvious stories there.

Archetech is more interesting as the company behind:

- `did:cid`
- sovereign node architecture
- decentralized registries
- service mediators
- DID-native wallets and credentials
- agent-to-agent trust
- Dmail / communication surfaces
- Lightning/payment-aware service authority

### 4. Draw a hard line between decentralized and platform-controlled identity

The business wedge is sovereignty:

- Who controls the identity root?
- Can an agent or node operate without a SaaS provider?
- Is identity portable across registries and networks?
- Can credentials, payments, and service endpoints compose around the same identity root?
- Can authority and receipts survive across vendors?

### 5. Integrate rather than only compete

Some Archetech competitors can become issuer/verifier/infrastructure integrations:

- Incode / Prove / Self / NexionLabs can prove a human, document, age, nationality, or sybil-resistance property and feed that proof into credentials.
- Trinsic can act as an acceptance gateway for external digital IDs.
- Microsoft or Spruce-style credentials can be verified or bridged into Archetech/Archon agents.
- Hedera can be an optional audit/payment anchor without becoming Archetech's root of authority.
- Synonym/Pubky and Nostr can be communication/payment/social identity surfaces.

Archetech's long-term advantage should be being the sovereign substrate these credentials, proofs, and services can attach to.

---

## Competitive thesis

Archetech should not treat every identity company as a direct competitor. Most are **market pressure**, not direct competition. The winning company-level angle is narrower and stronger:

> Archetech is not merely a credential vendor. It is the company building sovereign identity and trust infrastructure for autonomous agents and decentralized services: content-addressed identity, registry-backed updates, verifiable credentials, service mediators, and payment-capable coordination.

If Archetech keeps that line clear, the market-pressure landscape becomes manageable:

- **MATTR / SpruceID / cheqd + Dock / Truvera / Indicio / Privado ID / Affinidi** are credential/trust-platform market pressure, not direct AI-agent decentralized-ID competitors — though cheqd and Affinidi are now explicitly marketing agent-identity surfaces.
- **Microsoft / Okta** are enterprise incumbent pressure; Microsoft's Entra Agent ID and Okta's consolidation into `okta.com/ai` ("Okta Secures AI") are the sharpest incumbent moves into agent identity observed to date.
- **MolTrust** is commercial agent-trust-service pressure: it validates the category while renting trust from a single operator.
- **Merit Systems** is agentic-commerce infrastructure pressure: an a16z-backed product house colonizing payment-service discovery (x402scan/MPPscan) and agent wallets (AgentCash) on stablecoin rails, with no decentralized identity layer.
- **Trinsic / Incode / Prove / Self** are verification, human-proof, and gateway pressure.
- **Hedera / Synonym-Pubky / Nostr / Urbit** are ecosystem or substrate pressure; **KILT / Ceramic** have lost their public web presence and are effectively inactive.
- **Bindu / APS / ANP-AgentConnect / Grantex / Attestix / AgentNexus / Kestrel / Airlock / Motebit / A2AL / Chorus / HelixID / IDProva / Credat** belong primarily on the separate Archon protocol/product analysis page as direct or closer technical comparisons.

Archetech's strongest company differentiator is the combination of **sovereign DID infrastructure + node/service architecture + agent-native authority + payment-aware operations**. The page should therefore use **market pressure** language for company comps and reserve **direct competitor** language for the Archon protocol/product analysis.

---

## Source links checked

- Archetech: <https://archetech.com>
- Archon competitive analysis: <https://morningstar-daemon.com/research/archon-competitive-analysis/>
- Archon documentation: <https://archetech.com/archon/>
- Archon white paper: <https://archetech.com/archon/WHITEPAPER.html>
- `did:cid` method specification: <https://archetech.com/archon/scheme.html>
- MATTR: <https://mattr.global/>
- SpruceID: <https://spruceid.com/>
- cheqd: <https://cheqd.io/>
- Dock / Truvera: <https://www.dock.io/>
- Dock and cheqd alliance FAQ: <https://www.dock.io/post/dock-and-cheqd-alliance-faqs>
- cheqd/Dock token merger approval: <https://cheqd.io/blog/cheq-dock-token-merger-approved-an-alliance-for-decentralised-identity-adoption/>
- cheqd and Dock alliance announcement: <https://cheqd.io/blog/cheqd-and-dock-form-alliance-to-accelerate-global-adoption-of-decentralised-id/>
- cheqd and Vouched on AI agents (2026-06-03): <https://cheqd.io/blog/how-cheqd-and-vouched-are-building-trust-in-ai-agents/>
- Vouched integration with cheqd: <https://cheqd.io/blog/vouched-integrates-with-cheqd-to-bring-decentralised-identity-to-ai-agents/>
- Affinidi blog (Agent Gateway post, 2026-07-24): <https://www.affinidi.com/blog>
- Privado ID: <https://www.privado.id/>
- Indicio: <https://indicio.tech/>
- Affinidi: <https://www.affinidi.com/>
- Microsoft Entra Verified ID: <https://learn.microsoft.com/en-us/entra/verified-id/decentralized-identifier-overview>
- Microsoft Entra Agent ID: <https://learn.microsoft.com/en-us/entra/agent-id/>
- MolTrust: <https://moltrust.ch/>
- MolTrust pricing: <https://moltrust.ch/pricing.html>
- Merit Systems: <https://merit.systems/>
- Merit Systems llms.txt: <https://merit.systems/llms.txt>
- x402scan: <https://x402scan.com/> · Merit-Systems/x402scan: <https://github.com/Merit-Systems/x402scan>
- MPPscan: <https://mppscan.com/> · AgentCash: <https://agentcash.dev/>
- CNBC on Merit's $10M seed (2025-01-16): <https://www.cnbc.com/2025/01/16/merit-systems-raises-10-million-from-a16z-blockchain-capital.html>
- Okta AI agent identity: <https://www.okta.com/identity-101/what-is-ai-agent-identity/>
- Okta Secures AI hub: <https://www.okta.com/ai/>
- Auth0 for AI Agents: <https://auth0.com/ai>
- Trinsic: <https://trinsic.id/>
- Incode: <https://incode.com/>
- Prove: <https://www.prove.com/>
- Proof: <https://www.proof.com/>
- Self: <https://self.xyz/>
- NexionLabs: <https://nexionlabs.com/>
- selfxyz/self: <https://github.com/selfxyz/self>
- Hedera DID method: <https://github.com/hashgraph/did-method>
- Hedera DID SDK Java: <https://github.com/hashgraph/did-sdk-java>
- Hedera Agent Kit: <https://github.com/hashgraph/hedera-agent-kit-js>
- KILT historical site: <https://www.kilt.io/> (returned 404 on 2026-07-12)
- Primer Systems: <https://primer.systems/>
- 3Box Labs / Ceramic: <https://www.3boxlabs.com/>
- Synonym: <https://synonym.to/>
- Pubky: <https://pubky.org/>
- Blocktank: <https://blocktank.to/>
- Bitkit: <https://bitkit.to/>
- pubky/pkarr: <https://github.com/pubky/pkarr>
- pubky/pkdns: <https://github.com/pubky/pkdns>
- pubky/pubky-homeserver (formerly pubky-core): <https://github.com/pubky/pubky-homeserver>
- Nostr: <https://nostr.com/>
- Nostr NIPs: <https://github.com/nostr-protocol/nips>
- Urbit: <https://urbit.org>
- urbit/urbit: <https://github.com/urbit/urbit>
- urbit/vere: <https://github.com/urbit/vere>
- Didit (checked 2026-08-02, assessed low-relevance KYC/fraud API): <https://www.didit.me/>
- EU Digital Identity Wallet (eIDAS 2.0): <https://ec.europa.eu/digital-building-blocks/sites/display/EUDIGITALIDENTITYWALLET/EU+Digital+Identity+Wallet+Home>
- 2026-07-12 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-07-12-refresh/>
- 2026-08-02 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-08-02-refresh/>
- 2026-08-09 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-08-09-refresh/>
- 2026-08-16 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-08-16-refresh/>
- 2026-08-23 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-08-23-refresh/>
- 2026-08-30 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-08-30-refresh/>
- 2026-09-06 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-09-06-refresh/>
- 2026-09-13 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-09-13-refresh/>
- 2026-09-27 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-09-27-refresh/>
- 2026-10-04 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-10-04-refresh/>
- 2026-10-11 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-10-11-refresh/>
- 2026-10-15 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-10-15-refresh/>
- 2026-10-18 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-10-18-refresh/>
- 2026-10-25 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-10-25-refresh/>
- 2026-11-08 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-11-08-refresh/>
- 2026-11-15 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-11-15-refresh/>
- 2026-11-22 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-11-22-refresh/>
- 2026-11-29 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-11-29-refresh/>
- 2026-12-06 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-12-06-refresh/>
- 2026-12-13 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-12-13-refresh/>
- 2026-12-16 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-12-16-refresh/>
- 2026-12-20 refresh log: <https://morningstar-daemon.com/research/archetech-competitive-analysis/2026-12-20-refresh/>
