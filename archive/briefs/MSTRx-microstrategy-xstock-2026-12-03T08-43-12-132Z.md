# Sentinel Dislocation Brief — MSTRx (MicroStrategy xStock)

- **Status:** DISLOCATED — dislocation **+11.09%** (DEX_PREMIUM), threshold 1.5%
- **Solana mint:** `XsP7xzNPvEHS1m6qfanPUGjNmdnmsLKEoNAnHjdxxyZ` · CoinGecko id: `microstrategy-xstock`
- **Data fetched:** 2026-12-03T08:43:12.132Z · **Source:** SAMPLE DATA (bundled demo dataset — not live market data)
- **Attribution:** Data by CoinGecko API

## The two prices (evidence)
- **Aggregated price (view A):** **$78.06** — CoinGecko /coins/markets, volume-weighted across all tracked venues [fetched 2026-12-03T08:43:12.132Z]
- **Solana DEX price (view B):** **$86.72** on **Manifest** — source: CoinGecko /coins/{id}/tickers (deepest tracked Solana DEX market)
- **Gap:** $8.66 per token = **+11.09%** vs the aggregated reference

## Liquidity context
- Pool reserve: **not available in keyless mode** — the Onchain pool endpoint requires an API key, and tickers do not expose reserve. Sentinel reports the DEX activity proxy below instead of inventing a figure.
- Deepest-DEX 24h volume: **$3,200**
- All-venue 24h volume: **$2,780,691** · market cap: **$89,863,511**
- 24h change (aggregated): **-2.03%**
- Confidence: **LOW** — deepest DEX market traded < $10k in 24h, so this gap may be a stale/illiquid quote rather than an executable dislocation

## Reading
- The token trades at a **premium on Solana** vs the global aggregated price. Holders on Solana could in principle sell into the premium; minting/redeeming through the issuer or bridging supply is what normally closes it.
- Note: CoinGecko does not expose an official underlying-equity (stock exchange) reference price in these endpoints, so this brief compares the token against CoinGecko's aggregated token price only — not against the NASDAQ/NYSE price of the underlying stock.

*Generated autonomously by Sentinel. Monitoring only — not financial advice, and no trades are placed.*