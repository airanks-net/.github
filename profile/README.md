<div align="center">

# 🟩 AIR — Artificial Intelligence Ranking

### **AI optimization, made visible.**

**AIR** is how you see the way AI ranks the web. Look up any site's **AI Rank**, the AI files it
publishes, and who **AI** cites it alongside — in your browser, your terminal, your code, and your
agents. By [**airanks**.net](https://airanks.net).

[![Website](https://img.shields.io/badge/airanks.net-5fbb1f?style=for-the-badge&logo=googlechrome&logoColor=white)](https://airanks.net)
[![Toolbar](https://img.shields.io/badge/Get_the_Toolbar-000?style=for-the-badge&logo=googlechrome&logoColor=5fbb1f)](https://airanks.net/toolbar)

</div>

---

## 🔎 What is AIR?

Search changed — people ask **AI**, and AI decides which sites get recommended, cited, and seen.
**AIR (Artificial Intelligence Ranking)** measures that: a 0–10 score of how visible a domain is
across large language models, with the confidence interval behind it. It's **AI optimization** for
the age of AI search — the GEO/SEO layer for LLMs. Every tool below reads the same **airanks** API.

## 🧰 The AIR ecosystem

> One `air login` authenticates **every** client — shared auth across the whole toolkit
> (`AIR_API_KEY` env → `~/.config/air/auth.json` → anonymous).

### 🖥️ Use it
| Repo | What |
|---|---|
| 🧩 [**chrome-extension**](https://github.com/airanks-net/chrome-extension) | The AIR toolbar — any site's AI Rank, AI files & cited-alongside, in your browser |
| ⌨️ [**node-cli**](https://github.com/airanks-net/node-cli) | The reference `air` CLI (npm) — AI optimization from your terminal |
| 🦀 [**rust-cli**](https://github.com/airanks-net/rust-cli) · 🐹 [**go-cli**](https://github.com/airanks-net/go-cli) | Native `air` CLI ports (crates.io / single binary) |
| 🍺 [**homebrew-tap**](https://github.com/airanks-net/homebrew-tap) | `brew install airanks-net/tap/air` |

### 🧑‍💻 Build with it
| Repo | What |
|---|---|
| 📦 [**js-sdk**](https://github.com/airanks-net/js-sdk) | JS/TS API client (Node & browser) |
| 🐍 [**python-sdk**](https://github.com/airanks-net/python-sdk) | `pip install airanks` |
| 🐘 [**composer-package**](https://github.com/airanks-net/composer-package) | PHP client — `composer require airanks-net/api-client` |

### 🤖 Give it to your agents
| Repo | What |
|---|---|
| 🔌 [**mcp-server**](https://github.com/airanks-net/mcp-server) | MCP server — `air_rank` / `air_files` / `air_search` for Claude, Cursor, Cline… |
| 🧭 [**agent-toolkit**](https://github.com/airanks-net/agent-toolkit) | One "give any agent AIR" guide (MCP/CLI/REST) |
| 🐝 [**acp-agent**](https://github.com/airanks-net/acp-agent) | ACP agent (BeeAI Agent Communication Protocol) |
| ⚡ [**acp-zed**](https://github.com/airanks-net/acp-zed) | ACP agent (Zed Agent Client Protocol) |
| 🎬 [**claude-skills**](https://github.com/airanks-net/claude-skills) | Reusable Claude skills |

## 🚀 60-second start

```bash
# CLI
npx air nike.com            # or: brew install airanks-net/tap/air
air login                   # paste an API key or sign in via web — works across every client
```

```jsonc
// MCP (Claude Desktop / Cursor / Cline) — give your agent AIR
{ "mcpServers": { "air": { "command": "npx", "args": ["-y", "@airanks-net/mcp-server"] } } }
```

<div align="center">

**[airanks.net](https://airanks.net)** · **[Get the free toolbar →](https://airanks.net/toolbar)** · MIT licensed

*AIR — the authoritative rankings for AI web content.*

</div>
