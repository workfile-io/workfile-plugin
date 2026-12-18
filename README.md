<p align="center"><a href="https://workfile.io"><img src="assets/logo.png" width="72" alt="Workfile"></a></p>

<h1 align="center">Workfile for AI apps</h1>

<p align="center">Build and edit your small-business website from Claude Code, Codex, Claude or ChatGPT.</p>

Connects your AI app to [Workfile](https://workfile.io), so it can make a website for your shop, clinic, studio or bakery, change prices, hours and photos, and publish when you say so. You sign in with Workfile and choose which sites it may work on and whether it may publish. Every change can be undone.

## Install

**Claude Code**

```
claude plugin marketplace add Workfile-IO/workfile-plugin
claude plugin install workfile@workfile
```

**Codex**

```
codex mcp add workfile --url https://workfile.io/mcp
codex mcp login workfile
```

**Claude and ChatGPT:** add `https://workfile.io/mcp` as a custom connector.

## What's inside

| Path | What it is |
|---|---|
| `.mcp.json` | The connection to Workfile's MCP server, `https://workfile.io/mcp` (sign-in with OAuth) |
| `skills/workfile-website/` | A skill that teaches the agent Workfile's way of working: facts as content, check before showing, publish only on the owner's word |
| `.claude-plugin/` | The Claude Code plugin and marketplace files |
| `.codex-plugin/` | The Codex plugin file |

## Try it

- "Make a website for my bakery in Bandra West: bread, croissants and cookies, orders on WhatsApp."
- "Haircut is now ₹400, and we're closed on Mondays."
- "Check my site on a phone."

## Links

[Docs](https://workfile.io/docs/build-with-ai) · [Examples](https://workfile.io/examples) · [Privacy](https://workfile.io/privacy) · [Terms](https://workfile.io/terms) · [info@workfile.io](mailto:info@workfile.io)

MIT licensed.
