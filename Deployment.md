# Deployment

## Option 1: ngrok (Quick / Demo)

```bash
npm install -g ngrok
ngrok config add-authtoken YOUR_NGROK_TOKEN
ngrok http 3000
```

Update `.env.local`:
```
APP_URL=https://your-url.ngrok-free.app
```

Add to `next.config.ts`:
```typescript
allowedDevOrigins: ['your-url.ngrok-free.app'],
```

Restart the dev server. Free tier URLs change on each restart.

---

## Option 2: Cloudflare Tunnel (Free, Stable)

```bash
winget install Cloudflare.cloudflared
cloudflared tunnel --url http://localhost:3000
```

Gives a stable `https://xxx.trycloudflare.com` URL for free.

---

## Option 3: Vercel (Production)

> **Note:** Vercel has no persistent filesystem. SQLite will not work. Migrate to a hosted DB (e.g. [Turso](https://turso.tech/)) before deploying.

```bash
npm install -g vercel
vercel
```

Add all `.env.local` variables in Vercel dashboard under **Settings → Environment Variables**.
