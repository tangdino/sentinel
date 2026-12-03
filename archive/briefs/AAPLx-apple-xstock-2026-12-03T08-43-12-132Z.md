# Sentinel Dislocation Brief — AAPLx (Apple xStock)

- **Status:** DISLOCATED — dislocation **-5.60%** (DEX_DISCOUNT), threshold 1.5%
- **Solana mint:** `XsbEhLAtcf6HdfpFZ5xEMdqW8nfAvcsP5bdudRLJzJp` · CoinGecko id: `apple-xstock`
- **Data fetched:** 2026-12-03T08:43:12.132Z · **Source:** SAMPLE DATA (bundled demo dataset — not live market data)
- **Attribution:** Data by CoinGecko API

## The two prices (evidence)
- **Aggregated price (view A):** **$350.68** — CoinGecko /coins/markets, volume-weighted across all tracked venues [fetched 2026-12-03T08:43:12.132Z]
- **Solana DEX price (view B):** **$331.04** on **Orca** — source: CoinGecko /coins/{id}/tickers (deepest tracked Solana DEX market)
- **Gap:** $19.64 per token = **-5.60%** vs the aggregated reference

## Liquidity context
- Pool reserve: **not available in keyless mode** — the Onchain pool endpoint requires an API key, and tickers do not expose reserve. Sentinel reports the DEX activity proxy below instead of inventing a figure.
- Deepest-DEX 24h volume: **$402,150**
- All-venue 24h volume: **$5,879,706** · market cap: **$12,714,565**
- 24h change (aggregated): **-0.62%**
- Confidence: **OK**

## Reading
- The token trades at a **discount on Solana** vs the global aggregated price. If redemption/mint arbitrage is open, this gap is the kind that normally gets bought up — persistent discounts usually mean thin liquidity or redemption friction.
- Note: CoinGecko does not expose an official underlying-equity (stock exchange) reference price in these endpoints, so this brief compares the token against CoinGecko's aggregated token price only — not against the NASDAQ/NYSE price of the underlying stock.

*Generated autonomously by Sentinel. Monitoring only — not financial advice, and no trades are placed.*