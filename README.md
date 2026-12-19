<p align="center">
  <img src="./banner-dark.svg" alt="Alex Jenkinson — Builder at ideaSquared" width="100%">
</p>

I'm Alex, a UK-based builder running **[ideaSquared](https://ideasquared.co.uk)** (i2), a small venture studio that ships open-source and indie products, and now games too: **Wellyboot Games** is building its first game, **Muck In**, a co-op farming game. By day I work in quality assurance; evenings and weekends go into products, games and a homelab.

- 🐾 **Building [AdoptDontShop](https://github.com/ideaSquared/adopt-dont-shop)**: an open-source (AGPL-3.0) pet adoption platform for UK rescues, with rescue verification against the Charity Commission and Companies House.
- 🎨 **Running [CreatrGrid](https://creatrgrid.com)**: auto-updating websites for creators, now in live beta.
- 🚜 **Making Muck In** (`game-muck-in`): a co-op farming game in Unity, the first title from Wellyboot Games.
- 🏠 **Self-hosting everything**: a public, documented [homelab](https://github.com/ParagonJenko/home-server) on Proxmox, set up so that an agent can run it under written rules.

<p>
  <a href="https://github.com/ParagonJenko"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://www.linkedin.com/in/alex-jenkinson/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://x.com/paragonjenko"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"></a>
  <a href="https://www.instagram.com/paragonjenko"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
</p>

<p>
  <a href="https://ideasquared.co.uk"><img src="https://img.shields.io/badge/ideaSquared-7c5cff?style=for-the-badge&logo=lightning&logoColor=white" alt="ideaSquared"></a>
  <a href="https://alexjenkinson.com"><img src="https://img.shields.io/badge/Blog-22d3ee?style=for-the-badge&logo=rss&logoColor=white" alt="Blog"></a>
  <a href="https://adoptdontshop.app"><img src="https://img.shields.io/badge/AdoptDontShop-f97316?style=for-the-badge&logo=datadog&logoColor=white" alt="AdoptDontShop"></a>
  <a href="https://creatrgrid.com"><img src="https://img.shields.io/badge/CreatrGrid-ec4899?style=for-the-badge&logo=squarespace&logoColor=white" alt="CreatrGrid"></a>
  <a href="mailto:alexjenkinson@ideasquared.co.uk"><img src="https://img.shields.io/badge/Email-30363d?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email"></a>
</p>

[Featured projects](#-featured-projects) · [Tools you can use](#-tools-you-can-use) · [Engineering](#-engineering) · [Stack](#-stack) · [Now](#-now)

---

### 🚀 Featured projects

| Project | What it is | Stack | Status |
|---|---|---|---|
| 🐾 [**AdoptDontShop**](https://github.com/ideaSquared/adopt-dont-shop) | Pet adoption platform for UK rescues: listings, applications, rescue verification | 3× React apps, Node/Express, PostgreSQL, Redis, Nginx | Pre-alpha · closed beta Q1 2027 |
| 🎨 [**CreatrGrid**](https://creatrgrid.com) | Creator websites that update themselves | TypeScript | Live beta |
| 🎬 [**Pairflix**](https://github.com/ideaSquared/pairflix) | Watch-together picker for couples and friends | TypeScript | Parked |
| 🚜 **Muck In** (`game-muck-in`) | Co-op farming game, the first game from Wellyboot Games | Unity | In development |
| 🏠 [**home-server**](https://github.com/ParagonJenko/home-server) | Homelab as code: Proxmox, Jellyfin + Arrs, Frigate NVR, AdGuard, monitoring | Proxmox, Docker, Cloudflare, Tailscale | Built |
| 🎮 **Wellyboot Games** | Indie game studio under i2 | Unity | Building its first game |
| 🏡 **local-property-finder** | Private, self-hosted property search with filters and Discord alerts, running in its own LXC on the homelab | TypeScript, React, SQLite, Docker | Private · in use |

---

### 🧰 Tools you can use

| If you want to… | Use |
|---|---|
| Ship releases from a repo with less ceremony | [`shipper`](https://github.com/ideaSquared/shipper) (MIT) |
| Bootstrap shared engineering standards across repos | [`eng`](https://github.com/ideaSquared/eng) (MIT) |
| See a computer-aided dispatch demo | [`demo-computer-aided-dispatch`](https://github.com/ideaSquared/demo-computer-aided-dispatch) (MIT) |
| Make giant multi-line emoji in Slack | [`slackbot-multiline-emoji-js`](https://github.com/ParagonJenko/slackbot-multiline-emoji-js) |
| Generate brand social posts from a spreadsheet | [`social-generator`](https://github.com/ideaSquared/social-generator) |
| Streamline posting across social channels | [`social-publisher`](https://github.com/ideaSquared/social-publisher) |

---

### 🛠️ Engineering

#### AdoptDontShop: a production-shaped monorepo on a hobby budget
Three React frontends (adopters, rescues, admin) share one Express API, with PostgreSQL and Redis behind Nginx. The deploy pipeline is designed around SHA-tagged Docker images, published to GHCR by GitHub Actions and promoted from staging to production on Netcup. The project runs on **≤ £200/month**, and every PR branches from and targets `main`, with no stacked PRs.

#### Homelab that's safe to hand to an agent
After a btrfs pool filled up and took containers down with it, I rebuilt the lab from scratch around **20 numbered design rules** in a MUST / WHY / VERIFY format. Root disks live on internal SSDs, backups sit on separate hardware with retention caps, and alerts fire at 80% disk. Services use real wildcard TLS on `*.home.alexjenkinson.com`. Agents get scoped Proxmox tokens with no destroy or format rights, and every shell command needs a human yes.

#### Home Assistant: the house as an integration test
Home Assistant ties the flat together. Zigbee sensors (Sonoff and Aqara) watch temperature, humidity and water leaks, Eufy cameras feed in, and the robot vacuum runs on automations. The Octopus Energy integration tracks smart-meter usage. Everything is rental-friendly: no drilling, no rewiring.

#### QA mindset, everywhere
My day job is QA Analyst in operations quality assurance at **Monzo**. I own the QA technical work there: dbt models for QA sampling, Apps Script and Google Sheets allocators, first response on QA infrastructure incidents, and leading migrations off Google Forms and Airtable into internal tools. That shapes how I build: test the boring path, write the runbook, and make failure loud.

#### ideaSquared → limited company
i2 becomes a UK Ltd in Q1 2027. Rather than winging it, I'm building a **Company kit**: governance and audit-ready documents, templates wherever a document would repeat across ventures, and the calendar of filings and fees. It's split into what only i2 needs and what any spin-out venture can reuse.

```mermaid
flowchart LR
  Dev[Push to main] --> CI[GitHub Actions]
  CI --> Img[SHA-tagged image → GHCR]
  Img --> Stg[Netcup staging]
  Stg -->|promote| Prod[Netcup production]
  Prod --> Users[Rescues and adopters]
```

---

### 🧱 Stack

| Area | Tools |
|---|---|
| Languages | TypeScript, JavaScript, Python, SQL |
| Frontend | React |
| Backend | Node.js, Express, PostgreSQL, Redis |
| Data | dbt, Google Apps Script |
| Infra | Docker, GitHub Actions, GHCR, Netcup, Nginx, Cloudflare |
| Homelab | Proxmox, TrueNAS SCALE, Jellyfin, Frigate, AdGuard, Tailscale, Home Assistant |
| Games | Unity |

---

### 📍 Now

| Track | Where | Status |
|---|---|---|
| AdoptDontShop closed beta | [adopt-dont-shop](https://github.com/ideaSquared/adopt-dont-shop) | 🟡 Signing up the first rescues |
| ideaSquared → Ltd | [ideasquared.co.uk](https://ideasquared.co.uk) | 🟡 Q1 2027, Company kit in progress |
| CreatrGrid | [creatrgrid.com](https://creatrgrid.com) | 🟢 Live beta |
| Muck In | Wellyboot Games | 🟡 First game in development |
| Homelab | [home-server](https://github.com/ParagonJenko/home-server) | 🟢 Built |

---

### 🦆 Off the clock

Video games, nice bars, and a growing collection of themed rubber ducks (they double as debugging staff). Big fantasy nerd: seven LOTR tattoos and counting, in a patchwork style.

---

<p align="center"><sub>Built in Macclesfield 🇬🇧 · Questions about rescues, self-hosting or i2? <a href="mailto:alexjenkinson@ideasquared.co.uk">Get in touch</a></sub></p>
