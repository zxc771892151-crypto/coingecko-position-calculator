# Screenshots to capture before submitting to Superteam Earn

✅ Captured 2026-12-10 (headless Chromium, 1280×900) in `screenshots/` with **live**
CoinGecko prices — SOL $60.73 (+0.73% 24h) at capture time, data source label in the
page reads “CoinGecko 免费公开 API（实时）”, not sample data. Calculation used
margin $1,000, leverage 5×, entry = live SOL price $60.73, stop-loss $57.69 (−5%),
take-profit $66.80 (+10%) → notional $5,000, size 82.33 SOL, liquidation $48.89,
R:R 2.00:1, SL −$250.29 / TP +$499.75, risk score 51/100 (中等风险). All numbers
were independently re-checked in Python and match the page output exactly.

## 1. `screenshot-1-dashboard.png` — Hero / live price
- Top of the page: title “Solana 仓位计算器”, the live-price card on the right
  showing SOL at the current CoinGecko price, 24h change, 24h volume and market cap.
- Shows the “Data: CoinGecko 免费公开 API（实时）” label.

## 2. `screenshot-2-calculation.png` — A completed calculation
- Inputs filled in, e.g. margin $1,000, leverage 5×, entry = live SOL price,
  stop-loss 5% below entry, take-profit 10% above entry.
- Results panel: notional value, position size, liquidation price, R:R,
  stop-loss / take-profit P&L table, fee and slippage rows.

## 3. `screenshot-3-risk-score.png` — Risk score panel
- Same calculation as shot 2, scrolled to the “风险评分” section:
  score out of 100, Low / Medium / High pill, and the reason text
  (leverage, stop-loss % of margin, 24h volatility, liquidity).

## 4. `screenshot-4-market-table.png` — Market comparison table
- Bottom section “示例：三个主流币，一眼看懂” — the 5-row table
  (SOL / BONK / JUP / RAY / PYTH) with live price, 24h change, volume, market cap.

## How to take them
1. `python3 -m http.server 8000` in this folder, open http://localhost:8000
2. Wait for prices to load (top-right card no longer says “加载中…”).
3. For shot 2/3, click “用实时价作为入场价”, fill stop-loss / take-profit, click 计算.
4. Save each shot as the filename above and attach them to the Superteam submission.
