# Adanos plugin

[![Adanos MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.adanos/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.adanos/mcp)

This plugin connects your agent to [Adanos](https://adanos.com). Adanos measures how often stocks and ETFs are discussed on Reddit, X, News and Polymarket. It also measures how positive or negative that talk is.

With the plugin your agent can answer questions like these:

- Which stocks are most discussed on Reddit today?
- How is NVDA discussed on Reddit, X and News this week?
- Why is TSLA discussed right now?
- How does the buzz of AAPL, MSFT and GOOGL compare on X?
- How does the stock market feel today?
- Add AMD to my watchlist.

The plugin adds two parts:

- The Adanos MCP server at `https://adanos.com/mcp`. Its tools read market data. With a signed-in account they also read and change your Adanos watchlist.
- The `adanos` skill. It tells the agent which tool answers which question, what each call costs and which period each tool uses by default.

## Before you start

You need an Adanos account. A free account works. Your agent signs you in through a browser window. The plugin holds no API key.

Each tool that reads market data costs API calls from the monthly quota of your plan. The watchlist tools cost nothing. `get_mentions` and `analyze_text` are on the Professional plan only. On the other plans the server leaves the two tools out of the tool list. The plans are at [adanos.com/pricing](https://adanos.com/pricing).

## Install

### ChatGPT

Open [Adanos in the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b096c49a96c8191a750ecace9069d36). Choose **Install plugin**, then **Connect**. Sign in on adanos.com. In a chat, type `@Adanos`.

### Claude Code

```bash
claude plugin marketplace add adanos-software/adanos-mcp
claude plugin install adanos@adanos
```

Start a new session. Run `/mcp`, select `plugin:adanos:adanos` and sign in.

### Codex

```bash
codex plugin marketplace add adanos-software/adanos-mcp
codex plugin add adanos@adanos
codex mcp login adanos
```

Codex shares the plugin directory with ChatGPT, so you can also install Adanos from there.

### Grok Build

Cursor has been called Grok Build since November 30, 2026.

In the terminal app `grok`:

```bash
grok plugin install adanos-software/adanos-mcp --trust
```

Start a new session. Open `/mcps`, select `adanos` and press `i` to sign in.

In the editor:

```bash
git clone https://github.com/adanos-software/adanos-mcp.git ~/.cursor/plugins/local/adanos
```

Run **Developer: Reload Window**. Open **Customize** to check that the `adanos` skill and MCP server are there.

### Kiro

[Add to Kiro](https://kiro.dev/launch/mcp/add?name=adanos&config=%7B%22url%22%3A%22https%3A//adanos.com/mcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Kiro signs you in with OAuth in the browser.

### Other clients

Add a remote MCP server with this URL:

```text
https://adanos.com/mcp
```

The transport is Streamable HTTP. Sign-in uses OAuth. The client finds the OAuth endpoints through the server. A client without OAuth can send an Adanos API key in the `Authorization: Bearer` header or the `x-api-key` header.

## Tools

| Tool | What it answers | API calls |
| --- | --- | --- |
| `get_trending` | The most discussed stocks, ETFs, sectors or countries on one source | 1 |
| `get_ticker` | Buzz and sentiment of one stock per source, with the top subreddits and news sources | 1 per source |
| `explain_ticker` | Why a stock is discussed, per source | 1 per source |
| `compare_tickers` | Up to 10 stocks side by side on one source | 1 |
| `get_market_sentiment` | The mood of the whole stock market per source | 1 per source |
| `search` | Find a stock or ETF by name or ticker | 1 |
| `get_mentions` | When, where and in what mood one stock was mentioned on one source, with news headlines. No post text, no user names. Professional plan only | 1 |
| `analyze_text` | The sentiment of a finance text. Professional plan only | 1 |
| `get_usage` | Your plan and the calls you have left | 0 when signed in, 1 with an API key |
| `get_watchlist` | The stocks on your Adanos watchlist with last close, buzz and sentiment per source | 0 |
| `add_to_watchlist` | Adds up to 10 stocks to your watchlist | 0 |
| `remove_from_watchlist` | Removes up to 10 stocks from your watchlist | 0 |

The three watchlist tools need a signed-in account. With an API key the server leaves them out of the tool list. The plan sets how many stocks the watchlist holds.

## Data and privacy

The plugin sends your agent's tool calls to `https://adanos.com/mcp`. Nothing else leaves your machine through it. The plugin runs no local code and no hooks.

- Privacy policy: [adanos.com/privacy](https://adanos.com/privacy)
- Terms: [adanos.com/terms](https://adanos.com/terms)
- Support: [adanos.com/support](https://adanos.com/support) or support@adanos.com

## Files

| File | Read by |
| --- | --- |
| `mcp.json` | Codex, the Grok Build editor (Agent Plugins format) |
| `.mcp.json` | Claude Code, `grok`. The same server as `mcp.json`, with the transport written as `http` |
| `plugin.json` | Codex, the Grok Build editor (Agent Plugins format) |
| `.claude-plugin/plugin.json` | Claude Code, `grok` |
| `.claude-plugin/marketplace.json` | Claude Code |
| `.agents/plugins/marketplace.json` | Codex |
| `skills/adanos/SKILL.md` | All clients |
| `server.json` | The [official MCP Registry](https://registry.modelcontextprotocol.io) as `com.adanos/mcp` |
| `assets/` | The icon for directory listings |

## License

MIT. See [LICENSE](LICENSE).
