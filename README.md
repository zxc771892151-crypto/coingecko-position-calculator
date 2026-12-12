# Solana Position Calculator & Risk Dashboard

**Track:** Long Tail: Trading & Financial Markets with CoinGecko Data  
**Hackathon:** CoinGecko × Superteam Earn — Long Tail Hackathon  
**Submission deadline (per Superteam Earn):** 15 Dec 2026, 23:59 UTC  
**Stack:** Pure frontend static page — HTML / CSS / JavaScript, no backend, no build step, no API key.

> A one-page tool for Solana traders: pick a token, enter margin / leverage / entry / stop-loss / take-profit, and it calculates position size, liquidation price, potential P&L, risk:reward, fees and slippage — plus a simple risk score grounded in live CoinGecko data.

## What it does

| Feature | Detail |
|---|---|
| Live prices | SOL, BONK, JUP, RAY, PYTH from CoinGecko, auto-refresh every 60 s |
| Any token lookup | Type a CoinGecko ID (e.g. `solana`) or symbol, or a Solana mint address (base58) |
| Position sizing | Notional = margin × leverage; size (coins) = notional ÷ entry price |
| Liquidation price | Approximate, isolated margin, maintenance margin 0.5%: Long `entry × (1 − 1/L + 0.005)`, Short `entry × (1 + 1/L − 0.005)` |
| P&L | Stop-loss and take-profit P&L in USDT and as % of margin |
| Risk:Reward | Take-profit gain ÷ stop-loss loss |
| Fees & slippage | Taker fee (default 0.05% per side, editable) × 2, plus 0.1% slippage estimate |
| Risk score 0–100 | Leverage, stop-loss % of margin, \|24h change\|, 24h volume / market-cap (liquidity). Higher = riskier. Labelled Low / Medium / High |
| Market table | The five example tokens with live price, 24h change, volume and market cap |

### Worked example (verified by hand)

Margin $1,000, leverage 5×, entry $185.42, stop-loss $175, take-profit $210, long:

- Notional = $5,000; size = 26.9658 coins
- Liquidation ≈ $149.26; stop-loss P&L ≈ −$280.98 (−28.1% of margin); take-profit P&L ≈ +$662.82 (+66.3%); R:R ≈ 2.36 : 1

## How to run locally

No install, no key, no server required:

```bash
# Option A — just open it
open index.html            # macOS
# or double-click index.html in your file manager

# Option B — serve it (recommended, avoids file:// fetch quirks in some browsers)
python3 -m http.server 8000
# then open http://localhost:8000
```

Then: pick a token → click “Use live price as entry” → fill in stop-loss / take-profit → click **Calculate**.

## How CoinGecko API is used

All calls are made directly from the browser to CoinGecko's **free public endpoints, with no API key**:

- `GET /api/v3/simple/price?ids=solana,bonk,jupiter-exchange-solana,raydium,pyth-network&vs_currencies=usd&include_24hr_change=true&include_24hr_vol=true&include_market_cap=true`
  — live price, 24h change, volume and market cap for the five example tokens.
- `GET /api/v3/coins/markets?vs_currency=usd&ids=…&price_change_percentage=24h`
  — the comparison table.
- `GET /api/v3/search?query=…`
  — resolving a typed symbol / name to a CoinGecko ID.

**Important, re-verified 2026-12-10:** CoinGecko's Onchain endpoint
`/onchain/networks/solana/tokens/{address}` **does return data without a Pro API key** for Wrapped SOL (tested 2026-12-10, HTTP 200, price $62.39), so this prototype now tries it first for a raw Solana mint address, and only falls back to the free DexScreener token API (`api.dexscreener.com/latest/dex/tokens/{address}`) if CoinGecko fails, labelling that source in the UI. CoinGecko remains the primary source for every named token.

**Fallback:** if the CoinGecko API is unreachable or rate-limited (HTTP 429), the page switches to a clearly labelled offline sample snapshot (live values checked 2026-12-09 19:02 UTC: SOL $62.15, BONK $0.00000191, JUP $0.2025, RAY $1.19, PYTH $0.0410) — it never silently presents sample data as live.

**Correct CoinGecko IDs used:** `solana`, `bonk`, `jupiter-exchange-solana` (note: `jupiter` is a different, unrelated project), `raydium`, `pyth-network`.

## How Solana is used

This is a new project built during the Long Tail hackathon (December 2026). Solana use is via Solana onchain data: raw Solana mint addresses are resolved through CoinGecko Onchain (`/onchain/networks/solana/tokens/{address}`, Solana network), and every example token and market is a Solana-ecosystem token.

- Every example token is a Solana-ecosystem token; prices are Solana-market prices.
- The calculator models Solana perpetual-style position sizing: margin × leverage, with a maintenance-margin liquidation model.
- Token addresses are Solana mint addresses (base58, 32–44 characters), e.g. wrapped SOL `So11111111111111111111111111111111111111112`.
- No wallet connection, no on-chain transaction, no private key is ever requested.

## Project structure

