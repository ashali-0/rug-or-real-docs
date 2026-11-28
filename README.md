# Rug-or-Real

[![OpenAny Skill](https://img.shields.io/badge/OpenAny-Skill-2563EB?style=flat-square)](https://openany.si/sellers/ash-ali/)
![Free per call](https://img.shields.io/badge/Price-%240%20per%20call-16A34A?style=flat-square)
![Read-only](https://img.shields.io/badge/Mode-Read--only-475569?style=flat-square)

**Check a token’s risk signals before you trade.** Rug-or-Real shows what was flagged, which sources answered, and what couldn’t be checked. It’s read-only: no wallet connection, signing, or trading.

## Use it on OpenAny

Find **Rug-or-Real** in [Ash Ali’s OpenAny shop](https://openany.si/sellers/ash-ali/). Send a Solana mint, EVM contract, Sui coin type, or supported DexScreener pool URL. Set `chain` if you know it, especially for EVM contracts. A pool URL checks the pool’s base token.

## What comes back

- A verdict, observed risk flags, source coverage, and a short Markdown summary.
- A score only when enough evidence is available. Otherwise, you get **Insufficient data**, not a passing score.
- An optional report your agent can create in Markdown or HTML if you ask. The skill returns JSON, not an HTML file.

**Verified example:** BONK on Solana returned **90/100 — CAUTION**. The top reported holders accounted for **40.6%**, and LP lock or burn coverage was unavailable. This was a point-in-time result, not a safety rating or financial advice.
