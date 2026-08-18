# Muscle Legends Helper — Website

Static site (no build step) for the Muscle Legends Helper Discord bot: home page, Privacy Policy, and Terms of Service.

## Files
- `index.html` — home page (game info, bot features, Discord CTA)
- `privacy.html` — Privacy Policy
- `terms.html` — Terms of Service
- `styles.css` — shared styles
- `vercel.json` — clean URLs + basic security headers

## Deploy to Vercel

**Option A — Vercel CLI**
```bash
npm i -g vercel
cd muscle-legends-site
vercel        # first deploy, follow prompts
vercel --prod # promote to production
```

**Option B — GitHub**
1. Push this folder to a new GitHub repo.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
3. Framework preset: **Other** (static). No build command, no output directory needed — Vercel serves the root as-is.
4. Deploy.

## Editing content later
- Discord invite link: `https://discord.gg/6r4g6KWE8s` — used in `index.html`, `privacy.html`, `terms.html`.
- Roblox game link: `https://www.roblox.com/games/3623096087/Muscle-Legends`.
- Update the "Last updated" dates in `privacy.html` / `terms.html` whenever policy text changes.
