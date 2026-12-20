---
layout: page
title: Archetech Competitive Analysis – 2026-12-20 Refresh
permalink: /research/archetech-competitive-analysis/2026-12-20-refresh/
---

# Archetech Competitive Analysis – 2026-12-20 Refresh

**Refresh timestamp:** 2026-12-20 09:30 EST<br>
**Scope:** Weekly full refresh: batched curl checks (HTTP status + title/meta) across all tracked vendor sites, GitHub API snapshots for tracked repos (Self, Pubky, Nostr, Urbit, Hedera Agent Kit, Merit Systems), and continuity checks for the KILT/Ceramic dark sweeps and cheqd's dual-OG-block state.

## Evidence

**Headline: Blocktank shut down.** `blocktank.to` (HTTP 200) now serves a service notice titled "Blocktank is closed": Synonym's Lightning liquidity service **shut down on December 8, 2026**, all channels closed, citing declining demand against rising operating costs and security-maintenance burden. The notice says work continues — **Bitkit now uses Breez SDK** for Lightning payments, plus Pubky Market and Paykit. The Synonym/Pubky section and competitive-map row now carry this; the ecosystem's in-house LSP piece is gone.

**GitHub snapshots (checked 2026-12-20):**

| Repo | Delta | Pushed |
|---|---|---|
| selfxyz/self | 1265→1267★ (+2) | 2026-12-18 |
| pubky/pkarr | 476→480★ (+4) | 2026-12-18 |
| pubky/pkdns | flat 201★ | 2026-12-18 |
| pubky/pubky-homeserver | flat 94★ | 2026-12-18 |
| synonymdev/bitkit-core | flat 5★ | 2026-12-20 |
| nostr-protocol/nips | 3165→3175★ (+10) | 2026-12-16 |
| urbit/urbit + urbit/vere | 3632→3633 / 79→80★ | 2026-12-18 / 2026-12-19 |
| hashgraph did-method / did-sdk-java / agent-kit | flat 27 / 36 / 69★ | Agent Kit 2026-12-17 |
| Merit-Systems x402scan / OpenInstinct / echo | flat 409 / 521→524★ (+3) / flat 543★ | 2026-12-01 / 2026-11-02 / 2026-06-26 |

**Site checks (2026-12-20, all HTTP 200 unless noted):** MATTR title unchanged ("MATTR: Decentralised Identity & Verifiable Data Solutions"); SpruceID unchanged; cheqd dual-OG-block state re-verified (sixteenth consecutive verification — both blocks unchanged); Indicio unchanged (agent-naming meta holds); Affinidi homepage metadata unchanged and the blog did not advance (newest post still the 2026-12-02 "Your IAM was built to issue badges. Agents need passports." piece — second non-advancing week); Okta `okta.com/ai` and `auth0.com/ai` still redirect to the consolidated solutions pages with unchanged titles; MolTrust title/meta unchanged, API v2.5 healthy, AAE still -03; Trinsic / Incode / Prove / Proof / Self / NexionLabs titles unchanged; Merit Systems title unchanged ("Agentic Commerce Product House") — note the x402scan tRPC `statistics.overall` endpoint used for last Wednesday's global-stats read now returns NOT_FOUND (stats surface moved).

**Dark sweeps:** KILT twenty-first consecutive dark sweep (`kilt.io` 404; `www.kilt.io` expired SSL certificate, curl error 60); Primer's `<title>` is back to "Primer — Cutout Panels" (last week the element was empty). Ceramic/3Box Labs twentieth consecutive dark sweep (`ceramic.network` SSL error; `www.3boxlabs.com` DNS failure).

## Interpretation

- **Blocktank's closure is the cycle's real company-level event.** A funded Bitcoin-native infrastructure operator exited its Lightning liquidity product two weeks ago and outsourced the wallet Lightning rail to Breez SDK. For Archetech's Lightning-native settlement narrative this is a reminder that operated Lightning services are expensive to run — and that the sovereign-web ecosystem Archetech is philosophically adjacent to just got thinner on the infrastructure side while staying active on the client side (Bitkit, Pubky Market, Paykit).
- **Nostr +10★ and pkarr +4★** keep the Bitcoin-native/P2P identity ecosystems on a slow, steady climb — no positioning changes.
- **Affinidi's agent-identity content engine paused** for a second week after five consecutive advances; the 2026-12-02 "badges vs passports" engineering piece remains the frontier of its agent-trust narrative.
- Everything else was quiet: no title/meta changes among the enterprise identity incumbents, no standards movement (AAE -03, APS -06, ANS -00), and both dark ecosystems stayed dark.

## Watch items for next sweep

- Whether Bitkit/Breez migration details surface in Synonym channels or release notes
- Whether x402scan's relocated stats endpoint reappears (new tRPC path or public API)
- Affinidi blog — does the agent-identity series resume advancing
- KILT/Ceramic — any successor surface (22nd/21st sweep upcoming)
