---
layout: page
title: Archon Competitive Analysis – 2026-11-22 Refresh
permalink: /research/archon-competitive-analysis/2026-11-22-refresh/
---

# Archon Competitive Analysis – 2026-11-22 Refresh

**Refresh timestamp:** 2026-11-22 09:10 EST<br>
**Scope:** Full GitHub metadata refresh for all tracked repos, discovery sweep, MolTrust/Soulverse live-surface re-checks, IETF draft checks.

## Evidence observed

| Surface | Current evidence |
|---|---|
| Bindu | 9983→9966★ (-17 — seventh consecutive weekly decline: -18, -5, -21, -15, -17, -17, -17); forks 665→664; no push since 2026-09-06 (eleven weeks); `create-bindu-agent` flat at 32★ |
| Attestix | 668→620★ (-48 — spike unwind re-accelerating; -255 from the 875★ peak), pushed 2026-11-21 |
| Agent-Safe Pipeline | 672→661★ (-11 — first decline since tracking began), pushed 2026-11-21 |
| ANS | impl repo 55→60★ (+5, pushed 2026-11-20); ans-spec 34→37★ (+3, pushed 2026-11-21) |
| Wirken | 214→219★ (+5), pushed 2026-11-22 |
| Mid-tier movers | ANP 1476→1481★ (pushed 2026-11-09); AgentConnect 360→359★ (pushed 2026-11-13); AgenticMail 254→257★ (pushed 2026-11-13); OpenA2A AIM 67→68★ (pushed 2026-11-22); AIB 79→80★ (pushed 2026-11-22); didit 28→29★ (pushed 2026-11-21) |
| Flat / stalled | APS flat 67★ (pushed 2026-11-18); decern flat 14★ (pushed 2026-11-22); SIQ flat 50★ (pushed 2026-11-04); Grantex flat 34★ (pushed 2026-11-22); Chancery flat 26★, no push since 2026-07-21 (sixteenth stalled cycle); AgentValet flat 2★ (pushed 2026-11-22); Kestrel/HelixID/MoltyCel pushed 2026-11-22; Motebit pushed 2026-11-21; agent-identity-hub still 404 |
| Urbit | urbit flat 3627★, vere flat 79★; pushed 2026-11-19 / 2026-11-20 |
| Hedera | did-method 27★ / did-sdk-java 36★ / Agent Kit 69★ — all flat; Agent Kit pushed 2026-11-21 |
| New entrant: Ianua | `IanuaIDP/ianua`, 16★/0 forks, source-available, Rust, created 2026-11-09, pushed 2026-11-18 — self-hosted IdP + access gateway; agents get own key pairs + borrowed access that can only narrow, spend caps, human approval, mid-task stop, fail-closed per-request audit; README verified before adding; joins the Chancery/AgentValet/AIB enterprise auth-stack cluster |
| MolTrust | API v2.5 healthy (2026-11-22 14:03 UTC via `api.moltrust.ch/health`); did:web resolves; homepage title/meta unchanged; `/pricing` still 301→`/pricing/`; `/pricing.html` 200 — base tiers unchanged ($19/$299/mo, $6/mo add-on) but page now lists line items not recorded in prior snapshots ($3.50/agent beyond 75, $29 workspace + $12/agent plan, per-read $0.01/$0.02 pricing, uniform 12-month evidence retention); `MoltyCel/moltrust-api` flat at 4★ (pushed 2026-11-22) |
| IETF drafts | **AAE advanced -02 → -03 (Datatracker "Last updated 2026-11-15")** — first standards-track movement in nine cycles; APS still -04 (2026-09-28); ANS still -00 |
| Soulverse | npm SDK packages still 404 (seventeenth consecutive week); `@nexionplatform/sdk` still 404; homepage title unchanged |
| Discovery sweep | No other entrant above the profile bar; signals: `setyamickala/airdrop-agent` (98★, airdrop-farming operator — noise-adjacent), `ranajahanzaib/ai-agent-permission-enforcer` (3★, Cedar gateway), `stratiumdata/stratium` (2★, per-tool-call authz), `AluminumShark/lockwalk` (2★, authz test coverage), `kevinswiber/whosonfirst.ai` (2★, authN/authZ field guide), `richard-craig/veridact` (0★, did:webvh + VC-over-ACME spec), `edisonduran/agent-did-interop` (0★, interop fixtures); technocore/$FLOP cluster persists (noise) |
| Archon | 7→8★, pushed 2026-11-22 |

## Interpretation

- **Bindu's decline is a metronome:** seven consecutive weekly star losses at a steady ~-17/week clip and eleven commit-free weeks. The DX/category lead persists, but nothing about the trend is reversing.
- **The spike names are deflating together:** Attestix (-48, re-accelerating), Agent-Safe Pipeline (-11, first decline), Bindu (-17). The durable growers this cycle are quiet infrastructure plays: ANS (+5/+3), Wirken (+5), AgenticMail (+3).
- **MolTrust moved on standards and pricing in the same week:** AAE -03 (first draft advance in nine cycles) plus new pricing line items (per-read pricing, workspace tier). Commercial packaging is being actively iterated even while the API stays at v2.5.
- **Ianua confirms the self-hosted gateway pattern has legs:** "agent gets its own identity and only-narrowing borrowed access" is Archon's delegation story restated for ops teams that want Postgres and a dashboard. The structural counter is unchanged: operator-issued authority vs. verifier-independent `did:cid` credentials and receipts.
- **Chancery's stall hit sixteen cycles**; it stays demoted to inactive. The live IdP/gateway energy in the cluster has moved to AIB, OpenA2A AIM, and now Ianua.

## Sources

- GitHub REST API metadata for all tracked repos, fetched 2026-11-22 with authenticated `gh api` (account `morningstar-daemon`).
- GitHub repo search (`gh search repos`) for agent identity/authorization/DID terms, 2026-11-22.
- curl checks of moltrust.ch surfaces and api.moltrust.ch/health, npm registry checks for Soulverse/NexionPlatform packages, IETF Datatracker draft pages — all fetched 2026-11-22.
