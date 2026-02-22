# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

3Speak Gateway Monitor — a monitoring and management dashboard for the 3Speak video encoding infrastructure. It provides real-time visibility into job queues, encoder performance, and system health across the distributed encoding fleet.

## Commands

### Development

```bash
# Start both backend and frontend concurrently
npm run dev

# Backend only (port 3005, hot-reload via tsx watch)
npm run dev:server

# Frontend only (port 3000, Vite)
npm run dev:client
```

### Build

```bash
npm run build          # Build both
npm run build:server   # TypeScript compile (tsc)
npm run build:client   # vite build
```

### Tests

```bash
npm test               # Run both backend and frontend tests
npm run test:server    # Jest (from backend/)
npm run test:client    # Jest (from frontend/)

# Ad-hoc test scripts in /tests/
cd backend && npx ts-node ../tests/test-mongodb-connection.ts
cd backend && npx ts-node ../tests/test-video-healer.ts
```

### Lint

```bash
# Backend or frontend (from within each directory)
npm run lint
npm run lint:fix
```

### Database Init

```bash
npm run db:init   # Runs backend/src/scripts/initDatabase.ts via tsx
```

## Architecture

### Stack

- **Backend**: Node.js + TypeScript + Express (port 3005)
- **Frontend**: React + TypeScript + Vite + Material-UI (port 3000)
- **Databases**: MongoDB (jobs/cluster data) + SQLite (local encoder registry)
- **Auth**: HTTP Basic Auth for admin mutations; DID-based auth for Aid/encoder endpoints
- **Real-time**: WebSocket server (ws) co-hosted with the HTTP server on port 3005

### Backend Services

The backend is a single `GatewayMonitorServer` class in `backend/src/server.ts` that wires together:

- **`MongoDBConnector`** (`services/mongodb.ts`) — Singleton. Connects to two MongoDB databases: `spk-encoder-gateway` (jobs, cluster_nodes) and `threespeak` (video entries). Designed for graceful degradation if MongoDB is unavailable.
- **`SQLiteManager`** (`services/sqlite.ts`) — Singleton. Local SQLite DB at `./data/gateway-monitor.db` storing the encoder registry (`encoders` table). Initialized synchronously before MongoDB.
- **`EncoderLookupService`** (`services/encoder-lookup.ts`) — Resolves encoder DID keys to human-readable names by joining MongoDB cluster data with the SQLite registry.
- **`WebSocketManager`** (`services/websocket.ts`) — Broadcasts real-time updates to connected clients.
- **`AidTimeoutMonitor`** (`services/aid-timeout-monitor.ts`) — Singleton. Monitors Aid-claimed jobs for heartbeat timeouts and releases stale claims.
- **`VideoHealerService`** (`services/video-healer.ts`) — Runs every 60 minutes after MongoDB connects. Checks recently completed jobs and ensures their `video_v2` field is set in the `threespeak` DB. Sends Discord alerts on issues.
- **`DiscordWebhookService`** (`services/discord-webhook.ts`) — Optional alerting via `DISCORD_WEBHOOK_URL`.
- **`GatewayMonitor`** (`services/gateway.ts`) — DID-key authenticated client for the legacy 3Speak Gateway API.

### Backend Routes

| Mount | File | Description |
|---|---|---|
| `/api/jobs` | `routes/jobs.ts` | Job listing (available/active/completed with pagination), job details |
| `/api/encoders` | `routes/encoders.ts` | Encoder CRUD (mutations require Basic Auth), heartbeat, ban/unban |
| `/api/statistics` | `routes/statistics.ts` | Daily stats, encoder metrics, dashboard summary, gateway health |
| `/aid` | `routes/aid.ts` | Gateway Aid fallback system (DID auth via `X-Encoder-DID` header) |
| `/api/direct-encoding` | `routes/direct-encoding.ts` | Direct encoding management |

### Auth Patterns

- **Admin mutations** (encoder CRUD, ban): `basicAuthMiddleware` from `utils/auth.ts` — checks `ADMIN_USERNAME`/`ADMIN_PASSWORD` env vars.
- **Aid endpoints**: `validateEncoderDID` middleware from `middleware/aid-auth.ts` — requires `X-Encoder-DID` header.
- **Auth check endpoint**: `GET /api/encoders/auth/check` — non-destructive credential validation used by the frontend.

### Frontend Pages

| Route | Component | Description |
|---|---|---|
| `/` | `Dashboard.tsx` | Real-time health LED, workload gauge, recent jobs, metrics |
| `/jobs` | `Jobs.tsx` | Tabbed view: Available / Active / Completed (paginated) |
| `/encoders` | `Encoders.tsx` | Encoder CRUD with admin auth |
| `/online-encoders` | `OnlineEncoders.tsx` | Live cluster node status from MongoDB |
| `/analytics` | `Analytics.tsx` | Recharts/Chart.js analytics (manual refresh) |
| `/direct-encoding` | `DirectEncoding.tsx` | Direct encoding operations |

Auth state is managed globally via `contexts/AuthContext.tsx`.

### Environment Variables

Backend environment is configured in `backend/.env` (copy from `.env.example`):

```bash
MONGODB_URI=mongodb://user:pass@host:port/
DATABASE_NAME=spk-encoder-gateway
SQLITE_DB_PATH=./data/gateway-monitor.db
GATEWAY_BASE_URL=https://encoder.3speak.tv/api/v0
GATEWAY_MONITOR_DID_KEY=did:key:...
GATEWAY_MONITOR_PRIVATE_KEY=...
ADMIN_USERNAME=admin
ADMIN_PASSWORD=...
DISCORD_WEBHOOK_URL=...   # optional
PORT=3005
CORS_ORIGINS=http://localhost:3000
```

### Data Flow

1. MongoDB stores the canonical job queue (`spk-encoder-gateway` DB) and live cluster node presence.
2. SQLite stores the human-readable encoder registry (name ↔ DID mapping).
3. `EncoderLookupService` joins both to annotate jobs with encoder names.
4. The Aid system (`/aid/v1/*`) is a REST fallback for encoders that can't maintain WebSocket connections to the legacy gateway — it provides atomic job claiming with heartbeat-based timeout.
5. `VideoHealerService` is a background safety net that catches legacy gateway failures to update video entries post-encoding.

### Key Patterns

- Both `MongoDBConnector` and `SQLiteManager` are singletons accessed via `getInstance()`.
- Services are lazily initialized inside route handlers to avoid import-time side effects.
- API responses consistently use `ApiResponse<T>` and `PaginatedResponse<T>` types from `backend/src/types/index.ts`.
- The server starts immediately and initializes databases in the background (non-blocking), so the service is available even if MongoDB is down.
