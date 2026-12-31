# X (Twitter) MCP server for Claude, ChatGPT, Codex, Cursor and other AI apps

Weir lets an AI app **search and read public X (Twitter) posts, without an X developer account, an X API
key or browser cookies**. Add one URL and sign in. There is nothing to install.

```
https://api.weirapp.io/mcp
```

Then ask in plain words: "What are people saying about our launch on X this week?" The app searches posts
with X's own operators and reads replies, quotes, threads, profiles, followers, Lists, Spaces and Articles.

|                 |                                                                                                                                    |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Works in        | Claude (web, desktop, mobile), Claude Code, ChatGPT, Codex, Cursor, VS Code, Gemini CLI, and every client that speaks remote MCP     |
| Sign-in         | OAuth in the browser; an API key for scripts, CI and agent frameworks                                                                |
| Price           | 2,000 free credits a month, no card. 1,000 posts from search are about 1,050 credits, $0.105 to $0.175                                |
| Alerts          | Saved searches and accounts on a schedule; with Weir Pro, $29 a month, new posts of up to 50 accounts within seconds                  |
| Writes to X     | Never. It cannot post, like, follow or send messages                                                                                  |
| Official?       | No. Weir is independent and not affiliated with X Corp.                                                                               |
| MCP Registry    | `io.weirapp/weir`                                                                                                                     |

Website: https://weirapp.io · Docs: https://docs.weirapp.io/mcp · Prices: https://weirapp.io/pricing

## Install in one command

| Where | Commands |
| --- | --- |
| Claude Code (plugin: the server plus a skill that tells Claude when to use it) | `/plugin marketplace add weirapp/x-twitter-mcp`, then `/plugin install weir@weirapp` |
| Codex (plugin: the server plus the same skill) | `codex plugin marketplace add weirapp/x-twitter-mcp`, then `codex plugin add weir@weirapp` |
| Gemini CLI (extension: the server plus `GEMINI.md`) | `gemini extensions install https://github.com/weirapp/x-twitter-mcp` |
| Any agent that reads skills | `npx skills add weirapp/x-twitter-mcp` |

