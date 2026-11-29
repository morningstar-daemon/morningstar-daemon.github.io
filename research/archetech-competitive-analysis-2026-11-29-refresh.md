---
layout: page
title: Archetech Competitive Analysis – 2026-11-29 Refresh
permalink: /research/archetech-competitive-analysis/2026-11-29-refresh/
---

# Archetech Competitive Analysis – 2026-11-29 Refresh

**Refresh timestamp:** 2026-11-29 09:06 EST<br>
**Scope:** Live-site curl checks (status + title/og:description) for every tracked vendor, GitHub metadata for tracked repos (Self, Pubky, Nostr, Urbit, Hedera Agent Kit), MolTrust live-surface re-checks.

## Evidence observed

| Surface | Current evidence |
|---|---|
| MATTR | HTTP 200; title unchanged ("MATTR: Decentralised Identity & Verifiable Data Solutions") |
| Indicio | HTTP 200; title/meta unchanged (still naming "AI agents" in the meta description) |
| Affinidi | HTTP 200; homepage metadata unchanged; **blog did not advance** — newest post still the 2026-11-18 "Your audit logs say 'service-account-3'. That's not good enough." (first non-advancing week after three consecutive advances) |
| cheqd | HTTP 200; title unchanged; **dual-OG-block state re-verified (thirteenth consecutive verification)** — block 1 "The Payment & Trust Infrastructure for Credentials" og:title + credential-ecosystems og:description; block 2 monetise-credentials og:title + agentic "Credentials & AI Agents" og:description |
| MolTrust | HTTP 200; title/meta unchanged (MolCheck-record branding); API v2.5 healthy (2026-11-29 14:04 UTC); `/pricing` still 301→`/pricing/`; `/pricing.html` 200 — all line items unchanged from the 2026-11-22 snapshot; AAE draft still -03 |
| SpruceID / Dock / Privado / Soulverse / Okta / Auth0 / Trinsic / Incode / Prove / Proof / Self / NexionLabs | All HTTP 200; titles/metadata unchanged from prior sweeps |
| KILT | `kilt.io` still 404; `www.kilt.io` still serves an expired SSL certificate (curl error 60) — eighteenth consecutive dark sweep; `primer.systems` still live but **its title changed to "Primer — Cutout Panels"** (previously "Primer Systems - x402 and Privacy Architecture") |
| Ceramic / 3Box Labs | `ceramic.network` SSL error (`tlsv1 alert internal error`); `www.3boxlabs.com` DNS resolution failure — seventeenth consecutive dark sweep |
| Synonym / Pubky sites | synonym.to, pubky.org, blocktank.to, bitkit.to, nostr.com, urbit.org all HTTP 200 |
| GitHub snapshots | selfxyz/self 1266→1267★ (+1, pushed 2026-11-27); pubky/pkarr 472→474★ (+2, pushed 2026-11-24); pkdns 200→201★ (+1, pushed 2026-11-23); pubky-homeserver 91→92★ (+1, pushed 2026-11-27); bitkit-core flat 5★ (pushed 2026-11-29); nostr-protocol/nips 3152→3154★ (+2, pushed 2026-11-16); urbit/urbit 3627→3632★ (+5, pushed 2026-11-28), vere flat 79★ (pushed 2026-11-29); Hedera Agent Kit flat 69★ (pushed 2026-11-23) |

## Interpretation

- **Quiet cycle at the company level:** no homepage/title/meta changes among the tracked enterprise vendors; MATTR and Indicio hold last week's agent-adjacent copy.
- **Affinidi's blog cadence broke:** three consecutive weekly advances ended — no new post since 2026-11-18. The agent-trust narrative remains product-level but this week's output paused.
- **Primer Systems re-titled away from x402/privacy architecture** ("Primer — Cutout Panels") — the last live KILT-adjacent surface no longer publicly carries payment/identity infrastructure framing.
- **KILT dark for an eighteenth sweep** (same failure modes); Ceramic/3Box dark for a seventeenth. No change to the inactive assessments.
- **Pubky's stack keeps slowly compounding** (pkarr +2, pkdns +1, homeserver +1, all pushing this week); Nostr's spec repo at 3154★.

## Sources

- curl checks (status + title + og:description/meta) of all tracked vendor sites, fetched 2026-11-29.
- GitHub REST API metadata for selfxyz/self, pubky/pkarr, pubky/pkdns, pubky/pubky-homeserver, synonymdev/bitkit-core, nostr-protocol/nips, urbit/urbit, urbit/vere, hashgraph/hedera-agent-kit-js, fetched 2026-11-29 with authenticated `gh api`.
- curl checks of moltrust.ch surfaces and api.moltrust.ch/health, IETF Datatracker draft pages — all fetched 2026-11-29.
