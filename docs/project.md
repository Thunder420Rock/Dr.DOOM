@'
# Project Specification: PulseTrade Dashboard

## Overview
- **App Name:** PulseTrade
- **Goal:** A dark-mode algorithmic and manual paper-trading dashboard with real-time candlestick charts, custom watchlists, portfolio P&L tracking, and simulated order execution.
- **Tech Stack:** Next.js (App Router), TypeScript (strict), Tailwind CSS, `lightweight-charts` (TradingView), `decimal.js`, Supabase (Postgres + Auth + RLS), Vercel

## Core Features
1. **Live Market & Candlestick Charting:**
   - Interactive OHLCV candlestick chart with timeframe toggles (`1m`, `5m`, `15m`, `1H`, `1D`) and volume histogram.
   - Real-time price ticker stream via WebSocket (Binance public WS for crypto pairs like `BTCUSDT`, `ETHUSDT`, `SOLUSDT`) with automatic reconnect and 5s REST polling fallback.
2. **Custom Watchlist & Price Alerts:**
   - Add/remove symbols, view 24h price change %, bid/ask spread, and mini sparkline.
3. **Paper Trading & Order Execution:**
   - Place simulated `MARKET` and `LIMIT` (`BUY` / `SELL`) orders using a virtual starting balance ($100,000 USDT).
   - Order confirmation modal before execution; all currency/quantity math uses `decimal.js` (never native JS floats).
4. **Portfolio, Positions & Trade History:**
   - Live unrealized P&L, realized P&L, average entry price, allocation breakdown, and filterable order/fill history.

## Database Schema (Supabase / Postgres)
- `profiles`: `id` (uuid, PK, references `auth.users`), `email` (text), `virtual_balance` (numeric(18,8), default `100000.00`), `created_at` (timestamptz)
- `watchlists`: `id` (uuid, PK), `user_id` (uuid, FK -> `profiles.id`), `symbol` (text), `sort_order` (int), `created_at` (timestamptz)
- `positions`: `id` (uuid, PK), `user_id` (uuid, FK -> `profiles.id`), `symbol` (text), `quantity` (numeric(18,8)), `avg_entry_price` (numeric(18,8)), `updated_at` (timestamptz)
- `orders`: `id` (uuid, PK), `user_id` (uuid, FK -> `profiles.id`), `symbol` (text), `side` (text: `'BUY' | 'SELL'`), `order_type` (text: `'MARKET' | 'LIMIT'`), `quantity` (numeric(18,8)), `limit_price` (numeric(18,8), nullable), `filled_price` (numeric(18,8), nullable), `status` (text: `'OPEN' | 'FILLED' | 'CANCELLED'`), `created_at` (timestamptz)

## API Routes
- `GET /api/market/klines?symbol=BTCUSDT&interval=15m` — Proxy historical OHLCV candles with caching.
- `GET /api/portfolio` — Fetch `virtual_balance`, open `positions`, and realized P&L for the authenticated user.
- `GET /api/orders` & `POST /api/orders` — List orders or validate and execute/queue a simulated order atomically.
- `DELETE /api/orders/[id]` — Cancel an `OPEN` limit order and unlock reserved balance.
- `GET /api/watchlist` & `POST /api/watchlist` & `DELETE /api/watchlist/[symbol]` — Manage user watchlist symbols.

## Security & Precision Rules
- Enable Row Level Security (RLS) on `profiles`, `watchlists`, `positions`, and `orders` (`auth.uid() = user_id`).
- Never use native JavaScript floating-point math (`+`, `-`, `*`, `/`) for prices, balances, or P&L—use `decimal.js` everywhere.
- Never expose `SUPABASE_SERVICE_ROLE_KEY` to client bundles.
'@ | Set-Content -Path "docs\project.md" -Encoding UTF8