```
coingecko-position-calculator/
├── index.html        # the whole app (HTML + CSS + JS, single file)
├── README.md         # this file
├── .env.example      # comment-only placeholder — this project needs no key
├── DEMO_SCRIPT.md / DEMO_VOICEOVER.md  # ≤3 min demo video script
├── SCREENSHOTS.md    # screenshot capture procedure
└── screenshots/      # 4 submission screenshots
```

## .env

No secret is needed. `.env.example` is intentionally empty — copy it only if a future version adds an optional CoinGecko Pro key:

```bash
cp .env.example .env
# COINGECKO_API_KEY=   # optional, leave empty for the free endpoints
```

**Do not commit a real key.** This repository contains none.

## Screenshots

Captured 2026-12-10 with live CoinGecko prices (SOL $60.73 at capture time) in `screenshots/`:

| File | Content |
|---|---|
| `screenshots/screenshot-1-dashboard.png` | Hero + live-price card (SOL $60.73, +0.73% 24h, labelled “CoinGecko 免费公开 API（实时）”) |
| `screenshots/screenshot-2-calculation.png` | Completed calculation: margin $1,000, 5×, entry $60.73, SL $57.69 (−5%), TP $66.80 (+10%) → notional $5,000, size 82.33 SOL, liquidation $48.89, R:R 2.00:1, SL −$250.29 / TP +$499.75 |
| `screenshots/screenshot-3-risk-score.png` | Risk-score panel: 51 / 100, 中等风险, with reason and warning |
| `screenshots/screenshot-4-market-table.png` | Market table: SOL / BONK / JUP / RAY / PYTH with live price, 24h change, volume, market cap |

See `SCREENSHOTS.md` for the capture procedure (headless Chromium, 1280×900).

![Dashboard with live CoinGecko prices](screenshots/screenshot-1-dashboard.png)
![Position calculation result](screenshots/screenshot-2-calculation.png)
![Risk score panel](screenshots/screenshot-3-risk-score.png)
![Market table](screenshots/screenshot-4-market-table.png)

## Deployment

Pure static site — one HTML file, no build step, no server, no environment variable. Any static host works.

### Option A — Vercel (no CLI login needed for drag-and-drop)

1. Open [vercel.com/new](https://vercel.com/new) and sign in (or use the Vercel CLI: `npm i -g vercel`, then `vercel` in this folder).
2. Drag this whole folder onto the dashboard, or import the GitHub repo once it exists.
3. No build command, no output directory to set — the project root already contains `index.html`.
4. Deploy. The live URL looks like `https://coingecko-position-calculator.vercel.app`.

### Option B — Netlify (drag-and-drop)

1. Open [app.netlify.com/drop](https://app.netlify.com/drop) and sign in.
2. Drag this whole folder onto the page.
3. No build command, no publish directory to set — `index.html` is at the root.
4. Deploy. The live URL looks like `https://coingecko-position-calculator.netlify.app`.

### Option C — GitHub Pages (free, from the public repo)

1. Push this folder to a public repo (e.g. `coingecko-position-calculator`) on the `main` branch.
2. Repo → Settings → Pages → Build and deployment → Source: **Deploy from a branch**.
3. Branch: `main`, folder: `/ (root)`. Save.
4. Wait ~1 minute. The live URL is `https://<username>.github.io/coingecko-position-calculator/`.

> **Live demo (deployed 2026-12-12 via GitHub Pages):** https://zxc771892151-crypto.github.io/coingecko-position-calculator/
>
> **Public repo:** https://github.com/zxc771892151-crypto/coingecko-position-calculator

## Submission checklist (Superteam Earn, Trading track)

- [x] Public GitHub repo — https://github.com/zxc771892151-crypto/coingecko-position-calculator
- [x] Live demo link — https://zxc771892151-crypto.github.io/coingecko-position-calculator/
- [ ] Demo video (≤ 3 min) — script ready (`DEMO_SCRIPT.md`), still to record
- [x] 4 screenshots — in `screenshots/` (see above)
- [x] README with setup steps, “How CoinGecko API is used”, “How Solana is used”, `.env.example` with no real key

## Limitations (honest)

- Liquidation price is a simplified isolated-margin model (0.5% maintenance margin, no funding rate, no exchange-specific rules). Real liquidation prices differ by exchange — the UI says so. At 1× leverage the UI shows “无强平” instead of a formula price, since 1× has no liquidation in practice.
- Fees/slippage are estimates (0.05% taker, 0.1% slippage), not live exchange quotes.
- Risk score is a heuristic, not a financial model.
- Free CoinGecko endpoints are rate-limited; heavy use may trigger the labelled offline fallback.
- No wallet, no trading execution — this is a calculator / dashboard, not a trading bot.

## Disclaimer

Educational / hackathon demo only. Not financial advice. Verify every number against your exchange before trading.

## Attribution

Price and market data: [Powered by CoinGecko](https://www.coingecko.com/en/api). CoinGecko attribution is shown in the app UI wherever data is displayed.
