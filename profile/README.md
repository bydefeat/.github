<p align="center">
  <img src="https://raw.githubusercontent.com/bydefeat/.github/main/profile/logo.svg" alt="DEFEAT" width="96" height="85">
</p>

<h1 align="center">DEFEAT</h1>

<p align="center">
  A software studio from Vietnam. We build software for clients, from idea to operation,<br>
  and open-source our own tools when we have time to spare.
</p>

<p align="center">
  <a href="https://defeat.vn">defeat.vn</a> ·
  <a href="https://defeat.vn/services">Services</a> ·
  <a href="https://defeat.vn/products">Products</a> ·
  <a href="https://defeat.vn/contact">Contact</a> ·
  <a href="https://docs.defeat.vn">Docs</a>
</p>

## What we do

- **[Custom software](https://defeat.vn/services/custom-software)** — Systems built for your business: ERP, CRM, operations and integrations.
- **[Websites and web apps](https://defeat.vn/services/web-development)** — Corporate sites, e-commerce, portals and SEO-ready web apps.
- **[Mobile apps](https://defeat.vn/services/mobile-apps)** — Cross-platform iOS and Android apps, from MVP to scale, with store release support.
- **[Dedicated team](https://defeat.vn/services/dedicated-team)** — An engineering team that works inside your process.
- **[Source code and solutions](https://defeat.vn/services/source-code-solutions)** — Ready-made source code, deployed fast and customised to your brand.
- **[Cloud, DevOps and maintenance](https://defeat.vn/services/cloud-devops)** — Cloud infrastructure, CI/CD, monitoring and maintenance.

**How we work:** discovery and UX, UI design, development, then hosting with an SLA. Each step ends with a deliverable you review before we move on.

Have a project? Write to [contact@defeat.vn](mailto:contact@defeat.vn) or use [defeat.vn/contact](https://defeat.vn/contact) for a free consultation and quote.

## Open source

What we build between client projects: DefeatScript, a language for writing Discord bots with `$functions`, and the packages around it.

- <img src="https://raw.githubusercontent.com/bydefeat/DefeatScript/main/.github/icon.svg" width="16" height="16" alt=""> **[DefeatScript](https://github.com/bydefeat/DefeatScript)** — The scripting language. Over 1200 functions, checked before the bot starts, with its own gateway, a sandbox mode, translations and hot reload.
- <img src="https://raw.githubusercontent.com/bydefeat/DefeatDB/main/.github/icon.svg" width="16" height="16" alt=""> **[DefeatDB](https://github.com/bydefeat/DefeatDB)** — Variables, leaderboards and cooldowns on SQLite, PostgreSQL, MySQL, MariaDB, Turso, MongoDB, Redis or Deno KV.
- <img src="https://raw.githubusercontent.com/bydefeat/DefeatCanvas/main/.github/icon.svg" width="16" height="16" alt=""> **[DefeatCanvas](https://github.com/bydefeat/DefeatCanvas)** — Rank, welcome and profile cards, drawing, text layout and animated GIFs.
- <img src="https://raw.githubusercontent.com/bydefeat/DefeatMusic/main/.github/icon.svg" width="16" height="16" alt=""> **[DefeatMusic](https://github.com/bydefeat/DefeatMusic)** — Lavalink v4 music: playback, queues, filters, lyrics, autoplay and 24/7 mode.
- <img src="https://raw.githubusercontent.com/bydefeat/DefeatLinked/main/.github/icon.svg" width="16" height="16" alt=""> **[DefeatLinked](https://github.com/bydefeat/DefeatLinked)** — Discord linked roles: the OAuth2 flow and role connection metadata.
- <img src="https://raw.githubusercontent.com/bydefeat/DefeatMinecraft/main/.github/icon.svg" width="16" height="16" alt=""> **[DefeatMinecraft](https://github.com/bydefeat/DefeatMinecraft)** — Java and Bedrock server status, Query, player profiles and RCON.
- <img src="https://raw.githubusercontent.com/bydefeat/DefeatGiveaways/main/.github/icon.svg" width="16" height="16" alt=""> **[DefeatGiveaways](https://github.com/bydefeat/DefeatGiveaways)** — Giveaways with buttons, requirements, rerolls and timers that survive restarts.
- <img src="https://raw.githubusercontent.com/bydefeat/DefeatTopgg/main/.github/icon.svg" width="16" height="16" alt=""> **[DefeatTopgg](https://github.com/bydefeat/DefeatTopgg)** — Top.gg votes through a webhook, server count posting and vote checks.
- <img src="https://raw.githubusercontent.com/bydefeat/DefeatLSP/main/.github/icon.svg" width="16" height="16" alt=""> **[DefeatLSP](https://github.com/bydefeat/DefeatLSP)** — Language server and VS Code extension: errors as you type, completion, hover, inlay hints, formatting, references and rename.
- <img src="https://raw.githubusercontent.com/bydefeat/DefeatMCP/main/.github/icon.svg" width="16" height="16" alt=""> **[DefeatMCP](https://github.com/bydefeat/DefeatMCP)** — MCP server so AI assistants can read the docs, check DefeatScript and run it in a simulated Discord.
- <img src="https://raw.githubusercontent.com/bydefeat/DefeatStudio/main/.github/icon.svg" width="16" height="16" alt=""> **[DefeatStudio](https://github.com/bydefeat/DefeatStudio)** — A local web studio: design messages, wire flows with arrows and test them in a simulated Discord.

```sh
npm i @bydefeat/defeatscript
```

```ts
import { DefeatClient } from "@bydefeat/defeatscript"

const client = new DefeatClient({
  token: process.env.DISCORD_TOKEN!,
  prefixes: ["!"],
  commands: [{ name: "ping", code: "Pong! $ping ms" }],
})

await client.login()
```

Runs on Bun, Node 22.13+ and Deno 2. Docs at [docs.defeat.vn](https://docs.defeat.vn), packages on npm under [`@bydefeat`](https://www.npmjs.com/org/bydefeat), the editor extension on the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=bydefeat.defeatscript). All LGPL-3.0. Questions and ideas are welcome on [Discord](https://discord.defeat.vn).
