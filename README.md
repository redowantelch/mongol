# Smart Office Monitoring System

A real-time web dashboard and Discord bot for monitoring office electrical devices — 18 devices across 3 rooms, with live power consumption, automated alerts, and a device simulator.

## Architecture

```
[Device Simulator] → [Express API Server] → [Web Dashboard (React)]
                              ↓
                       [Discord Bot]
```

Both the Web Dashboard and Discord Bot share the same backend API — one source of truth.

See [`docs/architecture/system-diagram.svg`](docs/architecture/system-diagram.svg) for the full system diagram.

## Features

### Web Dashboard
- Real-time device status for all 18 devices (2 fans + 3 lights × 3 rooms)
- Animated fans (spinning when ON) and glowing lights
- Interactive office floor plan (top-view SVG)
- Live power consumption meter (per-room + total)
- Active alerts panel with severity badges
- Recent activity feed (live SSE updates)
- Dark mode, responsive design

### Discord Bot
| Command | Description |
|---|---|
| `!status` | Full office status (all rooms) |
| `!room drawing` | Drawing Room status |
| `!room work1` | Work Room 1 status |
| `!room work2` | Work Room 2 status |
| `!usage` | Power consumption |
| `!alerts` | Active alerts |
| `!help` | Help text |

Bonus: Automatically posts to a designated channel when alerts trigger.

### Alert Engine
- **After-hours alert**: Devices ON outside 9AM–5PM
- **Continuous-on alert**: All room devices running for 2+ hours

## Project Structure

```
artifacts/
  api-server/        Express backend (routes, simulator, SSE)
  smart-office/      React + Vite dashboard
  discord-bot/       discord.js v14 bot
docs/
  architecture/      System diagram + data flow (SVG)
  hardware/          ESP32 hardware documentation
lib/
  api-spec/          OpenAPI specification
  api-client-react/  Generated React Query hooks
  api-zod/           Generated Zod schemas
```

## Setup & Running

### 1. Install dependencies

```bash
pnpm install
```

### 2. API Server

```bash
pnpm --filter @workspace/api-server run dev
```

The simulator starts automatically on server boot.

### 3. Web Dashboard

```bash
pnpm --filter @workspace/smart-office run dev
```

### 4. Discord Bot

Set environment variables:
```bash
DISCORD_BOT_TOKEN=your_bot_token_here
API_BASE_URL=http://localhost:5000/api
DISCORD_ALERT_CHANNEL_ID=your_channel_id  # optional
```

```bash
pnpm --filter @workspace/discord-bot run dev
```

## API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/devices` | All 18 devices |
| GET | `/api/devices/:id` | Single device |
| GET | `/api/rooms` | All rooms with device summaries |
| GET | `/api/rooms/:name` | Single room (drawing-room, work-room-1, work-room-2) |
| GET | `/api/power` | Power consumption (total + per-room) |
| GET | `/api/status` | System status |
| GET | `/api/alerts` | Active and recent alerts |
| GET | `/api/history` | Recent activity log |
| GET | `/api/events` | SSE stream (real-time push) |
| POST | `/api/device/toggle` | Toggle device ON/OFF `{ id: string }` |
| POST | `/api/simulator/start` | Start simulator |
| POST | `/api/simulator/stop` | Stop simulator |

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `PORT` | Yes (auto) | API server port |
| `DISCORD_BOT_TOKEN` | Bot only | Discord bot token |
| `API_BASE_URL` | Bot only | Backend API URL (default: http://localhost:5000/api) |
| `DISCORD_ALERT_CHANNEL_ID` | Optional | Channel for proactive alerts |

## Hardware

See [`docs/hardware/hardware-documentation.md`](docs/hardware/hardware-documentation.md) for:
- ESP32 GPIO pin mapping
- Relay wiring for fans and lights
- ACS712 current sensing
- Multi-room deployment guide
- Tinkercad/Wokwi build instructions

## Deployment

### Web Dashboard + API (Vercel/Replit)
The app runs as a monorepo. In production:
- API server runs at `/api`
- Dashboard serves at `/`
- SSE stream at `/api/events`

### Discord Bot (Railway)
1. Create new Railway project
2. Set environment variables in Railway dashboard
3. Deploy from the `artifacts/discord-bot/` directory
4. Start command: `pnpm --filter @workspace/discord-bot run start`

## Diagrams

- [`docs/architecture/system-diagram.svg`](docs/architecture/system-diagram.svg) — High-level architecture
- [`docs/architecture/data-flow.svg`](docs/architecture/data-flow.svg) — Data flow diagram

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + Vite + TypeScript |
| Styling | TailwindCSS + shadcn/ui |
| Animation | Framer Motion |
| Charts | Recharts |
| Icons | Lucide React |
| Backend | Express 5 + TypeScript |
| Real-time | Server-Sent Events (SSE) |
| API Contract | OpenAPI 3.1 + Orval codegen |
| Validation | Zod |
| Discord | discord.js v14 |

## License

MIT
