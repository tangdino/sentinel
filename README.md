# 🛰️ Sentinel — Tokenized-Stock Dislocation Agent for Solana

**Built for the Superteam × CoinGecko "Long Tail" Hackathon — Trading & Financial Markets track.**

Tokenized stocks (xStocks and peers) trade on Solana around the clock — including nights,
weekends and holidays, when the underlying stock exchanges are closed. Their on-chain price
can drift away from the global market price, and today nobody watches that gap systematically.
Sentinel is an autonomous agent that does: it discovers the tokenized-stock universe on
Solana, pulls **two independent CoinGecko prices** for each token — the aggregated global
price and the actual Solana DEX price — computes the **dislocation** between them, keeps
watching in a loop, writes evidence-linked briefs for the most dislocated tokens, and raises
alerts the moment a gap opens, widens, closes, or DEX activity collapses.

**Data by CoinGecko API.**

---

## Dashboard

![Sentinel dashboard — dislocation board with stale-quote guard, Analyst plan](screenshots/dashboard.png)

*Live dashboard from an Analyst-plan run: the dislocation board over the tokenized-stock
universe. Note the STALE QUOTE badges — pools with no real 24h trading are displayed but
never alerted on — alongside the one genuine DISLOCATED token (STRCX) and its brief.*

## Quick start

Requirements: Node.js ≥ 20. **Zero npm dependencies** — nothing to install.

```bash
# 1. (optional) configure an API key — the app also runs keyless, see below
cp .env.example .env        # then paste your CoinGecko key into .env

# 2. dashboard (runs one scan on boot)
npm start                   # -> http://localhost:4318

# 3. or just the agent loop in the terminal
npm run agent -- --cycles 3 --interval 300
```

Offline / demo mode (no network, no key): everything runs end-to-end on a bundled synthetic
dataset that is labelled **SAMPLE DATA** everywhere it appears:

```bash
npm run agent:demo          # 2 sample cycles; cycle 2 applies a labelled simulated shock
npm start                   # then use the "sample data" / "simulate shock" buttons in the UI
```

A keyless live cycle takes ~3 minutes: the free CoinGecko tier allows only ~5–15 calls/min,
so the client paces requests (~4.5 s apart) and the deep-check budget is capped (see
Limitations). With an Analyst key the same cycle takes seconds and can cover more tokens
(`DEEP_LIMIT` in `.env`).

## How it works

```
CoinGecko categories ──> Universe discovery ──> DEX view fetcher ──> Dislocation engine
 (xstocks-ecosystem,      (Solana mints via       (Onchain API with     (DEX − aggregated)
  tokenized-stock)          /coins/list)            a key; tickers          │
                                                    keyless)               ├──> Briefs (archive/briefs/)
                                                                           └──> Monitor ──> Alert log (logs/alerts.jsonl)
                                                                                Agent log ──> logs/agent.jsonl
```

1. **Universe discovery** (`src/coingecko.js`) — fetches CoinGecko's `xstocks-ecosystem`
   and `tokenized-stock` category listings via `/coins/markets`, then resolves each coin's
   **Solana mint address** from one cached `/coins/list?include_platform=true` call. Only
   tokens with a Solana mint enter the universe. If live discovery fails entirely, a curated
   fallback universe (captured from live CoinGecko data on 2026-12-03, labelled as fallback)
   and finally the bundled sample dataset keep the app runnable.
2. **Two price views** — for the top tokens by market cap ("deep-checks"):
   - **View A, aggregated price:** `/coins/markets` `current_price` — CoinGecko's
     volume-weighted price across every venue it tracks.
   - **View B, Solana DEX price:** with an API key, the Onchain API's deepest Solana pool
     for the mint (`/onchain/networks/solana/tokens/{mint}/pools`), which also yields the
     true pool reserve. Keyless, the Onchain per-token endpoints are gated (HTTP 401), so
     view B comes from `/coins/{id}/tickers`: Solana DEX markets are identified by the
     ticker's `base` being the token's mint address on a known Solana DEX (Raydium, Orca,
     Meteora, …); the deepest non-stale, non-anomalous market wins.
3. **Dislocation engine** (`src/dislocation.js`) — see the definition below. Tokens are
   flagged `DISLOCATED` (|gap| ≥ 1.5%), `WATCH` (≥ 0.75%) or `ALIGNED`, with a LOW
   confidence flag when the deepest DEX market traded < $10k in 24h. When that market
   traded < $1k in 24h the quote is not a live price at all: the token is flagged
   `STALE_QUOTE` instead — the gap is still displayed, but it never alerts, never gets
   a brief and never headlines as a dislocation. (Added after the first Analyst-key
   live run surfaced dead pools quoting phantom +200–700% gaps.)
4. **Briefs** (`src/briefs.js`) — for the most dislocated tokens, a markdown brief quoting
   both prices, the gap, liquidity context and fetch timestamps. Archived in
   `archive/briefs/`, rendered in the dashboard.
5. **Monitor** (`src/monitor.js`) — each scan is diffed against the previous snapshot:
   `DISLOCATION_DETECTED` (crossed 1.5%), `DISLOCATION_WIDENED` (+1.0 pt while out),
   `DISLOCATION_CLOSED`, `LIQUIDITY_DROP` (true reserve −30%, Onchain mode only),
   `DEX_ACTIVITY_DROP` (same-venue DEX 24h volume −50%, the keyless activity proxy —
   named honestly, it is not a reserve measurement), `NEW_ENTRY`. Alerts append to
   `logs/alerts.jsonl` with before/after evidence; every cycle logs its decisions to
   `logs/agent.jsonl`.
