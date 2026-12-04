# Shardstorm

▶ **Play on OpenGame (Game Jam #1 entry):** https://opengame.io/g/apdcstce9t  
▶ **Mirror:** https://shardstorm.nsol-studio.workers.dev

**Drop. Mine. Build. Outlast the Storm.** A 30-player craft battle royale that runs in the browser.

- A new procedurally generated island every match
- Harvest wood, stone and shard, and build walls instantly
- 5 weapon classes in 5 rarities, plus heals, shields, grenades and drivable rovers
- 29 AI rivals, a 6-phase shrinking storm, and matches of about 5 minutes
- A free 50-tier Season Pass, daily challenges, a Locker and career stats
- Guided training for new players, plus a full in-game guide

📖 **How to play:** see [USER_GUIDE.md](USER_GUIDE.md), or open **Guide** in the game's menu.

## Run it
It's a single file with no build step and no dependencies. You can either:
- open `index.html` in a modern browser, or
- serve the folder: `python -m http.server 8000`, then visit http://localhost:8000

## Deploy
The game is hosted on Cloudflare Workers as a static site at https://shardstorm.nsol-studio.workers.dev. To update it, run this from a folder that contains only `index.html`:
```
wrangler deploy --assets . --name shardstorm --compatibility-date 2026-11-01
```

## Rules compliance (OpenGame Game Jam #1)
Plays in a desktop browser. No sign-in, payments, crypto or ads. All art is drawn in code and all audio is synthesized with Web Audio. Saves use `localStorage`.

© 2026 Shardstorm. Made for OpenGame Game Jam #1.