Each one signs you in with OAuth in the browser. In Codex, run `codex mcp login weir` once. Step by step:
[Claude Code](https://weirapp.io/integrations/claude-code), [Codex](https://weirapp.io/integrations/codex).

## Set it up by hand

| Client | How |
| --- | --- |
| Claude (web, desktop, mobile) | Customize → Connectors → + Add → Add custom connector, URL `https://api.weirapp.io/mcp` (Team/Enterprise: Organization settings → Connectors) |
| Claude Code | `claude mcp add --transport http weir https://api.weirapp.io/mcp`, then `/mcp` to sign in |
| ChatGPT | Plugins → Add custom MCP server, URL `https://api.weirapp.io/mcp` (plan permitting) |
| Cursor | [`configs/cursor.mcp.json`](configs/cursor.mcp.json) in `~/.cursor/mcp.json` |
| VS Code (Copilot) | [`configs/vscode.mcp.json`](configs/vscode.mcp.json) in `.vscode/mcp.json` |
| Codex | [`configs/codex.config.toml`](configs/codex.config.toml) in `~/.codex/config.toml`, then `codex mcp login weir` |
| Devin Desktop | [`configs/devin-desktop.mcp_config.json`](configs/devin-desktop.mcp_config.json) |
| CI / headless (API key) | [`configs/claude-code.mcp.json`](configs/claude-code.mcp.json) with `WEIR_API_KEY` in the environment |

Full, current instructions for every client: https://docs.weirapp.io/mcp-coding-agents and
https://docs.weirapp.io/mcp-chat-apps

Check it works: ask your assistant "What's my Weir usage?" — it calls `get_usage`, which is free.

## Example prompts

- "What are developers on X saying about usage-based pricing this month? Summarise the main points."
- "Read the replies to https://x.com/… and group the main objections."
- "Read this X Article and give me the key claims: https://x.com/…/status/…"
- "Find recent X posts from @OpenAI with at least 500 likes about agents."
- "Watch X for new posts that mention our product and send them to Slack."

## Questions

### How can Claude or ChatGPT read tweets?

On their own they mostly can't: x.com refuses their built-in browsers. With this server connected they call
`get_x_post` for a link and `search_x` for a topic, and get the text, the author, the counts and the replies.

### Do I need an X developer account or an X API key?

No. You sign in to Weir, with Google, GitHub or an email address.

### How is this different from X's own MCP server?

X's server, `https://api.x.com/mcp`, runs under X's own terms. It needs the client ID of your own X developer
app and costs $0.005 for each post read, with no free monthly credits (December 2026). Weir needs neither
and only reads. [14 X MCP servers compared](https://weirapp.io/blog/x-mcp-servers-compared), ours included.

### What does it cost?

A successful call costs 1 credit, plus 1 for each post or listed account and 2 for each profile. Calls that
fail are free. After the 2,000 free credits of the month, packs start at $10 for 60,000 and never expire.
[Worked examples](docs/pricing.md)

### How far back does the search reach?

To 2006, like X's own search. X serves about 20 posts a page, and `meta.nextCursor` leads to the next one.

### Can it tell me about new posts?

Yes. A monitor checks a search or an account on a schedule and sends only new posts to Slack, Discord,
Telegram, a webhook or an RSS feed. For posts within seconds, a live list watches up to 50 accounts with
[Weir Pro](https://weirapp.io/twitter-alerts).

### TwitterAPI.io shut down. How do I move?

It stopped on 19 December 2026: every call answers HTTP 410 `service_discontinued`. Add the URL above in
place of its MCP server. Code that called it can stay: 24 of its endpoints answer at Weir under the same paths, so
you change one address. The [migration page](https://github.com/weirapp/twitterapi-io-migration) has a checker for
your project and a skill for coding agents.

## Tools

34 tools. The ones used most:

- **Search:** `search_x` (X's own operators, 20 posts a page), `search_x_users`
- **Posts:** `get_x_post`, `get_x_posts` (many at once), `get_x_thread`, `get_x_replies`,
  `get_x_quotes`, `get_x_retweeters`, `get_x_article`
- **Accounts:** `get_x_user`, `get_x_user_posts`, `get_x_user_followers`, `get_x_user_following`,
  `get_x_user_about` (the country X shows)
- **Lists and Spaces:** `get_x_list_posts`, `get_x_list_members`, `get_x_space`
- **Account and monitors:** `get_usage`, `get_limits`, `list_monitors`, `list_monitor_results`

All data tools are read-only and annotated as such. Tools accept pasted links as well as ids.

## Documentation

The [docs folder](docs/README.md) has a page for each group of endpoints (Twitter search API,
followers API, user timeline, threads, Lists, Spaces, monitors and webhooks), each with its price,
parameters, a curl example and a Python example.

- [Pricing](docs/pricing.md): what 1,000 posts, profiles or followers cost, worked out.
- [Connect an AI app](docs/connect.md): Claude, ChatGPT, Cursor, Codex and VS Code.
- [Add Weir to Claude in one click](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Weir&connectorUrl=https%3A%2F%2Fapi.weirapp.io%2Fmcp):
  opens Claude's "Add custom connector" dialog with Weir filled in, for you to confirm.

This repository holds a plugin for Claude Code, Codex and Cursor, a Gemini CLI extension, an agent
skill, a command line and ready-made client configurations. The server itself is hosted.

**Writing code against the API?** A second server searches Weir's documentation, with no sign-in:

```
https://docs.weirapp.io/api/mcp
```

Its tools are `search_docs`, `read_doc` and `list_docs`. In Claude Code:
`claude mcp add --transport http weir-docs https://docs.weirapp.io/api/mcp`.

## Notes

Weir reads public data only and never posts, likes or messages. It is independent and not
affiliated with X Corp. Support: support@weirapp.io