6. **Simulated shock** — `--shock` (or the dashboard button) moves the DEX price of two
   in-threshold tokens (−6% / +4.5%) and cuts their DEX volume 55%, proving the alert path
   offline. Shock data is labelled **SIMULATED** in the UI, logs and alerts, and is never
   mixed into real data silently.

## The dislocation definition

```
dislocation % = (Solana DEX price − aggregated price) / aggregated price × 100
```

The aggregated price is the best available global reference for the token; the DEX price is
what a Solana user can actually execute at. Their gap is the **on-chain premium/discount** —
exactly what an arbitrageur or a risk monitor cares about. A positive value means the token
is more expensive on Solana than globally; negative means cheaper on-chain.

**What Sentinel deliberately does NOT claim:** CoinGecko's API does not expose an official
underlying-equity reference price (e.g. the NASDAQ last trade of AAPL) in these endpoints,
so Sentinel never compares against the stock-exchange price. The reference is CoinGecko's
own aggregated token price, and every brief repeats this caveat.

## How the CoinGecko API is used

| Endpoint | Used for | Keyless? |
|---|---|---|
| `GET /coins/markets?category=xstocks-ecosystem` (×2 pages) | Universe + aggregated price (view A) | ✅ |
| `GET /coins/markets?category=tokenized-stock` | Universe broadening (Ondo etc.) | ✅ |
| `GET /coins/list?include_platform=true` | Solana mint per coin (cached 6 h) | ✅ |
| `GET /coins/{id}/tickers` | Solana DEX price (view B, keyless path) | ✅ |
| `GET /onchain/networks/solana/tokens/{mint}/pools` | DEX price + pool reserve (view B, keyed path) | ❌ 401 without a key |
| `GET /onchain/search/pools`, `GET /onchain/simple/.../token_price/{mint}` | (probed, not used) | ❌ 401 without a key |

Client behaviour: `.env`-driven key/plan switching (`COINGECKO_API_KEY`,
`COINGECKO_API_PLAN=pro|demo`; pro → `pro-api.coingecko.com` + `x-cg-pro-api-key` header),
in-memory response caching with per-endpoint TTLs, request pacing, exponential backoff on
HTTP 429. **No real key is ever committed** — only `.env.example` ships; `.env` is
git-ignored (a leaked key disqualifies the hackathon entry).

## How Solana is involved

- The universe is defined by **Solana mint addresses**: a tokenized stock only counts if
  CoinGecko lists a Solana deployment for it.
- View B is the price in **Solana on-chain DEX pools** (Raydium, Orca, Meteora, Byreal,
  Manifest, …) — with a key, read directly from the Onchain API's Solana network data,
  including pool addresses and reserves.
- The dislocations Sentinel detects exist precisely because these tokens trade on Solana
  24/7 while their reference markets do not.

## Verified behaviour (2026-12-03, keyless, live)

- Universe discovered live: **134 tokenized stocks with a Solana mint** (209 category
  members seen; 75 skipped for having no Solana platform).
- Deep-check: 20 of 36 attempted tokens returned a live Solana DEX view (the rest — mostly
  Ondo-issued tokens whose Solana mint has no tracked DEX market — are reported
  `NO_DEX_VIEW`, not silently dropped).
- Largest live dislocation seen: **NVDAON −1.23%** (WATCH, below the 1.5% alert threshold);
  the liquid xStocks majors sat within ±0.6% of the aggregated price. No live token crossed
  the threshold during verification, so no live brief was written — briefs and
  `DISLOCATION_DETECTED` alerts are proven end-to-end by the labelled sample + simulated
  shock demo (`npm run agent:demo`), and the monitor did fire live `NEW_ENTRY` and
  same-venue activity alerts between the two verification scans.
- Sample/shock path verified: cycle 2 of `npm run agent:demo` fires
  `DISLOCATION_DETECTED` (SPYx −0.10% → −6.09%, SPCXx −1.20% → +3.25%) with full
  before/after evidence in `logs/alerts.jsonl`.

## Honest limitations

- **Keyless Onchain gating.** Per-token pool prices and reserves need an API key; keyless
  view B comes from tickers, which expose no pool reserve and no pool address. In keyless
  mode "liquidity" on the board is the deepest-DEX 24h volume, labelled as such.
- **Deep-check budget.** At free-tier pacing, a cycle can only afford ~36 ticker calls, so
  ~20–24 tokens get a DEX view per cycle, chosen by market cap. `DEEP_LIMIT` + a key lifts
  this substantially.
- **Deepest-market switching.** The keyless DEX view tracks the deepest market per scan;
  the monitor therefore only compares DEX volume like-for-like (same venue) before raising
  an activity alert.
- **No underlying reference price.** See the definition section — gaps are vs CoinGecko's
  aggregated token price, not vs the stock exchange.
- **Monitoring only.** Sentinel never trades, signs, or moves funds. It watches and writes.

## File layout

```
src/coingecko.js    CoinGecko client: universe discovery, both price views, cache/pacing/backoff
src/dislocation.js  Dislocation definition, thresholds, confidence flags
src/monitor.js      Snapshot diffing -> alert log; agent cycle log
src/briefs.js       Evidence-linked dislocation briefs (archive/briefs/)
src/agent.js        Agent loop + simulated shock
src/server.js       Dashboard server (port 4318)
public/index.html   Single-page dashboard
data/               universe-fallback.json (curated, labelled), sample-stocks.json (synthetic, labelled)
logs/               alerts.jsonl, agent.jsonl (runtime, git-ignored)
```

*Sentinel — research/monitoring only, not financial advice. Data by CoinGecko API.*
