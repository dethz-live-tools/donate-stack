# Spotify Setup

## Prerequisites

- Spotify Developer Account
- Spotify Premium (required for Web API playback control)

## Create OAuth App

1. Go to <https://developer.spotify.com/dashboard>
2. Create App → name: "Donate Stack", description: "Stream overlays"
3. Redirect URI: `http://localhost:3001/api/spotify/callback`
4. Save → copy **Client ID** and **Client Secret**

## Get Refresh Token

### Option A: App UI (recommended)

1. Run app: `bun run dev` in `app/`
2. Open Config tab → Spotify section
3. Enter Client ID + Secret
4. Click "Authorize" → Spotify login → grant permissions
5. Refresh token auto-saved to `config.yaml`

### Option B: Manual (PKCE)

```bash
# 1. Generate code_verifier + code_challenge
python3 -c "
import secrets, base64, hashlib
verifier = secrets.token_urlsafe(64)
challenge = base64.urlsafe_b64encode(hashlib.sha256(verifier.encode()).digest()).decode().rstrip('=')
print('verifier:', verifier)
print('challenge:', challenge)
"

# 2. Build auth URL
# https://accounts.spotify.com/authorize?
#   response_type=code&
#   client_id=YOUR_ID&
#   scope=user-read-playback-state,user-modify-playback-state,user-read-currently-playing&
#   redirect_uri=http://localhost:3001/api/spotify/callback&
#   code_challenge_method=S256&
#   code_challenge=YOUR_CHALLENGE

# 3. Open in browser, authorize, copy ?code= from redirect

# 4. Exchange code for tokens
curl -X POST https://accounts.spotify.com/api/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code" \
  -d "code=YOUR_CODE" \
  -d "redirect_uri=http://localhost:3001/api/spotify/callback" \
  -d "client_id=YOUR_ID" \
  -d "code_verifier=YOUR_VERIFIER"

# Response: { access_token, refresh_token, expires_in, scope }
```

## Configure App

`app/config.yaml`:
```yaml
spotifyClientId: "your_client_id"
spotifyClientSecret: "your_client_secret"
spotifyRefreshToken: "your_refresh_token"
```

Restart app → Spotify polling starts automatically.

## Scopes Required

| Scope | Purpose |
|-------|---------|
| `user-read-playback-state` | Get current track, device, progress |
| `user-modify-playback-state` | Play/pause/skip/volume/queue |
| `user-read-currently-playing` | Fallback for now-playing |

## Token Refresh

- Access token expires in 1 hour
- App auto-refreshes via `refresh_token` before expiry
- If refresh fails (revoked, expired), UI shows "Reconnect" button
- Refresh token rotates on each use (Spotify returns new one)

## Web App (Cloudflare)

Set secrets via wrangler:
```bash
wrangler secret put SPOTIFY_CLIENT_ID
wrangler secret put SPOTIFY_CLIENT_SECRET
```

Redirect URI for web: `https://your-domain.workers.dev/api/spotify/callback`

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `invalid_client` | Wrong ID/Secret | Re-check dashboard |
| `invalid_grant` | Code expired/used | Re-run auth flow |
| `insufficient_client_scope` | Missing scopes | Add all 3 scopes in dashboard |
| `403 Forbidden` on control | No Premium | Upgrade account |
| `device_not_found` | No active device | Open Spotify app, play something |

## API Reference (App Server)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/spotify/auth` | GET | Start OAuth flow |
| `/api/spotify/callback` | GET | OAuth callback (internal) |
| `/api/spotify/status` | GET | Connection + current track |
| `/api/spotify/play` | POST | Resume playback |
| `/api/spotify/pause` | POST | Pause playback |
| `/api/spotify/next` | POST | Skip next |
| `/api/spotify/previous` | POST | Skip previous |
| `/api/spotify/volume` | POST | `{ volume: 0-100 }` |
| `/api/spotify/seek` | POST | `{ position_ms: number }` |
| `/api/spotify/queue` | POST | `{ uri: "spotify:track:..." }` |
| `/api/spotify/search` | GET | `?q=...&type=track` |
| `/api/spotify/devices` | GET | List available devices |
| `/api/spotify/transfer` | POST | `{ device_id: "..." }` |

## Overlay Data

Overlay receives via SSE:
```json
{
  "type": "spotify:track",
  "payload": {
    "id": "track_id",
    "name": "Track Name",
    "artists": [{ "name": "Artist" }],
    "album": { "name": "Album", "images": [{ "url": "..." }] },
    "duration_ms": 180000,
    "progress_ms": 45000,
    "is_playing": true
  }
}
```