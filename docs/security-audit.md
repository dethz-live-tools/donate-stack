# Security Audit

## Threat Model

| Asset | Threat | Mitigation |
|-------|--------|------------|
| Spotify tokens | Theft from config.yaml | File perms 600, encrypt at rest (planned) |
| TikTok webhook secret | Leak in logs | Never log secrets, redact in errors |
| SSE connections | Origin spoofing | `isAllowedOrigin()` allowlist |
| Tauri IPC | Prototype pollution | Capability allowlist, context isolation |
| CF Workers secrets | Exposure in logs | Wrangler secret binding, no env vars |
| Database | SQL injection | Drizzle parameterized queries only |
| Overlay XSS | Malicious event payload | CSP, no `innerHTML` with user data |

## App Security (Tauri + Bun)

### Content Security Policy

```html
<meta http-equiv="Content-Security-Policy"
  content="default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src https://fonts.gstatic.com; connect-src 'self' ws: wss: http://localhost:* http://127.0.0.1:* http://192.168.*:* http://10.*:* http://172.16.*:*;">
```

- Overlays served from same origin → no CSP issues
- WHIP/WebRTC uses `connect-src` for ICE/STUN

### Origin Allowlist (`app/server/utils.ts`)

```typescript
export function isAllowedOrigin(origin: string | null): boolean {
  if (!origin) return false;
  try {
    const url = new URL(origin);
    return (
      url.hostname === 'localhost' ||
      url.hostname === '127.0.0.1' ||
      /^192\.168\./.test(url.hostname) ||
      /^10\./.test(url.hostname) ||
      /^172\.(1[6-9]|2[0-9]|3[0-1])\./.test(url.hostname)
    );
  } catch {
    return false;
  }
}
```

Applied to:
- SSE connections
- WHIP offer/answer/ICE
- Overlay static serving

### Tauri Capabilities (`src-tauri/capabilities/default.json`)

```json
{
  "identifier": "default",
  "description": "Core capabilities",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "core:window:allow-close",
    "core:window:allow-minimize",
    "core:window:allow-maximize",
    "core:webview:allow-ipc",
    "fs:allow-read-file",
    "fs:allow-write-file",
    "dialog:allow-open",
    "dialog:allow-save",
    "shell:allow-open"
  ]
}
```

No `shell:allow-execute`, no `fs:allow-read-dir` beyond config.

### Secrets Handling

- `config.yaml`: never committed (`.gitignore`)
- Spotify tokens: stored in memory + config.yaml (plaintext, file perms 600)
- TikTok webhook secret: not stored; Connector sends per-request HMAC
- Tauri: no secret storage API used yet

## Web Security (Cloudflare Workers)

### WAF Rules

- Rate limit: 100 req/min per IP on `/api/*`
- Block known bad UAs
- Geo-block if needed (CF dashboard)

### Secret Binding

```toml
# wrangler.jsonc
[vars]
ENVIRONMENT = "production"

[[secrets]]
name = "DATABASE_URL"
name = "TIKTOK_WEBHOOK_SECRET"
name = "SPOTIFY_CLIENT_ID"
name = "SPOTIFY_CLIENT_SECRET"
name = "SESSION_SECRET"
```

Secrets injected at runtime, never in bundle.

### Authentication

- Session cookie: `HttpOnly; Secure; SameSite=Lax; Path=/`
- CSRF: `SameSite=Lax` + double-submit cookie on mutating endpoints
- Password: Argon2id (via `oslo/password`)

### Database

- Drizzle ORM: all queries parameterized
- Connection pool: `postgres` driver, max 10 connections
- Migrations: `drizzle-kit` versioned, reviewed in CI

## Overlay Security

### CSP for Overlays

Overlays served with:
```
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; connect-src 'self'; media-src 'self' blob:; img-src 'self' data: blob:;
```

No external resources allowed.

### Event Sanitization

Server validates all webhook payloads before broadcast:
- Type discrimination (tagged union)
- String length limits (max 500 chars for user text)
- No HTML/entity decoding → rendered as text

## Network

| Path | Transport | Auth |
|------|-----------|------|
| App ↔ TikTok Connector | HTTP (LAN) | HMAC-SHA256 |
| App ↔ Spotify API | HTTPS | Bearer token |
| App ↔ Overlay (SSE) | HTTP (LAN) | Origin allowlist |
| App ↔ Overlay (WHIP) | HTTP (LAN) | Origin allowlist |
| Web ↔ Database | HTTPS (Postgres) | Password + TLS |
| Web ↔ Spotify API | HTTPS | Bearer token |
| Web ↔ Client | HTTPS | Session cookie |

## Audit Checklist

### Pre-Release

- [ ] `bun audit` / `cargo audit` clean
- [ ] No `unsafe-inline` in production CSP (use nonces)
- [ ] All secrets in secret manager, not code
- [ ] Origin allowlist tested with spoofed headers
- [ ] SSE reconnection doesn't leak state
- [ ] WHIP rejects unknown codecs
- [ ] Rate limits enforced on all public endpoints
- [ ] Error messages don't leak stack traces
- [ ] Dependencies pinned, no `^`/`~` in lockfile

### Post-Release

- [ ] Monitor failed webhook verifications
- [ ] Alert on SSE connection spikes
- [ ] Rotate TikTok webhook secret quarterly
- [ ] Rotate Spotify client secret annually
- [ ] Review CF Workers logs for anomalies