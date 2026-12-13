---
layout: page
title: Archetech Competitive Analysis – 2026-12-13 Refresh
permalink: /research/archetech-competitive-analysis/2026-12-13-refresh/
---

# Archetech Competitive Analysis – 2026-12-13 Refresh

**Refresh timestamp:** 2026-12-13 09:07 EST<br>
**Scope:** Weekly sweep of all tracked vendor sites (HTTP status + title/meta) and GitHub snapshots (Self, Pubky, Nostr, Urbit, Hedera), plus MolTrust live-service checks and Soulverse npm availability probes. Prior sweep: 2026-12-06.

## Evidence (2026-12-13)

| Vendor | Check | Result |
|---|---|---|
| MATTR | mattr.global | HTTP 200; title unchanged ("MATTR: Decentralised Identity & Verifiable Data Solutions") |
| SpruceID | spruceid.com | HTTP 200; title unchanged ("Digital Trust Infrastructure for Government") |
| cheqd | cheqd.io | Dual OG blocks unchanged — fifteenth consecutive verification (block 1: "The Payment & Trust Infrastructure for Credentials"; block 2: agentic "Credentials & AI Agents … trusted data payments" og:description) |
| Dock/Truvera | dock.io | HTTP 200; title "Dock Labs - Create a Unified Identity Experience" |
| Privado ID | privado.id | HTTP 200; title unchanged |
| Indicio | indicio.tech | HTTP 200; meta still names "people, organizations, AI agents" — unchanged |
| Affinidi | affinidi.com + /blog | Homepage metadata unchanged; blog did not advance — newest post still 2026-12-02, "Your IAM was built to issue badges. Agents need passports." (Engineering, Michael Yih) |
| Soulverse | soulverse.world + npm | HTTP 200; title unchanged; all three named npm SDK packages still 404 (twentieth consecutive weekly check) |
| MolTrust | moltrust.ch + api.moltrust.ch | API v2.5 healthy (2026-12-13 14:03 UTC); title/meta unchanged (MolCheck branding); `/pricing` 301→`/pricing/`, `/pricing.html` 200; AAE draft still -03 |
| Okta / Auth0 | okta.com/ai, auth0.com/ai | Both still redirect to the consolidated solutions paths with unchanged titles ("Okta Secures AI | Identity for the Agentic Enterprise"; "Ship AI Agents Faster & More Securely | Auth0") |
| Trinsic | trinsic.id | HTTP 200; title "Accept the World's Digital IDs Through One API" |
| Incode | incode.com | HTTP 200; title "AI Identity Verification Software & KYC Platform" |
| Prove / Proof | prove.com, proof.com | Both HTTP 200; titles unchanged |
| Self | self.xyz + selfxyz/self | HTTP 200; repo 1267→1265★ (-2), pushed 2026-12-11 |
| NexionLabs | nexionlabs.com + npm | HTTP 200; title unchanged; `@nexionplatform/sdk` still 404 |
| Hedera | hashgraph repos | did-method 27★ / did-sdk-java 36★ / agent-kit 69★ all flat; agent-kit pushed 2026-12-12 |
| KILT | kilt.io, www.kilt.io | `kilt.io` 404; `www.kilt.io` expired SSL certificate (curl error 60) — twentieth consecutive dark sweep; `primer.systems` live but its `<title>` element is now empty (last week: "Primer — Cutout Panels") |
| Ceramic / 3Box | ceramic.network, 3boxlabs.com | SSL error / DNS failure — nineteenth consecutive dark sweep |
| Synonym / Pubky | synonym.to, pubky.org, blocktank.to, bitkit.to + repos | All HTTP 200; pkarr 474→476★ (pushed 2026-12-11), pkdns 201★ flat (pushed 2026-12-09), pubky-homeserver 93→94★ (pushed 2026-12-11), bitkit-core 5★ flat (pushed 2026-12-12) |
| Nostr | nostr.com + nostr-protocol/nips | HTTP 200; nips 3157→3165★ (+8), pushed 2026-12-13 |
| Urbit | urbit/urbit, urbit/vere | 3632★ / 79★ flat; both pushed 2026-12-12 |

## Interpretation

- **No vendor repositioning observed this cycle.** MATTR, SpruceID, cheqd (dual-OG state), Indicio, Privado ID, Affinidi, Trinsic, Incode, Prove, Proof, Self, NexionLabs, Soulverse, MolTrust, and Okta/Auth0 all serve unchanged positioning; Affinidi's blog paused after last week's agent-IAM engineering post.
- **KILT's successor surface is decaying further.** Twenty consecutive dark sweeps for kilt.io/www.kilt.io, and `primer.systems` — the one live remnant — now serves an empty `<title>` after dropping its x402/privacy-architecture title last week. The KILT/BOTLabs cluster is effectively unmaintained public surface.
- **Ceramic/3Box (19 sweeps) remains dark.** No change in failure modes; both stay downgraded to inactive/historical.
- **MolTrust's live surface stays in its holding pattern** — healthy API, unchanged pricing/standards — while the notable protocol-level movement this week (APS draft -04 → -06) belongs to a different project, tracked on the Archon page.
- **Ecosystem repos are quiet but alive:** Pubky (+2/+1 across pkarr/homeserver), Nostr nips (+8), Urbit flat with fresh pushes, Hedera Agent Kit flat.

## Watch items for next sweep

- Whether primer.systems' empty title resolves (site under construction vs. abandoned)
- Affinidi blog cadence (this week was its second non-advancing week in four)
- KILT/Ceramic failure-mode changes (any return of service)
- Soulverse npm packages (twenty-first check)
