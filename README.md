# Hi, I'm Rizqi 👋

**AI-Native Full-Stack Developer** based in Bali, Indonesia (UTC+8), open to remote work with US and Australian teams.

I build and run production systems end to end: architecture, data model, deployment and day-to-day operation.
I use AI-assisted development (Claude Code, Codex) in my workflow. Every change is reviewed and tested before it reaches production.
Before tech I spent 9 years in operations and procurement, so I build for how a business actually works.

📫 rizky.subin@gmail.com

---

## 🚀 Featured work

> Most of my work is private: either client code or my own commercial product.
> Below is what each one does and how it is built. Demos are available on request.

### 🏋️ Future Playground Gym: gym management system (client project)
**Live:** [futureplayground.id](https://futureplayground.id)

A paid client project that replaced the gym's previous SaaS subscription. It now runs the business every day.

- **Three apps on one API:** admin back office, staff/cashier point-of-sale, and a member self-service portal
- **16 business modules:** memberships, check-in, classes, personal-trainer packages, shop/POS, PDF invoices, expenses, promotions, referrals, membership freezes and reporting
- Deployed on a Linux server with scripted deploys and automated nightly backups
- Delivered in about 7 weeks

PLaravel 12P PPHP 8P PVue 3P PPiniaP PMySQLP PCaddyP PPestP

---

### 🧰 AssetDesk: desktop tool for Roblox creators (my product)
**Live:** [assetdesk.dev](https://assetdesk.dev)

A Windows desktop app and Roblox Studio plugin that help creators manage their game assets. The product also includes accounts, licensing, payments and a Discord community.

- Desktop app in **Rust + Tauri**, connected to a Roblox Studio plugin
- **Node.js backend:** Discord login, accounts, short-lived signed licence tickets, shop, referrals and an admin panel
- **Payments:** local (QRIS / e-wallet) and international (card / PayPal), with webhooks that activate licences automatically
- Website on **Cloudflare Workers**, with installers and signed auto-updates delivered from Cloudflare R2
- Covered by an automated test suite

PRustP PTauriP PNode.jsP PSQLiteP PCloudflare WorkersP PR2P PDiscord APIP

---

### 🤖 AI agent systems

**YouTube production pipeline** (with a partner). A multi-agent workflow that takes a video from research to script, voiceover, visuals, render, upload and scheduling. My partner built the first version of the framework. I turned it into a daily production system: a faster render engine, lower AI costs, scheduled auto mode and cross-posting to Instagram, Facebook and Threads. It runs several faceless channels.
PPythonP PffmpegP PYouTube Data APIP PTTS / STTP PLLM agentsP

**Agentic Roblox studio.** AI agents that build, rebuild and audit Roblox games directly in Roblox Studio. Every change has a backup first, only one agent can write at a time, and game economy logic stays on the server.
PLuauP PRoblox StudioP PMCPP PPythonP

**Affiliate automation.** A pipeline that researches products, drafts posts for approval, schedules publishing and reports commissions.
PPythonP PPlatform APIsP

---

## 🛠️ Tech I work with

**Backend:** PHP / Laravel · Node.js · Rust · Python · MySQL · SQLite
**Frontend:** Vue 3 · Vite · Tauri
**Infra:** Linux · Caddy · Cloudflare (Workers, R2, DNS) · systemd
**AI:** Claude Code · Codex · multi-agent orchestration · MCP · human-in-the-loop design
**Game dev:** Roblox Studio · Luau

## 💬 Open to

Remote full-stack, AI automation or product engineering roles, and freelance builds.


