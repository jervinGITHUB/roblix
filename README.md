# Roblox Robux UI — Render Deploy

## Files
```
roblox-robux/
├── server.js          ← Express backend (Roblox API proxy)
├── package.json
├── render.yaml        ← Render config
└── public/
    └── index.html     ← Frontend UI
```

## Deploy to Render (Free)

1. Push this folder to a **GitHub repo**
2. Go to [render.com](https://render.com) → New → Web Service
3. Connect your GitHub repo
4. Render auto-detects `render.yaml` — just click **Deploy**
5. Your live URL will be something like `https://roblox-robux.onrender.com`

## How the Roblox API works

The frontend calls `/api/search/:username` and `/api/avatar/:userId` — both are handled by `server.js` which proxies to:
- `https://users.roblox.com` — username search
- `https://thumbnails.roblox.com` — avatar headshots (returned as image bytes)

This bypasses CORS completely since the server makes the requests, not the browser.
