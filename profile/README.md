<p align="center">
  <img src="https://raw.githubusercontent.com/bydefeat/.github/main/profile/logo.svg" alt="Defeat" width="96" height="85">
</p>

<h1 align="center">Defeat</h1>

<p align="center">
  Open-source tools for building Discord bots with <code>$functions</code>.
</p>

<p align="center">
  <a href="https://docs.defeat.vn">Documentation</a> ·
  <a href="https://discord.defeat.vn">Discord</a> ·
  <a href="https://defeat.vn">defeat.vn</a>
</p>

| | Project | What it does |
| :-: | --- | --- |
| <img src="https://raw.githubusercontent.com/bydefeat/DefeatScript/main/.github/icon.svg" width="40" height="40" alt=""> | [**DefeatScript**](https://github.com/bydefeat/DefeatScript) | The scripting language. Over 1100 functions and 86 events, checked when the bot starts, with its own gateway and REST client. |
| <img src="https://raw.githubusercontent.com/bydefeat/DefeatDB/main/.github/icon.svg" width="40" height="40" alt=""> | [**DefeatDB**](https://github.com/bydefeat/DefeatDB) | Variables, leaderboards and cooldowns on SQLite, PostgreSQL, MySQL, MariaDB, Turso, MongoDB, Redis or Deno KV. |
| <img src="https://raw.githubusercontent.com/bydefeat/DefeatCanvas/main/.github/icon.svg" width="40" height="40" alt=""> | [**DefeatCanvas**](https://github.com/bydefeat/DefeatCanvas) | Rank, welcome and profile cards in one function, drawing, text layout and animated GIFs. |
| <img src="https://raw.githubusercontent.com/bydefeat/DefeatMusic/main/.github/icon.svg" width="40" height="40" alt=""> | [**DefeatMusic**](https://github.com/bydefeat/DefeatMusic) | Lavalink v4 music: playback, queues, loop modes and filters, with no dependencies. |
| <img src="https://raw.githubusercontent.com/bydefeat/DefeatLinked/main/.github/icon.svg" width="40" height="40" alt=""> | [**DefeatLinked**](https://github.com/bydefeat/DefeatLinked) | Discord linked roles: the OAuth2 flow and role connection metadata. |
| <img src="https://raw.githubusercontent.com/bydefeat/DefeatMinecraft/main/.github/icon.svg" width="40" height="40" alt=""> | [**DefeatMinecraft**](https://github.com/bydefeat/DefeatMinecraft) | Java and Bedrock server status, Query, player profiles and RCON. |
| <img src="https://raw.githubusercontent.com/bydefeat/DefeatLSP/main/.github/icon.svg" width="40" height="40" alt=""> | [**DefeatLSP**](https://github.com/bydefeat/DefeatLSP) | Language server and VS Code extension: errors as you type, completion, hover and quick fixes. |
| <img src="https://raw.githubusercontent.com/bydefeat/DefeatMCP/main/.github/icon.svg" width="40" height="40" alt=""> | [**DefeatMCP**](https://github.com/bydefeat/DefeatMCP) | MCP server so AI assistants can search functions, read the docs, and check and run DefeatScript. |

## Quick start

```sh
bun add @bydefeat/defeatscript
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

Runs on Bun, Node 22.13+ and Deno 2. Everything here is licensed under LGPL-3.0.
Packages are on npm under [`@bydefeat`](https://www.npmjs.com/org/bydefeat); the VS Code extension is on the [Marketplace](https://marketplace.visualstudio.com/items?itemName=bydefeat.defeatscript).
