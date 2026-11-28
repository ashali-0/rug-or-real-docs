# Rug-or-Real

[![OpenAny Skill](https://img.shields.io/badge/OpenAny-Skill-2563EB?style=flat-square)](https://openany.si/sellers/ash-ali/)
![Free per call](https://img.shields.io/badge/Price-%240%20per%20call-16A34A?style=flat-square)
![Read-only](https://img.shields.io/badge/Mode-Read--only-475569?style=flat-square)
![Supported networks](https://img.shields.io/badge/Networks-17-7C3AED?style=flat-square)

**One OpenAny call checks one token on one chain.** Rug-or-Real combines market and contract data into a read-only risk snapshot: observed flags, source coverage, and a score when the evidence is sufficient. It never connects a wallet, signs a transaction, or trades.

## 17 supported networks

| Family | Accepted `chain` values |
| --- | --- |
| EVM (15) | `ethereum`, `base`, `arbitrum`, `optimism`, `bsc`, `polygon`, `avalanche`, `fantom`, `linea`, `scroll`, `blast`, `sonic`, `cronos`, `gnosis`, `pulsechain` |
| Solana | `solana` |
| Sui | `sui` |

These are accepted networks, not a guarantee that every provider covers every chain or token. Check `source_status` and `missing_checks` for each scan.

## Quick start

Find **Rug-or-Real** in [Ash Ali’s OpenAny shop](https://openany.si/sellers/ash-ali/). Pass a Solana mint, EVM contract address, Sui coin type, or supported DexScreener pool URL as `address`. For example:

```json
{"address":"DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263","chain":"solana"}
```

`chain` defaults to `auto`. For an EVM address, `auto` uses DexScreener and selects a chain only if the address is an exact base-token match on exactly one supported EVM chain; otherwise, specify the chain. A pool URL resolves to the pool’s **base token**, not the pool contract or quote token.

## What one call checks

After resolving the token and chain, an uncached scan requests its sources in parallel through OpenAny. The provider calls depend on the chain family:

| Chain family | Upstream calls | Sources and signals |
| --- | ---: | --- |
| Solana | 6 | **DexScreener** pools and paid orders; **GoPlus** Solana token security; **RugCheck** token report and insider graph; **Jupiter** fallback USD price. Covers mint/freeze authorities and reported holder concentration where data is available. The insider graph is context, not scored. |
| EVM | 5 | **DexScreener** pools and paid orders; **GoPlus** token security and beta rug-pull detection; **Sourcify** contract source verification. Looks for reported sell restrictions, taxes, admin controls, holder concentration, and LP lock or burn data. |
| Sui | 2 | **DexScreener** pools and **GoPlus** Sui token security. Looks for mintability, package upgrade permissions, and reported holder concentration. |

A pool URL lookup or EVM auto-detection adds **one** DexScreener request before the parallel checks. A scan uses only the sources relevant to that chain; it does not call all five providers every time.

## How to read the result

- **Market data:** Liquidity and 24h volume aggregate up to the five most liquid matched pools, when available. Trading activity and price change come from the most liquid matched pool.
- **Scoring:** A rule-based score from 0 to 100 requires matched-pool liquidity, reported holder concentration, and core contract checks. EVM also requires trading-tax and fee-control data. If essential evidence is missing, `scan_status` is `insufficient_data` and `score` is `null`; observed flags still appear under `findings`. Optional gaps such as LP lock coverage can coexist with a score.
- **Output:** JSON includes `verdict`, `score`, `findings`, `metrics`, `sources_used`, `source_status`, `missing_checks`, and `summary_markdown`. The buyer’s agent can turn the result into a Markdown or HTML report on request; the API does not return an HTML file.

**Verified example:** BONK on Solana returned **90/100 — CAUTION**. The top reported holders accounted for **40.6%**, and LP lock or burn coverage was unavailable. This was a point-in-time snapshot, not a safety guarantee or financial advice.
