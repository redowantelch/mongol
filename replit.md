# Smart Office Monitoring System

A real-time office monitoring system with a premium dark-mode dashboard, Discord bot, shared backend API, device simulator, and automated alert engine.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (auto-starts device simulator)
- `pnpm --filter @workspace/smart-office run dev` — run the web dashboard
- `pnpm --filter @workspace/discord-bot run dev` — run the Discord bot (needs DISCORD_BOT_TOKEN)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5 (shared backend for dashboard + Discord bot)
- Realtime: Server-Sent Events (SSE) at GET /api/events
- Frontend: React 18 + Vite + TailwindCSS + shadcn/ui + Framer Motion + Recharts
- Discord: discord.js v14
- API Contract: OpenAPI 3.1 + Orval codegen
- Validation: Zod
- Data: In-memory store with device simulator (no DB required)

## Where things live

- `artifacts/api-server/src/store/devices.ts` — device state, simulator, SSE broadcast, alert engine
- `artifacts/api-server/src/routes/devices.ts` — REST + SSE route handlers
- `artifacts/smart-office/src/` — React dashboard
- `artifacts/discord-bot/src/index.ts` — Discord bot with !status, !room, !usage, !alerts commands
- `lib/api-spec/openapi.yaml` — OpenAPI spec (source of truth)
- `docs/architecture/` — system diagram + data flow SVGs
- `docs/hardware/` — ESP32 hardware documentation

## Office Setup

3 rooms × 5 devices each = 15 devices total:
- Drawing Room: Fan 1, Fan 2, Light 1, Light 2, Light 3
- Work Room 1: Fan 1, Fan 2, Light 1, Light 2, Light 3
- Work Room 2: Fan 1, Fan 2, Light 1, Light 2, Light 3

## Architecture

```
[Device Simulator] → [In-memory Store] → [Alert Engine]
        ↓                    ↓
  [SSE Broadcast]      [REST API]
        ↓                    ↓
  [Dashboard]          [Discord Bot]
```

## Environment Variables

| Variable | Package | Description |
|---|---|---|
| PORT | api-server, smart-office | Auto-assigned by Replit |
| DISCORD_BOT_TOKEN | discord-bot | Required for bot login |
| API_BASE_URL | discord-bot | Backend URL (default: http://localhost:5000/api) |
| DISCORD_ALERT_CHANNEL_ID | discord-bot | Optional channel for proactive alerts |

## User preferences

- Dark mode first design
- Real-time updates via SSE (no polling where avoidable)
- Keep backend stateless (in-memory store is intentional for demo/hackathon)
