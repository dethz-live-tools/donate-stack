# Architecture

## System Overview

```mermaid
graph TB
    subgraph APP["APP (Tauri)"]
        FE["React 19 + TypeScript"]
        FE --> Dashboard["Dashboard"]
        FE --> Config["Config"]
        FE --> OverlaysTab["Overlays"]
        FE --> Studio["Studio"]
        FE --> ScreenShare["ScreenShare"]
        FE --> About["About"]

        Server["Bun HTTP Server (sidecar)"]
        Server --> Routes["Routes"]
        Routes --> StatusR["status"]
        Routes --> TiktokR["tiktok"]
        Routes --> SpotifyR["spotify"]
        Routes --> TtsR["tts"]
        Routes --> ScreenShareR["screenShare"]
        Routes --> OverlaysR["overlays"]

        Server --> Services["Services"]
        Services --> TikTokS["TikTok"]
        Services --> SpotifyS["Spotify"]
        Services --> TtsS["TTS"]
        Services --> ScreenShareS["ScreenShare"]
        Services --> WebhooksS["Webhooks"]
        Services --> OverlaysS["Overlays"]

        Tauri["Tauri Rust Core"]
        Tauri --> WinMgmt["Window mgmt"]
        Tauri --> SysTray["System tray"]
        Tauri --> Dialogs["Native dialogs"]
        Tauri --> FS["File system"]

        Static["Overlays (static)"]
        Static --> OverlayPath["/overlays/<id>/"]
    end

    subgraph WEB["WEB (CF Workers)"]
        Hono["Hono + Vite SSR + TypeScript"]
        Hono --> Pages["Pages"]
        Pages --> Home["Home, Login, Dashboard"]
        Pages --> ConfigP["Config, Overlays"]
        Pages --> Controls["Controls (per overlay)"]

        Hono --> Modules["Modules"]
        Modules --> TikTokM["TikTok, TTS, Donate"]
        Modules --> AuthM["Auth, Config, DB"]
        Modules --> EventsM["Events, Filter"]

        Hono --> WebOverlays["Overlays"]
        WebOverlays --> Leaderboard["Leaderboard, Music"]
        WebOverlays --> Subathon["Subathon, Alert"]
        WebOverlays --> Countdown["Countdown"]

        Hono --> WebControls["Controls"]
        WebControls --> Overview["Overview, Music"]
        WebControls --> SubathonC["Subathon, Alert"]
        WebControls --> LeaderboardC["Leaderboard"]
        WebControls --> CountdownC["Countdown"]

        Hono --> DB["DB: Drizzle + Postgres"]
        DB --> Users["users, sessions"]
        DB --> Donations["donations, events"]
        DB --> OverlaysDB["overlays, settings"]
    end
```

## Data Flows

### TikTok Live → Overlays

```mermaid
flowchart TD
    A[TikTok Live Connector] --> B[POST /api/tiktok/webhook]
    B --> C[validateSignature() → parseEvent()]
    C --> D[broadcastChat() → SSE → React UI]
    C --> E[broadcastState() → SSE → React UI]
    C --> F[Overlay SSE → OBS Browser Source]
```

### Spotify → Overlays
```mermaid
flowchart TD
    A[Spotify Web API] --> B[polling 10s]
    B --> C[refreshTokenIfNeeded()]
    C --> D[getCurrentPlayback()]
    D --> E[update spotifyState.currentTrack]
    D --> F[broadcastState() → SSE → React UI + Overlays]
```

### TTS Queue
```mermaid
flowchart TD
    A[POST /api/tts/speak] --> B[ttsQueue.push]
    B --> C[processQueue() → msedge-tts]
    C --> D[SSE: tts:playing → React UI]
    D --> E[Overlay receives via SSE → plays audio]
```

### Screen Share (WHIP)
```mermaid
sequenceDiagram
    participant OBS as OBS WHIP Client
    participant API as App Server
    participant OV as Overlay
    OBS->>API: POST /offer {sdp, type: offer}
    API-->>OBS: 201 {sdp, type: answer}
    OBS->>API: PATCH /ice {candidate}
    API->>OV: WebRTC Media Stream
    Note over API,OV: SSE /screen-share/stream for state
```

## Deployment

### App (Tauri)
```mermaid
flowchart TD
    A[bun run build:full] --> B[tsc type check]
    A --> C[vite build → dist/]
    A --> D[bun scripts/build-backend.ts]
    A --> E[tauri build]
    E --> F[Rust compile release]
    E --> G[Bundle resources]
    E --> H[Sign/notarize macOS / Sign Windows]
```

### Web (Cloudflare Workers)
```mermaid
flowchart TD
    A[bun run deploy] --> B[vite build → dist/ SSR bundle]
    B --> C[wrangler deploy]
    C --> D[CF Workers: edge functions + KV + D1/Postgres]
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