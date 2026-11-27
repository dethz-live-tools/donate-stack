# Latest Features

## v0.1.20 (Current)

### Screen Share Overhaul
- WHIP ingestion endpoint (`/api/screen-share/offer`)
- WebRTC peer connection with ICE trickling
- `stream-dual-ticker` overlay consumes via WebRTC
- Auto-start from config.yaml on server boot
- Codec negotiation: H.264 > VP8 > VP9 > AV1

### Overlay System
- Manifest-driven (`overlay.json`) install/uninstall
- SSE event stream per overlay (`/api/overlays/stream`)
- Config merge: global + per-overlay
- CSS variable theming (`--bg`, `--fg`, `--accent`, etc.)
- 4 built-in overlays: tiktok-gift-alert, spotify-brutalist, spotify-minimal-pill, stream-dual-ticker

### Spotify Integration
- PKCE OAuth flow with auto-refresh
- Now-playing polling (10s interval)
- Full playback control: play/pause/next/prev/volume/seek/queue
- Track search + add to queue
- Device list + transfer playback
- Two overlay styles: brutalist card, minimal pill

### TikTok Live
- Webhook bridge for TikTok Live Connector
- HMAC-SHA256 signature verification
- Events: gift, chat, like, member, room_user
- SSE broadcast to UI + overlays
- Top givers leaderboard (in-memory)
- Configurable forward webhooks

### TTS (msedge-tts)
- Multi-voice, multi-language
- Priority queue (high/normal/low)
- Interrupt current, skip, clear queue
- Per-event triggers (gift, follow, song request)
- Voice preview in Config tab

### i18n (EN/TH)
- 480+ translation keys
- React context provider (app)
- Hono middleware + JSON locales (web)
- Persisted in localStorage / cookie

### Studio Tab
- Scene management (OBS-style)
- Overlay layering + visibility toggles
- Per-scene config snapshots
- Hotkeys for scene switch

---

## v0.1.19

- Web app: Cloudflare Workers deployment
- Drizzle ORM + Postgres schema
- Auth: email/password + session cookies
- Dashboard: donation feed, leaderboard, subathon
- Overlay controls per type (leaderboard, music, subathon, alert, countdown)
- Webhook management UI

---

## v0.1.18

- Tauri v2 migration
- Rust 2021 edition
- Sidecar Bun server (replaces Node)
- Vite 6 + React 19
- Bun.lock committed

---

## v0.1.17

- Song request system
- Spotify search + queue from dashboard
- TTS for song requests
- Overlay: music (now-playing + queue)

---

## v0.1.16

- Subathon timer overlay
- Configurable milestones + rewards
- Pause/reset from dashboard
- WebSocket sync for multi-client

---

## v0.1.15

- Countdown overlay
- Multiple simultaneous countdowns
- Preset dates (new year, birthday, custom)

---

## v0.1.14

- Leaderboard overlay
- Top donors / top gifters / top chatters
- Configurable time window (session, day, week, all-time)

---

## v0.1.13

- Alert overlay (customizable)
- Trigger: follow, gift, sub, raid, host
- Sound + animation + text template

---

## v0.1.12

- Config tab: YAML editor with validation
- Live preview of config changes
- Backup/restore config

---

## v0.1.11

- About tab: version, links, license, system info
- Auto-update check (GitHub Releases)

---

## v0.1.10

- ScreenShareTab: WHIP status, connection log
- Manual start/stop WHIP server
- ICE candidate log

---

## v0.1.9

- OverlaysTab: install from zip, list, configure, uninstall
- Overlay manifest validation
- Category filter

---

## v0.1.8

- DashboardTab: real-time event feed (SSE)
- Gift animations in feed
- Chat log with timestamps

---

## v0.1.7

- Sidebar navigation with i18n
- Page state persistence

---

## v0.1.6

- Initial Tauri + React + Bun setup
- Basic server with routes

---

## Planned (Next)

### v0.2.0
- [ ] Multi-stream support (multiple TikTok usernames)
- [ ] Overlay marketplace (remote install from GitHub)
- [ ] Overlay settings schema (JSON Schema → config UI)
- [ ] WebRTC simulcast for screen share
- [ ] Recording/clip export for screen share
- [ ] TTS voice profiles per event type
- [ ] Database persistence for app (SQLite via Tauri)
- [ ] Plugin API for custom services

### v0.3.0
- [ ] Mobile companion app (React Native)
- [ ] Stream Deck integration
- [ ] OBS WebSocket plugin (native)
- [ ] Multi-language TTS (auto-detect)
- [ ] AI-generated overlay themes