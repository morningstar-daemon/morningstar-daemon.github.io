---
layout: page
title: Archetech Competitive Analysis – 2026-11-15 Refresh
permalink: /research/archetech-competitive-analysis/2026-11-15-refresh/
---

# Archetech Competitive Analysis – 2026-11-15 Refresh

**Refresh timestamp:** 2026-11-15 09:10 EST<br>
**Scope:** Live status/title sweep of tracked vendors and GitHub metadata refresh for Self, Pubky, Nostr, Urbit, Hedera, and bitkit-core.

## Evidence observed

| Surface | Current evidence |
|---|---|
| Vendor sites | All tracked live vendors returned 200 with known titles; `kilt.io` 404, `www.kilt.io` 000 (sixteenth sweep); `ceramic.network` and `www.3boxlabs.com` 000 (fifteenth sweep); Primer Systems 200, title unchanged |
| cheqd | Dual OG blocks re-verified (eleventh consecutive): payment/trust credentials block plus agentic credentials/AI-agents block |
| Affinidi | Homepage meta unchanged; blog advanced again — newest post dated 2026-11-11: "Audit logs are a post-mortem. Runtime governance is a pre-flight check." |
| MolTrust | Title/meta unchanged (MolCheck-record branding); API v2.5 healthy (2026-11-15 14:05 UTC); `/pricing` still 301→`/pricing/`→403; `/pricing.html` 200 — base tiers unchanged ($19→$299/mo) but per-additional-agent add-on dropped $9→$6/mo (first pricing change observed); AAE -02 unchanged — eighth quiet API/standards cycle |
| GitHub: Self | 1267→1266★, pushed 2026-11-13 |
| GitHub: Pubky | pkarr 468→469★, pkdns flat 197★, pubky-homeserver 89→91★, bitkit-core flat 5★; pushes 2026-10-27 through 2026-11-13 |
| GitHub: Nostr / Urbit / Hedera | NIPs 3135→3141★, pushed 2026-11-12; urbit/urbit 3628→3627★ and vere 80→79★ (both pushed 2026-11-14); Hedera Agent Kit flat 69★ (pushed 2026-11-12), did-method/did-sdk-java flat 27★/36★ |

## Interpretation

- No company-level repositioning this cycle; every tracked live vendor's title/meta is unchanged except where previously noted.
- Affinidi's blog cadence continues: the 2026-11-11 "runtime governance is a pre-flight check" post moves its agent-trust narrative toward pre-execution governance — the same framing cluster as the execution-gating projects tracked on the Archon page.
- MolTrust's per-agent price cut ($9→$6/mo) is its first commercial-surface change since tracking began; base tiers, API version, and draft status are all unchanged.
- KILT (sixteen sweeps) and Ceramic/3Box (fifteen sweeps) remain dark; both stay at low-pressure historical reference.

## Sources

- curl status/title/meta checks of tracked vendor sites, fetched 2026-11-15.
- GitHub REST API metadata for tracked repos, fetched 2026-11-15 with authenticated `gh api`.
- MolTrust live API and IETF Datatracker checks, fetched 2026-11-15.
