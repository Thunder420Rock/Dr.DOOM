@'
# Team & Repository Rules

## Context & Lane Isolation
- Always read `docs/project.md` and `docs/plan.md` before planning or writing code.
- Only edit files inside the allowed paths assigned to your task. If you need a shared type or helper outside your lane, message the Lead agent first.

## Git & Pull Request Rules
- **One task = one branch = one PR.** Keep PRs focused and small.
- Branch naming: `feat/<task-id>-short-slug` or `fix/<task-id>-short-slug`.
- Run `npm run lint`, `npx tsc --noEmit`, and `npm test` inside your sandbox before opening a PR. Never push directly to `main`.

## Financial & Technical Standards
- **Zero native float math for money:** Always use `decimal.js` when calculating balances, order totals, fill prices, or P&L.
- **WebSocket throttling:** Never pipe raw WebSocket ticks directly into React `useState`; throttle subscriber callbacks to 200ms (`5 Hz`) to prevent UI lag.
- **Database security:** Every table migration must include `ALTER TABLE ... ENABLE ROW LEVEL SECURITY;` and explicit user-ownership policies.
- Use development/test credentials only; never commit `.env*` files.
'@ | Set-Content -Path "CLAUDE.md" -Encoding UTF8