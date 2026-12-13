# Hi, I'm Rizqi 👋

**Full-Stack Developer & Roblox Developer** based in Bali, Indonesia (UTC+8), open to remote work with US and Australian teams.

I design, ship and operate production systems for real businesses: architecture, data model, deployment and day-to-day operation.
I use AI-assisted development (Claude Code, Codex) in my workflow, and every change is reviewed and tested before it reaches production.
Before software I spent nine years running operations and purchasing, so I build around how a business actually runs.

📫 rizky.subin@gmail.com

---

## 🚀 Featured work

> Most of my work is private: client code, my own commercial products, or private games.
> Below is what each project does and how it's built. Demos are available on request.

### 🏋️ Future Playground Gym: gym management platform (client project)
**Live:** [futureplayground.id](https://futureplayground.id)

A paid client project that replaced the gym's previous SaaS tool. It now runs the business every day and manages about 130 members.

- **Three apps on one API:** admin back office, front-desk point-of-sale, and a member self-service portal
- **16 business modules:** memberships, check-in, classes, personal-trainer packages, POS, PDF invoices, expenses, promotions, referrals and reporting
- Shipped in 7 weeks (380+ commits) with about 600 backend tests
- Runs on a Linux server with scripted deploys and nightly backups

`Laravel 12` `PHP 8` `Vue 3` `Pinia` `MariaDB` `Pest` `Vitest`

---

### 🧰 AssetDesk: desktop tool for Roblox creators (my product)
**Live:** [assetdesk.dev](https://assetdesk.dev)

A Windows desktop app and Roblox Studio plugin that help creators manage their game assets, with accounts, licensing, payments and a Discord community.

- Desktop app in **Rust + Tauri**, connected to a Roblox Studio plugin
- **Node.js backend:** Discord sign-in, accounts, signed licence tickets, shop, referrals and an admin panel
- **Payments:** local (QRIS / e-wallet) and international (card / PayPal), with webhooks that activate licences automatically
- Signed auto-updates delivered from Cloudflare R2. The app rejects any build it can't verify.
- Load-tested at 300 clients and 100 concurrent downloads

`Rust` `Tauri` `Node.js` `SQLite` `Cloudflare Workers` `R2` `Discord API`

---

### 🎮 Roblox development

- Built games across genres (fishing and collection sims, a fantasy roleplay RPG, a hero-summoner and a battleground) that reached **10M+ total visits** and earned **1M+ Robux**
- Sold **$10K+** of games and reusable systems, including 12 UI and gameplay kits (admin panel, HUD, limited-item shop, skill tree, donation leaderboard, gacha roll)
- Built an AI agent studio that works inside Roblox Studio to build, rebuild and audit 25+ places, with backups before every change, one writer at a time, and a server-authoritative economy

`Luau` `Roblox Studio` `Roblox Open Cloud` `MCP` `Python`

---

### 🤖 AI & social media automation

**YouTube production pipeline** (with a partner). A multi-agent workflow that takes a video from research to script, voiceover, visuals, render, upload and scheduling. My partner built the first framework. I turned it into daily production: **7 channels and 74 videos published**, about an hour from brief to a scheduled upload.

**Cross-platform publishing.** Meta Graph API integrations that publish Reels to Instagram and Facebook and posts to Threads, with token refresh, rate-limit handling and upload status polling. Plus an affiliate pipeline for Threads and TikTok that researches products, drafts posts for approval and publishes on a schedule.

`Python` `ffmpeg` `YouTube Data API` `Meta Graph API` `TikTok API` `LLM agents`

---

## 🛠️ Tech I work with

**Backend:** PHP / Laravel · Node.js · Rust · Python · MariaDB / MySQL · SQLite
**Frontend:** Vue 3 · Vite · Pinia · Tauri
**Infra:** Linux · Caddy · Cloudflare (Workers, R2, DNS) · Git
**Game dev:** Roblox Studio · Luau · Roblox Open Cloud
**AI:** Claude Code · Codex · multi-agent pipelines · MCP

## 💬 Open to

Remote full-stack, Roblox, AI automation or product engineering roles, and freelance builds.
