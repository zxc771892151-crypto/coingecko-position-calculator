# Superteam Earn 提交文案草稿（CoinGecko Long Tail — Trading 赛道）

> 状态：草稿，未提交。截止 2026-12-15 23:59 UTC（北京时间 2026-12-16 07:59）。
> 只差填三个链接：公开 GitHub 仓库、线上演示、演示视频。不要把任何 API Key 写进提交或仓库。

## Project title
Solana Position Calculator & Risk Dashboard

## One-line description
A one-page tool for Solana traders that turns live CoinGecko prices into position size, liquidation price, P&L, risk:reward and a 0–100 risk score before you place a trade.

## Description (paste-ready)
Solana Position Calculator & Risk Dashboard helps Solana traders size a leveraged position before entering it. Pick SOL, BONK, JUP, RAY or PYTH — or look up any token by CoinGecko ID, symbol, or Solana mint address — then enter margin, leverage, entry, stop-loss and take-profit. The tool calculates notional value, position size, approximate liquidation price (isolated margin, 0.5% maintenance margin), stop-loss / take-profit P&L in USDT and as % of margin, risk:reward, estimated fees and slippage, and a 0–100 risk score based on leverage, stop-loss exposure, 24h volatility and liquidity (24h volume vs market cap).

CoinGecko data is the core of the app: live prices, 24h change, volume and market cap come from CoinGecko's free public endpoints (`/simple/price`, `/coins/markets`, `/search`), refreshed every 60 seconds, and raw Solana mint addresses are resolved through CoinGecko Onchain first, with a clearly labelled DexScreener fallback only if CoinGecko fails. If the API is unreachable or rate-limited, the page switches to a clearly labelled offline sample snapshot — sample data is never presented as live. No API key, wallet connection or private key is ever required.

Worked example (verified by hand): margin $1,000, 5× leverage, entry $185.42, stop-loss $175, take-profit $210, long → notional $5,000, size 26.9658 coins, liquidation ≈ $149.26, stop-loss P&L ≈ −$280.98, take-profit P&L ≈ +$662.82, R:R ≈ 2.36:1. At 1× leverage the UI shows "no liquidation" instead of a misleading formula price.

Limitations, honestly: the liquidation price is a simplified model (no funding rate, no exchange-specific rules), fees/slippage are estimates, and the risk score is a heuristic. This is a calculator and dashboard, not a trading bot, and not financial advice.

## Links to fill in before submitting
- GitHub repo (public): [待填，预期 https://github.com/zxc771892151-crypto/coingecko-position-calculator]
- Live demo: [待填，GitHub Pages / Vercel / Netlify 部署后链接]
- Demo video (≤3 min): [待填，脚本见 DEMO_SCRIPT.md，约 2 分 55 秒]

## Screenshots (already captured, in screenshots/)
1. screenshot-1-dashboard.png — hero + live-price card
2. screenshot-2-calculation.png — completed calculation
3. screenshot-3-risk-score.png — risk-score panel (51/100)
4. screenshot-4-market-table.png — SOL/BONK/JUP/RAY/PYTH market table

## Final checklist
- [ ] Repo is public and contains no real API key (.env.example stays comment-only)
- [ ] Demo link opens and shows live (or clearly labelled fallback) prices
- [ ] Video ≤ 3 minutes and link is public
- [ ] Submit on the Trading track listing page before 2026-12-15 23:59 UTC
