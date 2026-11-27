# Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                      DONATE STACK                                │
├──────────────────────────┬──────────────────────────────────────┤
│        APP (Tauri)       │           WEB (CF Workers)           │
├──────────────────────────┼──────────────────────────────────────┤
│  React 19 + TypeScript   │  Hono + Vite SSR + TypeScript        │
│  ┌────────────────────┐  │  ┌────────────────────────────────┐  │
│  │ Dashboard          │  │  │ Pages: Home, Login, Dashboard  │  │
│  │ Config             │  │  │ Pages: Config, Overlays        │  │
│  │ Overlays           │  │  │ Pages: Controls (per overlay)  │  │
│  │ Studio             │  │  └────────────────────────────────┘  │
│  │ ScreenShare        │  │  ┌────────────────────────────────┐  │
│  │ About              │  │  │ Modules: TikTok, TTS, Donate   │  │
│  └────────────────────┘  │  │ Modules: Auth, Config, DB      │  │
│  ┌────────────────────┐  │  │ Modules: Events, Filter        │  │
│  │ Bun HTTP Server    │  │  └────────────────────────────────┘  │
│  │ (sidecar)          │  │  ┌────────────────────────────────┐  │
│  │ ┌────────────────┐ │  │  │ Overlays: Leaderboard, Music   │  │
│  │ │ Routes:        │ │  │  │ Overlays: Subathon, Alert      │  │
│  │ │ - status       │ │  │  │ Overlays: Countdown            │  │
│  │ │ - tiktok       │ │  │  └────────────────────────────────┘  │
│  │ │ - spotify      │ │  │  ┌────────────────────────────────┐  │
│  │ │ - tts          │ │  │  │ Controls: Overview, Music      │  │
│  │ │ - screenShare  │ │  │  │ Controls: Subathon, Alert      │  │
│  │ │ - overlays     │ │  │  │ Controls: Leaderboard          │  │
│  │ └────────────────┘ │  │  │ Controls: Countdown            │  │
│  │ ┌────────────────┐ │  │  └────────────────────────────────┘  │
│  │ │ Services:      │ │  │  ┌────────────────────────────────┐  │
│  │ │ - TikTok       │ │  │  │ DB: Drizzle + Postgres         │  │
│  │ │ - Spotify      │ │  │  │ Schema: users, sessions        │  │
│  │ │ - TTS          │ │  │  │ Schema: donations, events      │  │
│  │ │ - ScreenShare  │ │  │  │ Schema: overlays, settings     │  │
│  │ │ - Webhooks     │ │  │  └────────────────────────────────┘  │
│  │ │ - Overlays     │ │  │                                    │  │
│  │ └────────────────┘ │  │                                    │  │
│  └────────────────────┘  │                                    │  │
│  ┌────────────────────┐  │                                    │  │
│  │ Tauri Rust Core    │  │                                    │  │
│  │ - Window mgmt      │  │                                    │  │
│  │ - System tray      │  │                                    │  │
│  │ - Native dialogs   │  │                                    │  │
│  │ - File system      │  │                                    │  │
│  └────────────────────┘  │                                    │  │
│  ┌────────────────────┐  │                                    │  │
│  │ Overlays (static)  │  │                                    │  │
│  │ /overlays/<id>/    │  │                                    │  │
│  └────────────────────┘  │                                    │  │
└──────────────────────────┴──────────────────────────────────────┘
```

## Data Flows

### TikTok Live → Overlays
```
TikTok Live Connector (external)
        │
        ▼
   Webhook POST /api/tiktok/webhook
        │
        ▼
   validateSignature() → parseEvent()
        │
        ├─► broadcastChat() → SSE → React UI
        │
        ├─► broadcastState() → SSE → React UI
        │
        └─► Overlay SSE (if connected) → OBS Browser Source
```

### Spotify → Overlays
```
Spotify Web API (polling 10s)
        │
        ▼
   refreshTokenIfNeeded()
        │
        ▼
   getCurrentPlayback()
        │
        ├─► update spotifyState.currentTrack
        │
        └─► broadcastState() → SSE → React UI + Overlays
```

### TTS Queue
```
POST /api/tts/speak { text, voice, priority }
        │
        ▼
   ttsQueue.push({ id, text, voice, priority, timestamp })
        │
        ▼
   processQueue() → msedge-tts → audio buffer
        │
        ▼
   SSE: tts:playing { id, text } → React UI
        │
        ▼
   Overlay receives via SSE → plays audio
```

### Screen Share (WHIP)
```
OBS WHIP Client
        │
        ▼
   POST /api/screen-share/offer { sdp, type: "offer" }
        │
        ▼
   createPeerConnection() → setRemoteDescription()
        │
        ▼
   createAnswer() → setLocalDescription()
        │
        ▼
   POST /api/screen-share/answer { sdp, type: "answer" }
        │
        ▼
   ICE candidates exchanged via /api/screen-share/ice
        │
        ▼
   Media stream → video element in overlay
```

## Deployment

### App (Tauri)
```
bun run build:full
    │
    ├─► tsc (type check)
    │
    ├─► vite build → dist/
    │
    ├─► bun scripts/build-backend.ts → server bundle
    │
    └─► tauri build → .dmg/.exe/.AppImage
         │
         ├─► Rust compile (release)
         │
         ├─► Bundle resources (dist/, server/, overlays/)
         │
         └─► Sign/notarize (macOS) / Sign (Windows)
```

### Web (Cloudflare Workers)
```
bun run deploy
    │
    ├─► vite build → dist/ (SSR bundle)
    │
    ├─► wrangler deploy
    │
    └─► CF Workers: edge functions + KV + D1/Postgres
```

## Security Boundaries

| Boundary | Protection |
|----------|------------|
| TikTok Webhook | HMAC-SHA256 signature verification |
| Spotify OAuth | PKCE, refresh-token rotation, encrypted storage |
| SSE Origins | `isAllowedOrigin()` allowlist (localhost + LAN) |
| Tauri IPC | Capability-based (tauri.conf.json) |
| CF Workers | WAF, rate limits, secret binding |
| Database | Parameterized queries (Drizzle), no raw SQL |

## Scaling Notes

- App server: single-process Bun, in-memory state. Not horizontally scalable.
- SSE clients: heartbeat 15s, max ~1000 concurrent per process.
- Web: CF Workers auto-scale, Drizzle connection pooling via `postgres` driver.
- Overlays: static files, CDN-cacheable, no server load.