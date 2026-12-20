# Sitehound MCP server

[Sitehound](https://sitehound.app) finds clients for web designers, developers and agencies. Name a trade and a town
("plumbers in Austin, TX") and it finds the local businesses whose website is missing, broken, not mobile-friendly, not
secure, out of date, or not usable by AI agents, with the proof for each and their contact details.

Its remote MCP server brings that into Claude, ChatGPT and any other MCP client, so you can ask things like "find me web
design clients", "which dentists near me have a bad website?" or "is example.com broken on phones?", read the leads with
the reason for each, check a single website, and keep track of who you've called.

This repository holds the server's public documentation and its [MCP Registry](https://registry.modelcontextprotocol.io)
entry (`server.json`). The server itself is hosted by Sitehound; there is nothing to install or run.

| | |
|---|---|
| Server URL | `https://sitehound.app/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with dynamic client registration and PKCE; an email link or Google |
| Tools | 7: see [TOOLS.md](TOOLS.md) |
| Registry name | `app.sitehound/sitehound` |

## Connect

**Claude (claude.ai, Desktop, mobile):** Settings → Connectors → Add custom connector, and enter `https://sitehound.app/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http sitehound https://sitehound.app/mcp
```

**ChatGPT:** turn on developer mode, then add a custom MCP server with `https://sitehound.app/mcp` as its URL and OAuth
as the authentication.

**Any other MCP client:** point it at `https://sitehound.app/mcp` over Streamable HTTP. The client discovers the OAuth
endpoints from the server (RFC 9728 protected resource metadata, RFC 8414 authorization server metadata) and registers
itself (RFC 7591). Sign-in returns only to Claude (claude.ai, claude.com), ChatGPT (chatgpt.com) and apps on your own
computer (localhost); write to support@sitehound.app if your client needs another address.

## Signing in

The tool list and one `check_website` a day (per network) work without an account. Everything else needs a Sitehound
account, so the client asks you to sign in when you connect or when you first use one of those tools.

- Sign in with Google, or with a link Sitehound emails you. A new account is made as you sign in, with 3 free
  searches.
- Sitehound's page says which assistant you're connecting and what it may do before you allow it. You can disconnect
  it at any time on the Plan page at sitehound.app.

## What it can do

- **Find leads:** name a trade and a town ("plumbers in Austin, TX"). Sitehound finds every such business and checks
  its website: none listed, doesn't load, not built for phones, not secure, untouched for years, or no prices and no
  online booking, so AI agents can't use it. Results arrive within minutes.
- **Read the leads:** best first, each with the reason, what was seen (quoted from the site where there is something to
  quote), whether the business is busy on Google, and its contact details.
- **Check one website:** does it load, work on phones, look current, state prices, take bookings.
- **Track outreach:** mark leads as called, replied, won or not interested, with a note and a follow-up date. They're
  kept in your Sitehound account and shown on the website too.

Example prompts:

- "Find plumbers in Austin, TX whose website is broken."
- "Which of the dentists from my last search are busy on Google but have no website?"
- "Is bluedragonplumbing.com any good on a phone?"
- "Mark Blue Dragon Plumbing as called: left a voicemail, follow up next Tuesday."

## What the tools can change

Most tools only read. Two change something, and their annotations say so, so your client can ask you first:

- `start_search` starts a search, which uses one search from your Sitehound plan.
- `mark_lead` sets a lead's status, follow-up date and note. A new note replaces the old one (`destructiveHint: true`).

No tool emails anyone, buys anything or changes your plan.

## Privacy and support

- Privacy policy: https://sitehound.app/privacy · Terms: https://sitehound.app/terms
- How it works: https://sitehound.app/how-it-works
- Support: support@sitehound.app
