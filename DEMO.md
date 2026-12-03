# Sentinel — 3-minute demo script

**Setup before recording:** `cp .env.example .env` (key optional), `npm start`, open
http://localhost:4318. For a snappy, deterministic recording, pre-run
`npm run agent:demo` once so sample briefs and alerts already exist in the archive/logs,
then start the dashboard. Total runtime target: ~3 minutes.

---

### 0:00–0:25 — The problem
- Show the dashboard header. "Tokenized stocks like AAPLx and TSLAx trade on Solana 24/7 —
  including when Wall Street is closed. Their on-chain price can drift from the global
  price, and nobody watches that gap. Sentinel does — autonomously."
- Point at the **Data by CoinGecko API** attribution and the LIVE / SAMPLE badge:
  "Every number on this page is labelled — live data or sample data, never mixed silently."

### 0:25–1:10 — The board: two prices, one gap
- Walk the table columns: **Aggregated price** (CoinGecko's volume-weighted global price)
  vs **Solana DEX price** (the deepest on-chain market — Raydium, Orca, Meteora…).
- "Dislocation = (DEX − aggregated) / aggregated. Beyond ±1.5% the row turns red and the
  agent treats it as an event."
- Click a DISLOCATED row (sample mode: MSTRx +11.09%): open the detail panel.
  "Note the LOW-confidence flag — that gap sits on a DEX market with only $3.2k of daily
  volume, so Sentinel says 'probably a stale quote', not 'free money'. Honesty is a feature."
- Click NVDAx or AAPLx: a real, well-traded gap with full context — both prices, venue,
  volumes, mint address.

### 1:10–1:45 — The brief
- Open the archived brief for the most dislocated token (right panel, brief dropdown).
- "For every token beyond threshold, the agent writes an evidence-linked brief: both
  prices, the gap in dollars and percent, liquidity context, timestamps — and the caveat
  that CoinGecko exposes no official stock-exchange reference price, so we compare against
  the aggregated token price only. No invented numbers."

### 1:45–2:30 — The agent acts: simulated shock
- Click **⚠ Simulate dislocation shock**. "This is a labelled simulation: the DEX price of
  two in-threshold tokens is shocked −6% / +4.5% and their DEX volume cut 55%."
- Show the alert log filling in: **DISLOCATION_DETECTED** with before/after evidence
  ("−0.10% → −6.09%. Aggregated $737.16 → $737.16; Solana DEX $736.42 → $692.23"),
  plus **DEX_ACTIVITY_DROP** alerts.
- Scroll the agent cycle log: "Every cycle, the agent writes down what it did and why.
  The full history is in `logs/agent.jsonl` and `logs/alerts.jsonl`."

### 2:30–3:00 — Under the hood + close
- Show the terminal: `npm run agent -- --cycles 3 --interval 300` — "the same loop runs
  headless; the dashboard is just a window into it."
- Mention the key story: "Today this runs keyless: universe and aggregated prices from the
  CoinGecko categories and markets endpoints, DEX prices from tickers. Drop in the Analyst
  key and view B upgrades to the Onchain API — real pool reserves, real LIQUIDITY_DROP
  alerts — with zero code changes."
- Close: "Sentinel: a dislocation watchdog for tokenized stocks on Solana. It watches,
  it writes down why, and it never cries wolf without evidence. Data by CoinGecko API."

---

## Fallback plan (if live API is slow on recording day)
- Record against sample mode (`npm run agent:demo`, then `npm start` and use the
  sample/shock buttons). Everything above works identically offline; the SAMPLE DATA badge
  is visible throughout, which itself demonstrates the labelling discipline.
- Live facts safe to state on camera (verified 2026-12-03): 134 tokenized stocks with a
  Solana mint discovered live; ~20 deep-checked per keyless cycle; liquid majors within
  ±0.6% of the aggregated price; largest live gap seen NVDAON −1.23% (WATCH).
