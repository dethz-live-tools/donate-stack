# Webhooks

## TikTok Live Webhook

App receives events from [TikTok Live Connector](https://github.com/zerodytrash/TikTok-Live-Connector) via HTTP POST.

### Endpoint

`POST /api/tiktok/webhook`

Headers:
```
Content-Type: application/json
X-TikTok-Signature: sha256=<hex>
X-TikTok-Timestamp: <unix_ms>
```

### Signature Verification

```typescript
function verifySignature(body: string, signature: string, timestamp: string, secret: string): boolean {
  const expected = crypto
    .createHmac('sha256', secret)
    .update(timestamp + '.' + body)
    .digest('hex');
  return crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(expected));
}
```

- Timestamp tolerance: ±5 minutes
- Replay protection: timestamp + signature unique per request

### Event Types

#### Gift
```json
{
  "event": "gift",
  "timestamp": 1700000000000,
  "data": {
    "giftId": "12345",
    "giftName": "Rose",
    "giftType": 1,
    "repeatCount": 1,
    "receiverId": "67890",
    "sender": {
      "userId": "11111",
      "uniqueId": "sender_user",
      "nickname": "Sender"
    },
    "diamondCount": 100
  }
}
```

#### Chat
```json
{
  "event": "chat",
  "timestamp": 1700000000000,
  "data": {
    "comment": "Great stream!",
    "user": {
      "userId": "22222",
      "uniqueId": "chatter",
      "nickname": "Chatter"
    }
  }
}
```

#### Like
```json
{
  "event": "like",
  "timestamp": 1700000000000,
  "data": {
    "user": { "userId": "33333", "uniqueId": "liker", "nickname": "Liker" },
    "likeCount": 42
  }
}
```

#### Member (Follow)
```json
{
  "event": "member",
  "timestamp": 1700000000000,
  "data": {
    "user": { "userId": "44444", "uniqueId": "follower", "nickname": "Follower" }
  }
}
```

#### Room User (Join/Leave)
```json
{
  "event": "room_user",
  "timestamp": 1700000000000,
  "data": {
    "user": { "userId": "55555", "uniqueId": "viewer", "nickname": "Viewer" },
    "action": "join"  // or "leave"
  }
}
```

### Response

Success: `200 { "ok": true }`

Failure: `400/401/500 { "ok": false, "error": "..." }`

Connector retries on non-2xx with exponential backoff (max 5 retries).

---

## Spotify Webhook

App receives playback updates from Spotify via webhook (optional, polling is primary).

### Endpoint

`POST /api/spotify/webhook`

Headers:
```
Content-Type: application/json
X-Spotify-Signature: sha256=<hex>
```

### Verification

Same HMAC-SHA256 with `spotifyClientSecret`.

### Event

```json
{
  "event": "playback_update",
  "timestamp": 1700000000000,
  "data": {
    "track": { "id": "...", "name": "...", "artists": [{ "name": "..." }] },
    "progress_ms": 30000,
    "is_playing": true
  }
}
```

---

## Custom Webhooks (Configurable)

App can forward events to external URLs configured in `config.yaml`:

```yaml
webhookUri: "https://your-server.com/tiktok"          # All events
webhookUriChat: "https://your-server.com/tiktok/chat" # Chat only
webhookUriSpotify: "https://your-server.com/spotify"  # Spotify events
```

### Payload Format

```json
{
  "source": "tiktok|spotify",
  "event": "gift|chat|like|member|room_user|playback_update",
  "timestamp": 1700000000000,
  "data": { ... }
}
```

### Retry Policy

- Timeout: 5s
- Retries: 3 (exponential backoff: 1s, 2s, 4s)
- Dead letter: logged to server console after max retries

---

## Testing Webhooks

### Local Tunnel (ngrok/cloudflared)

```bash
# Terminal 1: start app
cd app && bun run dev

# Terminal 2: expose port 3001
ngrok http 3001
# → https://abc123.ngrok.io
```

Update TikTok Live Connector webhook URL to `https://abc123.ngrok.io/api/tiktok/webhook`.

### Manual curl

```bash
# Gift
curl -X POST http://localhost:3001/api/tiktok/webhook \
  -H "Content-Type: application/json" \
  -H "X-TikTok-Timestamp: $(date +%s)000" \
  -H "X-TikTok-Signature: sha256=$(echo -n "$(date +%s)000.${BODY}" | openssl dgst -sha256 -hmac "your_secret" | cut -d' ' -f2)" \
  -d '{"event":"gift","timestamp":1700000000000,"data":{"giftName":"Rose","diamondCount":100,"sender":{"uniqueId":"test","nickname":"Test"}}}'

# Chat
curl -X POST http://localhost:3001/api/tiktok/webhook \
  -H "Content-Type: application/json" \
  -d '{"event":"chat","timestamp":1700000000000,"data":{"comment":"Hello","user":{"uniqueId":"test","nickname":"Test"}}}'
```

---

## Security Checklist

- [ ] Use HTTPS in production
- [ ] Verify HMAC signature on every request
- [ ] Check timestamp freshness (±5 min)
- [ ] Rate limit: 100 req/s per IP
- [ ] Allowlist TikTok Connector IPs if possible
- [ ] Rotate webhook secret periodically
- [ ] Log failed verifications for audit