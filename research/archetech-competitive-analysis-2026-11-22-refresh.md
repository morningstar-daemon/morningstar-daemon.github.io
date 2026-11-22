---
layout: page
title: Archetech Competitive Analysis – 2026-11-22 Refresh
permalink: /research/archetech-competitive-analysis/2026-11-22-refresh/
---

# Archetech Competitive Analysis – 2026-11-22 Refresh

**Refresh timestamp:** 2026-11-22 09:10 EST<br>
**Scope:** Live-site curl checks (status + title/og:description) for every tracked vendor, GitHub metadata for tracked repos (Self, Pubky, Nostr, Urbit, Hedera Agent Kit), MolTrust live-surface re-checks.

## Evidence observed

| Surface | Current evidence |
|---|---|
| MATTR | HTTP 200; **homepage title changed** → "MATTR: Decentralised Identity & Verifiable Data Solutions" (was the long-running "TrustTech solutions - where high assurance meets convenience") |
| Indicio | HTTP 200; **meta description now explicitly names AI agents**: "A verifiable credentials platform to prove identity for people, organizations, AI agents. combining biometric and document verification." (title: "A Verifiable Credentials Platform For Proving Everything") |
| Affinidi | HTTP 200; homepage metadata unchanged; blog advanced again — newest post dated 2026-11-18, "Your audit logs say 'service-account-3'. That's not good enough." (agent identity attribution in audit logs); a `trustboris.ai` announcement banner is live (expires 2026-12-01) |
| cheqd | HTTP 200; title unchanged; **dual-OG-block state re-verified (twelfth consecutive verification)** — block 1 "The Payment & Trust Infrastructure for Credentials" og:title + credential-ecosystems og:description; block 2 monetise-credentials og:title + agentic "Credentials & AI Agents" og:description |
| MolTrust | HTTP 200; title/meta unchanged (MolCheck-record branding); API v2.5 healthy (2026-11-22 14:03 UTC); `/pricing` still 301→`/pricing/`; `/pricing.html` 200 — base tiers unchanged ($19/$299/mo, $6/mo add-on) but new line items observed ($3.50/agent beyond 75, $29 workspace + $12/agent plan, per-read $0.01/$0.02 pricing, 12-month evidence retention); **AAE draft advanced -02 → -03 (Datatracker 2026-11-15)** |
| SpruceID / Dock / Privado / Soulverse / Okta / Auth0 / Trinsic / Incode / Prove / Proof / Self / NexionLabs | All HTTP 200; titles/metadata unchanged from prior sweeps |
| KILT | `kilt.io` still 404; **`www.kilt.io` failure mode changed: SSL certificate expired** (curl error 60) — seventeenth consecutive dark sweep; server reachable but unmaintained; `primer.systems` still live ("Primer Systems - x402 and Privacy Architecture") |
| Ceramic / 3Box Labs | `ceramic.network` SSL error (`tlsv1 alert internal error`); `www.3boxlabs.com` DNS resolution failure — sixteenth consecutive dark sweep |
| Synonym / Pubky sites | synonym.to, pubky.org HTTP 200; nostr.com, urbit.org HTTP 200 |
| GitHub snapshots | selfxyz/self flat 1266★ (pushed 2026-11-20); pubky/pkarr 469→472★ (+3, pushed 2026-11-20); pkdns 197→200★ (+3, pushed 2026-10-27); pubky-homeserver flat 91★ (pushed 2026-11-20); bitkit-core flat 5★ (pushed 2026-11-22); nostr-protocol/nips 3141→3152★ (+11, pushed 2026-11-16); urbit/urbit flat 3627★ (pushed 2026-11-19), vere flat 79★ (pushed 2026-11-20); Hedera Agent Kit flat 69★ (pushed 2026-11-21) |

## Interpretation

- **Two enterprise incumbents shifted copy toward agents this cycle:** MATTR's homepage title dropped the "TrustTech" branding for "Decentralised Identity & Verifiable Data Solutions," and Indicio's meta description now names "AI agents" as a first-class subject. Company-level language keeps converging on Archetech's category.
- **Affinidi's agent-trust blog cadence is now weekly** and the topics (runtime governance, agent identity attribution in audit logs) are converging on the execution-gating/evidence surface — still the sharpest company-level narrative competitor.
- **MolTrust ended its quiet streak on standards:** AAE -03 plus new pricing line items in the same week.
- **KILT's failure mode changed** from connection refusal to an expired SSL certificate — the domain is still hosted but unmaintained; no change to the inactive assessment.
- **Pubky's stack keeps slowly compounding** (pkarr +3, pkdns +3, both pushing this week); Nostr's spec repo crossed 3150★.

## Sources

- curl checks (status + title + og:description/meta) of all tracked vendor sites, fetched 2026-11-22.
- GitHub REST API metadata for selfxyz/self, pubky/pkarr, pubky/pkdns, pubky/pubky-homeserver, synonymdev/bitkit-core, nostr-protocol/nips, urbit/urbit, urbit/vere, hashgraph/hedera-agent-kit-js, fetched 2026-11-22 with authenticated `gh api`.
- curl checks of moltrust.ch surfaces and api.moltrust.ch/health, IETF Datatracker draft pages — all fetched 2026-11-22.
