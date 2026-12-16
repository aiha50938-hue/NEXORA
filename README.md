# NEXORA — Phase 1 Starter

A local-first Telegram Mini App game prototype:
- React + TypeScript + Vite
- Three.js via React Three Fiber
- Express API
- SQLite persistence
- Persian / English interface
- Local development mode (no Telegram bot required yet)

## Requirements
- Node.js 22.12+ recommended (Vite 8 requirement)
- npm 10+
- Windows, macOS, or Linux

Check versions:
```bash
node -v
npm -v
```

## Install
From the project root:
```bash
npm install
npm run install:all
```

If `npm run install:all` is not available in this starter, run:
```bash
npm --prefix server install
npm --prefix web install
```

## Run
Terminal 1 (or one terminal for both):
```bash
npm run dev
```
Open http://localhost:5173

The API runs on http://localhost:3001.
The local prototype uses a development player identity and stores progress in `server/data/nexora.sqlite`.

## Reset local game
Stop the server, then delete:
`server/data/nexora.sqlite`
Restart `npm run dev`.

## Telegram integration
This starter deliberately runs in local development mode first. Do not expose it publicly with `DEV_AUTH=true`.
For Telegram:
1. Create a bot with @BotFather.
2. Set `BOT_TOKEN` only on the backend.
3. Set `DEV_AUTH=false`.
4. Implement/enable the Telegram initData validation middleware before public deployment.
5. Serve the Mini App over HTTPS and configure its URL with BotFather.

Official documentation:
https://core.telegram.org/bots/webapps

## Important
- This is a development scaffold, not a production-ready payment system.
- No real-money purchases, withdrawals, or Telegram Stars flows are enabled.
- Never trust client-side resource balances. The server owns game state.
- Back up the SQLite database during testing.
