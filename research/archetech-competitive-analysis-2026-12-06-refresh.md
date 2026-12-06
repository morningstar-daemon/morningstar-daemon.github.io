---
layout: page
title: Archetech Competitive Analysis – 2026-12-06 Refresh
permalink: /research/archetech-competitive-analysis/2026-12-06-refresh/
---

# Archetech Competitive Analysis – 2026-12-06 Refresh

**Refresh timestamp:** 2026-12-06 09:15 EST<br>
**Scope:** Weekly sweep of all tracked vendor sites (HTTP status + title/meta) and GitHub snapshots (Self, Pubky, Nostr, Urbit, Hedera), plus MolTrust live-service checks and Soulverse npm availability probes. Prior sweep: 2026-11-29.

## Evidence (2026-12-06)

| Vendor | Check | Result |
|---|---|---|
| MATTR | mattr.global | HTTP 200; title unchanged ("MATTR: Decentralised Identity & Verifiable Data Solutions") |
| SpruceID | spruceid.com | HTTP 200; title/meta unchanged ("Digital Trust Infrastructure for Government") |
| cheqd | cheqd.io | Dual OG blocks unchanged — fourteenth consecutive verification (block 1: "The Payment & Trust Infrastructure for Credentials"; block 2: agentic "Credentials & AI Agents … trusted data payments" og:description) |
| Dock/Truvera | dock.io | HTTP 200; title "Dock Labs - Create a Unified Identity Experience" |
| Privado ID | privado.id | HTTP 200; metadata unchanged |
| Indicio | indicio.tech | HTTP 200; meta still names "people, organizations, AI agents" — unchanged |
| Affinidi | affinidi.com + /blog | Homepage metadata unchanged; blog advanced — newest post 2026-12-02, "Your IAM was built to issue badges. Agents need passports." (Engineering, Michael Yih) |
| Soulverse | soulverse.world + npm | HTTP 200; title unchanged; all three named npm SDK packages still 404 (nineteenth consecutive weekly check) |
| MolTrust | moltrust.ch + api.moltrust.ch | API v2.5 healthy (2026-12-06 14:02 UTC); title/meta unchanged (MolCheck branding); `/pricing` 403 with browser UA, `/pricing.html` 200; AAE draft still -03 |
| Okta / Auth0 | okta.com/ai, auth0.com/ai | **Both now redirect:** okta.com/ai → okta.com/solutions/secure-ai/ (title unchanged, "Okta Secures AI | Identity for the Agentic Enterprise"); auth0.com/ai → auth0.com/solutions/ship-ai-agents (new title "Ship AI Agents Faster & More Securely | Auth0") |
| Trinsic | trinsic.id | HTTP 200; title "Accept the World's Digital IDs Through One API" |
| Incode | incode.com | HTTP 200; meta still leads with identity verification "for people, businesses and the AI agents acting for them, including Know Your Agent (KYA)" |
| Prove / Proof | prove.com, proof.com | Both HTTP 200; titles unchanged |
| Self | self.xyz + selfxyz/self | HTTP 200; repo flat at 1267★, pushed 2026-12-04 |
| NexionLabs | nexionlabs.com + npm | HTTP 200; title unchanged; `@nexionplatform/sdk` still 404 |
| Hedera | hashgraph repos | did-method 27★ / did-sdk-java 36★ / agent-kit 69★ all flat; agent-kit pushed 2026-11-23 |
| KILT | kilt.io, www.kilt.io | `kilt.io` 404; `www.kilt.io` expired SSL certificate (curl error 60) — nineteenth consecutive dark sweep; `primer.systems` live, title still "Primer — Cutout Panels" |
| Ceramic / 3Box | ceramic.network, 3boxlabs.com | SSL error / DNS failure — eighteenth consecutive dark sweep |
| Synonym / Pubky | synonym.to, pubky.org, blocktank.to, bitkit.to + repos | All HTTP 200; pkarr 474★ flat (pushed 2026-12-03), pkdns 201★ flat (pushed 2026-12-04), pubky-homeserver 92→93★ (pushed 2026-12-04), bitkit-core 5★ flat (pushed 2026-12-04) |
| Nostr | nostr.com + nostr-protocol/nips | HTTP 200; nips 3154→3157★, pushed 2026-12-02 |
| Urbit | urbit/urbit, urbit/vere | 3632★ / 79★ flat; pushed 2026-12-03 / 2026-12-05 |

## Interpretation

- **Okta/Auth0 consolidated their agent-identity URLs into generic solutions paths** (`/solutions/secure-ai/`, `/solutions/ship-ai-agents`) with unchanged positioning. The incumbent agent-identity surface is stable and now lives inside the standard product taxonomy rather than a named `/ai` hub.
- **Affinidi's agent-trust content engine keeps shipping** — a fourth advance in five weeks, and the newest piece ("Your IAM was built to issue badges. Agents need passports.") puts the framing in engineering content. This remains the most active company-level narrative pressure on Archetech's agent-trust positioning.
- **MolTrust's live surface is in a holding pattern** — healthy API, unchanged pricing/standards — while the protocol-level detail (AAE -03, org repos) is tracked on the Archon page.
- **KILT (19 sweeps) and Ceramic/3Box (18 sweeps) remain dark.** No change in failure modes; both stay downgraded to inactive/historical.
- **No vendor repositioning observed this cycle.** MATTR, SpruceID, cheqd (dual-OG state), Indicio, Privado ID, Trinsic, Incode, Prove, Proof, Self, NexionLabs, and Soulverse all serve unchanged positioning.

## Watch items for next sweep

- Whether Okta's `/solutions/secure-ai/` consolidation brings new agent-identity feature copy
- Affinidi blog cadence and whether the trustboris.ai banner (expired 2026-12-01) was replaced
- KILT/Ceramic failure-mode changes (any return of service)
- Soulverse npm packages (twentieth check)
