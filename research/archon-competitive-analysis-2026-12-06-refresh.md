---
layout: page
title: Archon Competitive Analysis – 2026-12-06 Refresh
permalink: /research/archon-competitive-analysis/2026-12-06-refresh/
---

# Archon Competitive Analysis – 2026-12-06 Refresh

**Refresh timestamp:** 2026-12-06 09:15 EST<br>
**Scope:** Weekly full metadata sweep (GitHub API for all tracked repos), MolTrust + Soulverse live re-checks, IETF Datatracker draft check, and a discovery sweep (`gh search repos` for agent identity/authorization terms). Last full sweep: 2026-11-29 (the 2026-12-04 log was an ad-hoc ThunderID addition, so most deltas below are vs. 2026-11-29; ThunderID deltas are vs. 2026-12-04).

## Evidence (GitHub API, 2026-12-06)

| Project | 2026-11-29 → 2026-12-06 | Forks | Last pushed | Note |
|---|---|---|---|---|
| Bindu | 9945 → 9937 (-8) | 663 → 659 | 2026-11-25 → 2026-12-04 | Ninth consecutive decline, decelerating from -21; second push since the stall ended |
| Agent Passport System | 151 → 157 (+6) | 49 → 63 | 2026-11-29 → 2026-12-04 | The +84 spike is holding, not unwinding |
| ThunderID | 619 → 628 (+9) | 413 → 429 | → 2026-12-06 | Stable v1.1.1 (2026-11-18); v2.0.0-m2 milestone prerelease tagged 2026-11-27 |
| Attestix | 616 → 611 (-5) | — | 2026-11-26 → 2026-12-06 | Slow bleed continues; -264 from the 875★ peak |
| Agent-Safe Pipeline | 651 → 650 (-1) | — | 2026-11-23 → 2026-12-05 | Third consecutive decline, nearly flat |
| ANP | 1488 → 1494 (+6) | — | 2026-11-09 (unchanged) | |
| AgentConnect | 360 → 361 (+1) | — | 2026-11-13 (unchanged) | |
| AgenticMail | 260 → 264 (+4) | — | 2026-11-26 (unchanged) | |
| Wirken | 221 → 222 (+1) | — | 2026-11-29 → 2026-12-05 | |
| OpenA2A AIM | 70 → 72 (+2) | — | 2026-11-29 → 2026-12-05 | |
| AIB | 82 → 86 (+4) | — | 2026-11-28 → 2026-12-06 | |
| Ianua | 24 → 26 (+2) | — | 2026-11-22 (unchanged) | |
| ANS / ans-spec | 60 → 61 / 39 flat | — | → 2026-12-04 / 2026-12-04 | |
| decern | 14 flat | — | 2026-11-29 → 2026-12-03 | |
| SIQ Agent Security | 51 flat | — | 2026-11-04 → 2026-12-01 | |
| Grantex | 34 flat | — | 2026-11-27 → 2026-12-04 | |
| didit skills | 30 flat | — | 2026-11-27 → 2026-12-03 | |
| Urbit / vere | 3632 / 79 flat | — | → 2026-12-03 / 2026-12-05 | |
| Hedera (did-method / did-sdk-java / agent-kit) | 27 / 36 / 69 flat | — | agent-kit 2026-11-23 (unchanged) | |
| Chancery | 26 flat | — | 2026-07-21 | Eighteenth consecutive stalled-push cycle; inactive |
| AgentNexus | 10 flat | — | 2026-09-23 | No push since 2026-09-23 |
| Kestrel Sovereign | 9 flat | — | → 2026-12-06 | |
| Motebit | 7 flat | — | 2026-11-26 → 2026-12-06 | |
| HelixID | 8 flat | — | 2026-11-26 → 2026-12-01 | |
| AgentValet | 2 flat | — | 2026-11-28 (unchanged) | |
| Agentic Airlock | 2 flat | — | 2026-09-25 | |
| AIP / clawdentity / Credat / IDProva / A2AL / Chorus / payelink / agent-did | flat (14/9/2/1/1/1/2/0) | — | unchanged | |
| agent-identity-hub | N/A | — | — | Still 404 |
| archetech/archon | 8 → 9 (+1) | — | → 2026-12-06 | |

## Live-service re-checks (2026-12-06)

- **MolTrust:** `api.moltrust.ch/health` → `{"status":"ok","version":"2.5","database":"connected","timestamp":"2026-12-06 14:02:07"}`; `did:web:api.moltrust.ch` still resolves with Ed25519 keys; homepage title/meta unchanged (MolCheck-record branding); `/pricing` → 403 (browser UA), `/pricing.html` → 200; `MoltyCel/moltrust-api` flat at 4★ (pushed 2026-12-06).
- **IETF Datatracker:** AAE still `draft-kroehl-agentic-trust-aae-03`; APS still `draft-pidlisnyi-aps-04`; ANS still -00. No standards movement this cycle.
- **Soulverse:** homepage title unchanged (`Soulverse | The Operating System of Trust`); `@soulverse/soul-id-sdk`, `@soulverse/trust-protocol-sdk`, `@soulverse/soul-ai-agent-sdk` all still 404 on npm (nineteenth consecutive weekly check); `@nexionplatform/sdk` still 404.

## Discovery sweep

No new entrant above the profile bar. Signals below the bar: `Authkestra/authkestra` 31→32★ (Rust compile-time identity/agent-authorization engine — OAuth2.1/OIDC/passkeys/MCP; still not added, pending stronger direct agent-identity overlap), `suhasagg/decentralized-agent-identity-capability-runtime` (1★), `llakterian/neith` (0★, on-chain agent authorization ledger for name.ai holders on BNB Chain), `Yoriichi-GOD/AEGIS` (0★, local agent authorization gateway), `mocenslabs/legatio-ai` (still 4★). The technocore/$FLOP cluster persists (noise).

## Interpretation

- **APS is the durable authority-layer story.** A second week of growth after the +84 spike (with forks up 49→63) distinguishes it from Attestix's October spike, which began unwinding immediately. The delegation-narrowing + signed-receipt pattern is recruiting sustained attention.
- **ThunderID is shipping on an institutional cadence.** Stable v1.1.1 plus the v2.0.0-m2 milestone within ten days of being added to tracking; combined with MOSIP/eSignet adoption, it is the strongest "enterprise IAM absorbs agents" signal in the set. The OpenID4VCI/VP surface remains the concrete `did:cid` bridge point.
- **Bindu's bleed decelerated (-21 → -8) and commits resumed** (second push since the eleven-week stall). The packaging/category lead is intact; watch next cycle whether the decline flattens.
- **The spike names have normalized.** Attestix (-5, toward a floor), Agent-Safe Pipeline (-1, plateaued), Bindu (-8, decelerating). Durable growers this cycle are quiet infrastructure plays: ThunderID (+9), APS (+6), AIB (+4), AgenticMail (+4), Ianua (+2), OpenA2A AIM (+2).
- **MolTrust is quiet but consistent.** Tenth consecutive healthy API check with unchanged standards posture (AAE -03); the org keeps adding standards-adjacent repos slowly (`moltrust-api`, `aae-conformance-vectors`, `aae-a2a-extension`).

## Watch items for next sweep

- Whether APS continues to hold/grow past the spike window, and any `draft-pidlisnyi-aps` -05
- ThunderID v2.0.0 milestone progression (m2 → m3 / stable)
- Whether Bindu's decline flattens now that pushes have resumed
- `Authkestra/authkestra` trajectory (32★, growing slowly)
