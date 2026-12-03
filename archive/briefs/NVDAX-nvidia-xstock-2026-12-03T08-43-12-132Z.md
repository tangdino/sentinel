# Sentinel Dislocation Brief — NVDAX (NVIDIA xStock)

- **Status:** DISLOCATED — dislocation **+3.80%** (DEX_PREMIUM), threshold 1.5%
- **Solana mint:** `Xsc9qvGR1efVDFGLrVsmkzv3qi45LTBjeUKSPmx9qEh` · CoinGecko id: `nvidia-xstock`
- **Data fetched:** 2026-12-03T08:43:12.132Z · **Source:** SAMPLE DATA (bundled demo dataset — not live market data)
- **Attribution:** Data by CoinGecko API

## The two prices (evidence)
- **Aggregated price (view A):** **$152.03** — CoinGecko /coins/markets, volume-weighted across all tracked venues [fetched 2026-12-03T08:43:12.132Z]
- **Solana DEX price (view B):** **$157.81** on **Raydium (CLMM)** — source: CoinGecko /coins/{id}/tickers (deepest tracked Solana DEX market)
- **Gap:** $5.78 per token = **+3.80%** vs the aggregated reference

## Liquidity context
- Pool reserve: **not available in keyless mode** — the Onchain pool endpoint requires an API key, and tickers do not expose reserve. Sentinel reports the DEX activity proxy below instead of inventing a figure.
- Deepest-DEX 24h volume: **$812,400**
- All-venue 24h volume: **$14,187,562** · market cap: **$137,682,047**
- 24h change (aggregated): **+1.84%**
- Confidence: **OK**

## Reading
- The token trades at a **premium on Solana** vs the global aggregated price. Holders on Solana could in principle sell into the premium; minting/redeeming through the issuer or bridging supply is what normally closes it.
- Note: CoinGecko does not expose an official underlying-equity (stock exchange) reference price in these endpoints, so this brief compares the token against CoinGecko's aggregated token price only — not against the NASDAQ/NYSE price of the underlying stock.

*Generated autonomously by Sentinel. Monitoring only — not financial advice, and no trades are placed.*