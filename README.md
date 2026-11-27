# Donate Stack

Monorepo for live-streaming donation & interaction tools. Two apps, shared domain:

| App | Tech | Purpose |
|-----|------|---------|
| **app/** | Tauri v2 + React 19 + Bun + Rust | Desktop companion for streamers (OBS overlays, TikTok Live, Spotify, TTS, screen-share) |
| **web/** | Cloudflare Workers + Hono + Vite SSR + Drizzle/Postgres | Browser dashboard, overlay hosting, auth, persistence |

Both share TypeScript types, i18n (EN/TH), and overlay specs.

---

## Quick Start

```bash
# Root (no package.json here)
cd app && bun install       # Tauri app deps
cd ../web && bun install    # Web app deps
```

### App (desktop)

```bash
cd app
bun run dev          # Vite + Bun server (hot reload)
bun run dev:ui       # Tauri dev window
bun run build:full   # TS check + Vite build + Tauri bundle
```

### Web (Cloudflare)

```bash
cd web
bun run dev          # Vite dev server
bun run build        # Production build
bun run deploy       # Build + wrangler deploy
```

---

## Architecture

```
donate-stack/
├── app/                    # Tauri desktop app
│   ├── src/                # React frontend
│   │   ├── components/     # Tabs: Dashboard, Config, Overlays, Studio, ScreenShare, About
│   │   ├── lib/            # apiBase, screenShareClient
│   │   └── types.ts        # Shared domain types
│   ├── server/             # Bun HTTP server (runs in Tauri sidecar)
│   │   ├── routes/         # REST + SSE endpoints
│   │   ├── services/       # TikTok, Spotify, TTS, ScreenShare, Webhooks, Overlays
│   │   ├── config.ts       # YAML config load/validate
│   │   └── state.ts        # In-memory state + SSE broadcast
│   ├── overlays/           # OBS browser-source overlays (HTML/JS)
│   │   ├── tiktok-gift-alert/
│   │   ├── spotify-brutalist/
│   │   ├── spotify-minimal-pill/
│   │   └── stream-dual-ticker/
│   ├── src-tauri/          # Rust Tauri backend
│   └── scripts/build-backend.ts
├── web/                    # Cloudflare Workers app
│   ├── src/
│   │   ├── pages/          # SSR pages: home, dashboard, config, overlays, controls
│   │   ├── modules/        # TikTok, TTS, Donate, Auth, DB, Config
│   │   ├── controls/       # Overlay control panels
│   │   ├── overlays/       # Overlay render components
│   │   ├── locales/        # en.json, th.json
│   │   └── db/             # Drizzle schema + client
│   └── wrangler.jsonc      # CF Workers config
├── docs/                   # Stacked documentation
└── .agents/                # Internal tooling
```

---

## Key Features

### TikTok Live Integration
- Webhook bridge receives gift/chat/like events from TikTok Live Connector
- SSE pushes events to frontend + overlays in real time
- Gift animations, coin totals, top givers leaderboard

### Spotify
- OAuth + refresh-token polling for now-playing
- Device control (play/pause/skip/volume)
- Search & add to queue from dashboard
- Overlays: brutalist card, minimal pill

### TTS (msedge-tts)
- Multi-voice, multi-language
- Per-event triggers (gifts, follows, song requests)
- Queue with interrupt/skip

### Screen Share (WHIP/WebRTC)
- Receive WHIP streams from OBS/phones
- Auto-negotiate codecs, serve via WebRTC
- Overlay: stream-dual-ticker

### Overlays (OBS Browser Source)
| Overlay | Size | Use Case |
|---------|------|----------|
| tiktok-gift-alert | 440×160 | Gift popups with animation |
| spotify-brutalist | 400×200 | Now-playing brutalist card |
| spotify-minimal-pill | 320×80 | Compact now-playing |
| stream-dual-ticker | 800×120 | Dual-line scrolling ticker |

Each overlay: `index.html` + `overlay.json` manifest (id, name, version, category, dimensions).

### i18n
- App: `src/i18n.tsx` (React context, 480+ keys EN/TH)
- Web: `src/locales/*.json` + `src/i18n.ts` (Hono middleware)

---

## Configuration

### App (`app/config.yaml`)
```yaml
username: "your_tiktok_username"
webhookUri: "http://localhost:3001/webhook/tiktok"
webhookUriChat: "http://localhost:3001/webhook/tiktok/chat"
webhookUriSpotify: "http://localhost:3001/webhook/spotify"
spotifyClientId: "..."
spotifyClientSecret: "..."
spotifyRefreshToken: "..."
screenShare:
  enabled: true
  port: 8080
tts:
  voice: "th-TH-PremwadeeNeural"
  rate: 1.0
  volume: 1.0
```

### Web (Cloudflare secrets via wrangler)
- `DATABASE_URL` (Postgres)
- `TIKTOK_WEBHOOK_SECRET`
- `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`
- `SESSION_SECRET`

---

## API Surface (App Server)

Base: `http://localhost:3001` (configurable)

| Route | Method | Purpose |
|-------|--------|---------|
| `/api/status` | GET | Server state + SSE stream |
| `/api/tiktok/*` | POST/GET | Webhook receive, connection test |
| `/api/spotify/*` | GET/POST | Auth, now-playing, control, search |
| `/api/tts/*` | POST/GET | Speak, voices, queue |
| `/api/screen-share/*` | POST/GET | WHIP offer/answer, ICE |
| `/api/overlays/*` | GET/POST | List, install, update, delete |
| `/api/config` | GET/PUT | Full config CRUD |

SSE: `GET /api/status/stream` — pushes `ServerState` deltas every change + 15s heartbeat.

---

## Development Notes

- **Bun** everywhere (no Node/npm/pnpm). `bun.lock` committed.
- **TypeScript** strict, `tsconfig.json` per app.
- **Tauri v2** uses Rust 2021 edition, `tauri.conf.json` defines capabilities.
- **Overlays** served statically from `app/overlays/` at `/overlays/<id>/`.
- **Tests**: `bun test` in each app (Vitest for web, custom for app).
- **Release**: GitHub Actions `.github/workflows/release.yml` builds Tauri bundles + publishes.

---

## Docs Index

See [`docs/`](./docs/) for stacked documentation:

| File | Scope |
|------|-------|
| `architecture.md` | System diagram, data flows, deployment |
| `overlays.md` | Overlay spec, manifest, development, OBS setup |
| `screen-share-whip.md` | WHIP/WebRTC flow, codec negotiation, troubleshooting |
| `spotify-setup.md` | OAuth app creation, token refresh, polling |
| `webhooks.md` | TikTok webhook format, signature verification, retry |
| `security-audit.md` | Threat model, CSP, origin allowlist, secrets handling |
| `build-and-release.md` | Version bump, Tauri bundle, signing, GitHub Release |
| `latest-features.md` | Changelog-style feature log |

---

## License

MIT — see individual file headers.