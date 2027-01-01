@'
# Build Plan: PulseTrade Dashboard

## Phase 0: Foundation & CI Setup (Single Lane)
- **Goal:** Scaffold Next.js App Router + TypeScript + Tailwind CSS + `decimal.js` + `lightweight-charts`, configure dark terminal theme tokens, and add GitHub Actions CI (`typecheck`, `lint`, `test`, `build`).
- **Files:** `package.json`, `tsconfig.json`, `src/app/layout.tsx`, `src/app/globals.css`, `.github/workflows/ci.yml`
- **Done When:** CI passes on PR and Vercel deploys the dark-mode shell.

## Phase 1: Database Schema & Auth Shell (Parallel Lanes)
- **Lane A (Developer 1 — Supabase Schema & Math Engine):**
  - Create Supabase SQL migrations for `profiles`, `watchlists`, `positions`, and `orders` with strict RLS policies and a trigger to initialize `$100,000` virtual balance on signup.
  - Build `src/lib/math/pnl.ts` (`decimal.js` helpers for average entry, unrealized P&L, and balance validation) with unit tests.
  - **Allowed paths:** `supabase/**`, `src/lib/supabase/**`, `src/lib/math/**`, `src/types/database.ts`
- **Lane B (Developer 2 — Auth & Terminal Layout):**
  - Build sign-in/sign-up pages and the main 3-pane trading terminal layout (left watchlist sidebar, center chart + order ticket, bottom positions/orders tabs).
  - **Allowed paths:** `src/app/(auth)/**`, `src/app/terminal/**`, `src/components/layout/**`
- **Done When:** Migrations apply cleanly to dev Supabase, math unit tests pass, and an authenticated user lands on the empty terminal layout.

## Phase 2: Live Market Feed & Candlestick Charting (Parallel Lanes)
- **Lane A (Developer 1 — Market Data Service & REST Fallback):**
  - Build `GET /api/market/klines` endpoint and `src/lib/market/ws-client.ts` singleton WebSocket manager with throttled UI updates (max 5 renders/sec), exponential backoff reconnect, and 5s REST fallback.
  - **Allowed paths:** `src/app/api/market/**`, `src/lib/market/**`
- **Lane B (Developer 2 — Lightweight Charts & Watchlist UI):**
  - Integrate TradingView `lightweight-charts` candlestick + volume component and interactive watchlist sidebar with live price tickers.
  - **Allowed paths:** `src/components/chart/**`, `src/components/watchlist/**`
- **Done When:** Selecting `BTCUSDT` or `ETHUSDT` renders live streaming candles and updates watchlist prices without frame drops.

## Phase 3: Paper Trading Engine & Portfolio Tracking (Parallel Lanes)
- **Lane A (Developer 1 — Order Execution & Portfolio APIs):**
  - Implement `/api/orders`, `/api/portfolio`, and `/api/watchlist` routes with `decimal.js` validation, position averaging, and atomic balance updates.
  - **Allowed paths:** `src/app/api/orders/**`, `src/app/api/portfolio/**`, `src/app/api/watchlist/**`
- **Lane B (Developer 2 — Order Ticket & Positions Table):**
  - Build `BUY`/`SELL` order form (`MARKET` & `LIMIT`), confirmation modal, open positions table with live unrealized P&L, and order history tab.
  - **Allowed paths:** `src/components/orders/**`, `src/components/portfolio/**`
- **Done When:** A user can place a paper trade, see virtual balance and position update immediately, and cancel open limit orders.

## Phase 4: Hardening & Launch
- **Goal:** Add rate limiting on `/api/orders` and `/api/market/*`, audit RLS policies across all 4 tables, verify zero float math in order paths, and deploy production.
'@ | Set-Content -Path "docs\plan.md" -Encoding UTF8