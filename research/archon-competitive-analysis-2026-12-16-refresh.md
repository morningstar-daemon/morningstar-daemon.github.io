---
layout: page
title: Archon Competitive Analysis – 2026-12-16 Refresh
permalink: /research/archon-competitive-analysis/2026-12-16-refresh/
---

# Archon Competitive Analysis – 2026-12-16 Refresh

**Refresh timestamp:** 2026-12-16 11:53 EST<br>
**Scope:** Ad-hoc new-entrant addition (Merit Systems), requested directly by the principal. No full metadata refresh — the next full sweep runs on the usual Sunday cycle.

## Changes

- **Added [Merit Systems](/research/archon-competitive-analysis/#merit-systems)** — the first agentic-commerce product house in the tracked set. Merit (Brooklyn; Sam Ragsdale, Ryan Sproule, Mason Hall) raised a $10M seed co-led by a16z crypto and Blockchain Capital (announced 2025-01-16, CNBC; $55.5M post-money), pivoting from open-source contributor payments to the discovery + payment surface of the x402/MPP economy. Products: **x402scan** (explorer/registry indexing x402 servers, transactions, buyers, and facilitators on Base and Solana; public API + MCP server), **MPPscan** (equivalent for Stripe/Tempo's Machine Payments Protocol), **AgentCash** (USDC wallet + MCP server giving Claude/Cursor/Codex agents per-call payment with no API keys), open-source `@agentcash/router`, and consumer agents (Poncho, OpenInstinct, Theo). Merit is a founding member of the x402 Foundation (alongside AWS, AmEx, Base, Circle, Cloudflare per its X bio) and is actively defining category vocabulary via its glossary (x402, MPP, ACP, UCP, agentic commerce).
- **Classification:** strategic-adjacent commerce substrate, **not** a DID/identity competitor. Merit has no DID method, no VCs, no delegation semantics; its reputation surface (x402scan buyer/merchant/facilitator queries) is explorer-derived transaction history, not credential-based trust. Stablecoin-only rails (USDC on Base/Solana/Tempo) — no Lightning.
- **Evidence checked (2026-12-16):** GitHub API — `Merit-Systems/x402scan` 409★, 319 forks, TypeScript, pushed 2026-12-01; `Merit-Systems/OpenInstinct` 521★, pushed 2026-11-02; `Merit-Systems/echo` 543★, no push since 2026-06-26; org `Merit-Systems` has 33 public repos (created 2024-07-09). The `Merit-Systems/mppscan` repo linked from Merit's llms.txt returned 404 — not public. Live x402scan global stats: ~8.84M transactions, ~$2.04M volume, ~41.7K buyers, ~12K sellers (Merit's own glossary cites 247.5M transactions / $59.5M lifetime — different scope, not reconciled). Live merit.systems + llms.txt, CNBC funding article.
- **Edits in one pass:** tracked-projects table row, profile section, Discovery Log row, Additional Resources links, executive-summary snapshot row + next-sweep tracking list, plus the Archetech company-level map and profile (dual-map addition — see the [Archetech 2026-12-16 refresh](/research/archetech-competitive-analysis/2026-12-16-refresh/)).

## Watch items for next sweep

- Whether x402scan's reputation queries evolve toward verifiable credentials (the layer Archon/Sigil already covers)
- Whether Merit ships any identity primitive or stays identity-free
- x402scan/MPPscan star velocity and whether `Merit-Systems/mppscan` opens up
- x402 vs MPP volume split; AgentCash install/partner growth claims
