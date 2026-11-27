# Overlays

## Specification

Each overlay is a self-contained static site served at `/overlays/<id>/` by the app server.

### Manifest (`overlay.json`)

```json
{
  "id": "unique-kebab-id",
  "name": "Display Name",
  "description": "One-line purpose",
  "version": "1.0.0",
  "author": "dethz",
  "category": "tiktok|spotify|stream|generic",
  "width": 440,
  "height": 160
}
```

Fields:
- `id` — filesystem directory name, URL segment
- `category` — filters in Overlays tab
- `width`/`height` — OBS browser source dimensions

### File Layout

```
app/overlays/<id>/
├── index.html      # Entry point, loads overlay.js
├── overlay.js      # Main logic (ES module)
├── overlay.css     # Styles (optional)
├── overlay.json    # Manifest (required)
└── assets/         # Images, fonts, sounds (optional)
```

### Runtime Contract

Overlay receives events via SSE from `EventSource('/api/overlays/stream')`.

Event types:
```typescript
type OverlayEvent =
  | { type: "tiktok:gift"; payload: TikTokGift }
  | { type: "tiktok:chat"; payload: TikTokChatMessage }
  | { type: "tiktok:like"; payload: { count: number } }
  | { type: "spotify:track"; payload: SpotifyTrack }
  | { type: "spotify:state"; payload: { playing: boolean } }
  | { type: "tts:playing"; payload: { id: string; text: string } }
  | { type: "config:change"; payload: Partial<Config> };
```

Overlay must:
1. Connect to SSE on load
2. Handle reconnection (exponential backoff)
3. Render within `width`×`height` viewport
4. No external network requests (CSP blocks)
5. Clean up on `beforeunload`

### Provided Globals

Injected by server into `index.html`:
```html
<script>
  window.OVERLAY_ID = "<id>";
  window.OVERLAY_CONFIG = { /* merged config */ };
  window.SSE_URL = "/api/overlays/stream";
</script>
```

### CSS Variables (theme)

```css
:root {
  --bg: #1e1e2e;
  --fg: #cdd6f4;
  --accent: #89b4fa;
  --accent-dim: #1e66f5;
  --border: #313244;
  --card: #181825;
  --warning: #f9e2af;
  --error: #f38ba8;
  --success: #a6e3a1;
}
```

Use `var(--fg)` etc. Overlays auto-adapt to app theme.

---

## Built-in Overlays

### tiktok-gift-alert
- **Size**: 440×160
- **Category**: tiktok
- **Shows**: Gift name, sender, coin count, combo animation
- **Config**: `giftAlertDuration`, `maxComboDisplay`

### spotify-brutalist
- **Size**: 400×200
- **Category**: spotify
- **Shows**: Album art, track, artist, progress bar, brutalist border
- **Config**: `showProgress`, `brutalistWeight`

### spotify-minimal-pill
- **Size**: 320×80
- **Category**: spotify
- **Shows**: Track + artist in pill, scrolls if long
- **Config**: `scrollSpeed`, `showArtist`

### stream-dual-ticker
- **Size**: 800×120
- **Category**: stream
- **Shows**: Top line = TikTok events, bottom = song requests/TTs
- **Config**: `tickerSpeed`, `maxItems`, `lineHeight`

---

## Developing New Overlays

### 1. Create Directory
```bash
mkdir -p app/overlays/my-overlay
```

### 2. Write Manifest
```json
{
  "id": "my-overlay",
  "name": "My Overlay",
  "description": "Does something cool",
  "version": "1.0.0",
  "author": "you",
  "category": "generic",
  "width": 400,
  "height": 200
}
```

### 3. Write `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Overlay</title>
  <link rel="stylesheet" href="overlay.css">
  <style>
    /* CSS variables injected by server */
  </style>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="overlay.js"></script>
</body>
</html>
```

### 4. Write `overlay.js`
```javascript
// overlay.js
const root = document.getElementById('root');
const config = window.OVERLAY_CONFIG || {};

let es = new EventSource(window.SSE_URL);
es.onmessage = (e) => {
  const event = JSON.parse(e.data);
  handleEvent(event);
};
es.onerror = () => {
  setTimeout(() => { es = new EventSource(window.SSE_URL); }, 2000);
};

function handleEvent(event) {
  switch (event.type) {
    case 'tiktok:gift':
      renderGift(event.payload);
      break;
    // ...
  }
}

function renderGift(gift) {
  const el = document.createElement('div');
  el.className = 'gift-alert';
  el.textContent = `${gift.user} sent ${gift.giftName} (${gift.coins} coins)`;
  root.appendChild(el);
  setTimeout(() => el.remove(), config.giftAlertDuration || 5000);
}
```

### 5. Write `overlay.css`
```css
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: system-ui, sans-serif; background: var(--bg); color: var(--fg); width: 100%; height: 100%; overflow: hidden; }
.gift-alert { padding: 8px 12px; background: var(--card); border: 1px solid var(--border); border-left: 4px solid var(--accent); animation: slideIn 0.3s ease; }
@keyframes slideIn { from { transform: translateX(-100%); opacity: 0; } to { transform: translateX(0); opacity: 1; } }
```

### 6. Test in App
- Run `bun run dev` in `app/`
- Open Overlays tab → "Install from local" → select folder
- Or copy to `app/overlays/` and restart

### 7. Package for Distribution
```bash
cd app/overlays/my-overlay
zip -r ../my-overlay.v1.0.0.zip .
```

---

## OBS Setup

1. **Add Browser Source**
   - Source → + → Browser
   - URL: `http://localhost:3001/overlays/<id>/` (local) or `https://your-domain.workers.dev/overlays/<id>/` (web)
   - Width/Height: match `overlay.json`
   - FPS: 30 or 60
   - **Uncheck** "Shutdown source when not visible" (keeps SSE alive)

2. **Transform**
   - Right-click source → Transform → Fit to screen / custom

3. **Audio** (if overlay plays TTS/sounds)
   - Source → Properties → "Control audio via OBS" ✓
   - Mixer: set to "Monitor and Output"

---

## Overlay API (Server)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/overlays` | GET | List installed overlays |
| `/api/overlays/:id` | GET | Get manifest + config |
| `/api/overlays/:id` | PUT | Update overlay config |
| `/api/overlays/install` | POST | Install from zip/file |
| `/api/overlays/:id` | DELETE | Uninstall |
| `/api/overlays/stream` | GET | SSE event stream |
| `/overlays/:id/` | GET | Static file serving |

---

## Migration Notes

- v1 manifests: `id`, `name`, `version` required
- v2 (planned): `permissions` array, `settingsSchema` for config UI
- Breaking: `category` enum may expand