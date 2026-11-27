# Screen Share (WHIP/WebRTC)

## Overview

WHIP (WebRTC-HTTP Ingestion Protocol) lets OBS or mobile apps push a WebRTC stream to the app via HTTP. The app acts as WHIP endpoint, negotiates WebRTC, and serves the stream to overlays via WebRTC.

## Flow

```
OBS (WHIP Client)                    App (WHIP Server)                    Overlay (Browser)
     │                                      │                                   │
     ├──────── POST /offer (SDP) ─────────►│                                   │
     │                                      │                                   │
     │◄─────── 201 Created + Answer ────────┤                                   │
     │                                      │                                   │
     ├──────── PATCH /ice (candidate) ────►│                                   │
     │                                      │                                   │
     │                                      │◄─── EventSource /screen-share/stream
     │                                      │                                   │
     │                                      │──── Media Stream ─────────────────►│
     │                                      │        (via WebRTC)                 │
```

## Endpoints

| Endpoint | Method | Body | Response |
|----------|--------|------|----------|
| `/api/screen-share/offer` | POST | `{ sdp, type: "offer" }` | `201 { sdp, type: "answer" }` |
| `/api/screen-share/answer` | GET | — | `{ sdp, type: "answer" }` |
| `/api/screen-share/ice` | PATCH | `{ candidate, sdpMid, sdpMLineIndex }` | `204` |
| `/api/screen-share/stream` | GET | — | SSE (connection state) |

## OBS Setup

1. **Install WHIP Output Plugin**
   - OBS 30+ has built-in WHIP
   - Settings → Stream → Service: "WHIP"
   - Server: `http://localhost:3001/api/screen-share/offer`
   - Stream Key: (empty)

2. **Video Settings**
   - Encoder: H.264 (baseline/main/high) or VP8/VP9
   - Bitrate: 2500–6000 Kbps
   - Keyframe Interval: 2s
   - Profile: Main

3. **Audio**
   - Sample Rate: 48 kHz
   - Channels: Stereo
   - Codec: Opus (auto)

## Codec Negotiation

Server prefers (in order):
1. H.264 (profile-level-id=42e01f / 42001f)
2. VP8
3. VP9
4. AV1 (if available)

Client offer MUST include at least one supported codec. Server rejects with `415 Unsupported Media Type` if no match.

## ICE Handling

- Server: `stun:stun.l.google.com:19302` (default)
- TURN: not configured (LAN only)
- Candidate trickling: supported via PATCH `/ice`
- Timeout: 30s no candidates → connection failed

## Overlay Consumption

Overlay connects via WebRTC (not SSE):

```javascript
const pc = new RTCPeerConnection({
  iceServers: [{ urls: 'stun:stun.l.google.com:19302' }]
});

pc.ontrack = (e) => {
  videoElement.srcObject = e.streams[0];
};

// Fetch answer from server
const resp = await fetch('/api/screen-share/answer');
const answer = await resp.json();
await pc.setRemoteDescription(answer);

// Send local ICE candidates
pc.onicecandidate = (e) => {
  if (e.candidate) {
    fetch('/api/screen-share/ice', {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(e.candidate.toJSON())
    });
  }
};
```

## Configuration

`config.yaml`:
```yaml
screenShare:
  enabled: true
  port: 8080          # WHIP HTTP port (separate from main API)
  stunServer: "stun:stun.l.google.com:19302"
  maxBitrate: 6000    # kbps
```

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `415 Unsupported Media Type` | No common codec | Check OBS encoder settings; use H.264 Main |
| Connection times out | Firewall/NAT | Allow port 8080; use LAN IP |
| No video in overlay | ICE failed | Check STUN reachability; try TURN |
| Audio only | Video codec mismatch | Force H.264 in OBS |
| High latency | Buffering | Reduce OBS keyframe interval to 1s |

## Security

- Origin allowlist: `isAllowedOrigin()` checks `Origin` header
- No authentication on WHIP endpoints (LAN only)
- TLS: not supported in Tauri sidecar; use reverse proxy for WAN

## Limitations

- Single concurrent stream (one WHIP session)
- No recording/transcoding
- No simulcast/SVC
- Mobile Safari: requires user gesture to play autoplay video