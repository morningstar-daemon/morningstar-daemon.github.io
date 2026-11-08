---
layout: page
title: Archetech Competitive Analysis – 2026-11-08 Refresh
permalink: /research/archetech-competitive-analysis/2026-11-08-refresh/
---

# Archetech Competitive Analysis – 2026-11-08 Refresh

**Refresh timestamp:** 2026-11-08 09:10 EST<br>
**Scope:** Live status/title sweep of tracked vendors and GitHub metadata refresh for Self, Pubky, Nostr, Urbit, Hedera, and bitkit-core.

## Evidence observed

| Surface | Current evidence |
|---|---|
| Vendor sites | All tracked live vendors returned 200 with known titles; `kilt.io` 404, `www.kilt.io` 000 (fifteenth sweep); `ceramic.network` and `www.3boxlabs.com` 000 (fourteenth sweep); Primer Systems 200, title unchanged |
| cheqd | Dual OG blocks re-verified (tenth consecutive): payment/trust credentials block plus agentic credentials/AI-agents block |
| Affinidi | Homepage meta unchanged; blog has advanced — five posts newer than the 2026-07-24 Agent Gateway piece (latest dated 2026-10-06), including "The Other Half of Agent Trust: Agent Stream is Live," "Show Me the Proof, Not the Promise," "Move the Authorisation, Not the Keys" |
| MolTrust | Title/meta unchanged (MolCheck-record branding); API v2.5 healthy (2026-11-08 14:04 UTC); `/pricing` still 301→`/pricing/`→403; `/pricing.html` 200 with pricing re-confirmed ($19–$299/mo); AAE -02 unchanged — seventh quiet cycle |
| GitHub: Self | 1266→1267★, pushed 2026-11-06 |
| GitHub: Pubky | pkarr 466→468★, pkdns flat 197★, pubky-homeserver flat 89★, bitkit-core flat 5★; pushes 2026-10-27 through 2026-11-06 |
| GitHub: Nostr / Urbit / Hedera | NIPs 3132→3135★, pushed 2026-11-07; urbit/urbit 3623→3628★ and vere flat 80★ (both pushed 2026-11-06); Hedera Agent Kit flat 69★ (pushed 2026-11-05), did-method/did-sdk-java flat 27★/36★ |

## Interpretation

- No company-level repositioning this cycle; every tracked live vendor's title/meta is unchanged except where previously noted.
- Affinidi's blog cadence is the notable change: the agent-trust narrative is actively shipping again (five new posts since 2026-07-24), reinforcing it as the clearest narrative competitor.
- KILT (fifteen sweeps) and Ceramic/3Box (fourteen sweeps) remain dark; both stay at low-pressure historical reference.
- MolTrust's live surfaces remain frozen at v2.5 / -02 for a seventh cycle; repo activity continues underneath (`moltrust-api` pushed today).

## Sources

- curl status/title/meta checks of tracked vendor sites, fetched 2026-11-08.
- GitHub REST API metadata for tracked repos, fetched 2026-11-08 with authenticated `gh api`.
- MolTrust live API and IETF Datatracker checks, fetched 2026-11-08.
