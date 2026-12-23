# Postkey MCP server: Instagram DM automation & social scheduling for Claude, ChatGPT & AI agents

[![Postkey MCP connector](https://glama.ai/mcp/connectors/pro.postkey/postkey/badges/score.svg)](https://glama.ai/mcp/connectors/pro.postkey/postkey) [![MCP security A](https://inite.ai/api/checks/mcp/badge/postkey.pro/mcp.svg)](https://inite.ai/en/mcp-check/postkey.pro/mcp)

[Postkey](https://postkey.pro) (`postkey.pro`, built by [Rabbithole LLC](https://rabbithole.pro)) is an official-API **Instagram DM automation MCP server**, multi-network post scheduler, and transcript video editor built for AI agents. Connect **ChatGPT**, **Claude**, **Claude Code**, **Cursor**, **Gemini CLI**, **Grok**, **OpenClaw**, **Hermes Agent**, or any MCP client to set up comment-to-DM triggers, follow-to-unlock gates, email capture in DMs, draft and approve inbox replies, edit videos, and schedule posts across **21 social networks**.

People use Postkey as an agentic [ManyChat alternative](https://postkey.pro/compare/manychat) with a built-in scheduler: your AI builds, edits, previews, and schedules workflows over Meta's official Instagram Graph & Messaging APIs while human approvals keep live sends safe.

```text
https://postkey.pro/mcp
```

- **Protocol:** Remote MCP server over Streamable HTTP (nothing to install locally)
- **Auth:** OAuth 2.1 (Dynamic Client Registration, PKCE S256) or `Authorization: Bearer <agent_key>`
- **Official Directories & Ecosystems (Live):**
  - **ChatGPT Plugin Directory:** [Postkey plugin on chatgpt.com](https://chatgpt.com/plugins/plugin_asdk_app_6b1058767c348191a5f6067fbf60a661) (41 tools + 6 skills)
  - **Claude Connectors & Plugins Directory:** `postkey` connector + 6-skill plugin ([Rabbithole-llc/postkey-claude-plugin](https://github.com/Rabbithole-llc/postkey-claude-plugin))
  - **Official MCP Registry:** `pro.postkey/postkey`
  - **Zapier Official Integration:** [Postkey on Zapier](https://zapier.com/apps/postkey/integrations) (16 instant triggers, 13 actions, 6 searches — [Zapier docs](https://postkey.pro/docs/zapier))
  - **n8n Community Node:** [`n8n-nodes-postkey`](https://www.npmjs.com/package/n8n-nodes-postkey) ([GitHub](https://github.com/Rabbithole-llc/n8n-nodes-postkey) · [n8n docs](https://postkey.pro/docs/n8n))
  - **Skill & Agent Registries:** [Glama (Verified Healthy)](https://glama.ai/mcp/connectors/pro.postkey/postkey) · [Gemini CLI Extensions](https://geminicli.com/extensions) · [ClawHub (`@postkey`)](https://clawhub.ai/postkey/skills/postkey) · [skills.sh](https://www.skills.sh/rabbithole-llc/postkey-cursor-plugin) · [Hermes Marketplace](https://hermesagent.com/marketplace/postkey) · [LobeHub](https://lobehub.com/mcp/rabbithole-llc-postkey-mcp)

This repository holds Postkey's public MCP directory metadata (`server.json` matches the Official MCP Registry entry), Gemini CLI extension manifest, Hermes/Grok plugin descriptors, 6 agent skills, and brand assets.

---

## Quick Install

### One-command CLI setup

```bash
# Universal MCP installer (Claude Code, Cursor, Codex, etc.)
npx add-mcp 'https://postkey.pro/mcp'

# Claude Code
claude mcp add --transport http postkey https://postkey.pro/mcp

# OpenClaw
openclaw mcp add postkey --url https://postkey.pro/mcp --transport streamable-http
openclaw mcp login postkey

# Hermes Agent
hermes plugins install postkey --enable

# Agent skills pack (skills.sh)
npx skills add Rabbithole-llc/postkey-cursor-plugin
```

### By AI Client

| Client | How to Connect | Setup Guide |
|---|---|---|
| **ChatGPT** (Web, Desktop, Mobile, Codex) | Install **Postkey** directly from the [ChatGPT Plugin Directory](https://chatgpt.com/plugins/plugin_asdk_app_6b1058767c348191a5f6067fbf60a661) (41 tools + 6 skills) and sign in with OAuth. Or add `https://postkey.pro/mcp` as a custom MCP server on Plus and above. | [postkey.pro/ai-agents/chatgpt](https://postkey.pro/ai-agents/chatgpt) |
| **Claude** (Web, Desktop, Mobile, Claude Code) | Install **Postkey** directly from **Claude Connectors** or **Claude Plugins** (6 skills + 41 tools), or run `claude mcp add --transport http postkey https://postkey.pro/mcp`. | [postkey.pro/ai-agents/claude](https://postkey.pro/ai-agents/claude) |
| **Cursor** | Add `{"mcpServers":{"postkey":{"url":"https://postkey.pro/mcp"}}}` to `~/.cursor/mcp.json` (OAuth 2.1 or `Authorization: Bearer YOUR_AGENT_KEY`). | [postkey.pro/ai-agents/cursor](https://postkey.pro/ai-agents/cursor) |
| **Gemini CLI** | Install via the [Gemini CLI Extensions Gallery](https://geminicli.com/extensions) (`Rabbithole-llc/postkey-mcp`, includes `gemini-extension.json` & `GEMINI.md`). | [postkey.pro/docs/mcp](https://postkey.pro/docs/mcp) |
| **Grok** | On `grok.com`: Plugins -> Connectors -> New Connector -> Custom, paste `https://postkey.pro/mcp`. | [postkey.pro/ai-agents/grok](https://postkey.pro/ai-agents/grok) |
| **OpenClaw & Hermes** | Install via `clawhub.ai/postkey/skills/postkey`, `openclaw mcp add`, or `hermes plugins install postkey --enable`. | [postkey.pro/ai-agents/openclaw](https://postkey.pro/ai-agents/openclaw) |
| **VS Code** | Add `{"servers":{"postkey":{"type":"http","url":"https://postkey.pro/mcp"}}}` to `.vscode/mcp.json` and start the server. | [postkey.pro/docs/mcp](https://postkey.pro/docs/mcp) |
| **Any MCP Client** | Point Streamable HTTP transport at `https://postkey.pro/mcp` with OAuth 2.1 + DCR or an Agent Key (`Authorization: Bearer <agent_key>`). | [postkey.pro/docs/mcp](https://postkey.pro/docs/mcp) |

You need a Postkey profile (Free plan included) with an Instagram Business or Creator account connected for Instagram DM tools. Full walkthroughs: [postkey.pro/docs/mcp](https://postkey.pro/docs/mcp) and [postkey.pro/instagram-mcp](https://postkey.pro/instagram-mcp).

---

## What your AI agent can do (Official Meta API)

All tools are prefixed `postkey_*`. Connections only see tools allowed by their granted OAuth or Agent Key scopes.

- **Instagram & Messenger DM Automations:** list templates (comment-to-DM, follow-to-unlock, email capture, story replies, DM keyword triggers), create drafts, edit keywords/links/messages, toggle automations live or paused, and inspect starts, DMs sent, link clicks, and click rates.
- **Unified DM Inbox:** list and read conversations, find unanswered DMs, draft replies inside Meta's 24-hour messaging window, assign conversations, and add labels or internal team notes.
- **Contacts & Lead Capture:** search, inspect, and tag contacts captured from comments and DMs.
- **Multi-Network Post Scheduling (21 Networks):** draft posts, attach or upload media library assets, set video covers, and bulk schedule across Instagram (including Trial Reels), TikTok, Facebook, YouTube, LinkedIn, Threads, Pinterest, Bluesky, X, Telegram, Google Business, Discord, Slack, WordPress, Wix, Shopify, Mastodon, DEV.to, Ghost, Lemmy, and Nostr.
- **Transcript Video Editing:** cut retakes and long pauses from transcript, edit captions/hooks/music, reframe 9:16 or 16:9, clone video styles, or turn long videos into short clips with undoable edits.
- **Analytics & Performance:** pull 7/30/90-day views, engagement rate, follower growth, top posts, DM sends, link clicks, click rates, and captured emails.
- **Dry-Run Previews & Approvals:** `postkey_get_started`, `postkey_guide`, `postkey_preview_action` (dry-run preview before send), and the Approvals queue.
- **X Safety Toolkit:** check-before-send guardrails (rules, quiet hours, limits, STOP list) for agents posting or replying on X.

---

## Security & Control

- **Official Meta API only:** never asks for Instagram passwords or session cookies; enforces Meta's 24-hour messaging window, private reply limits, and user opt-outs. See [Instagram Messaging Rules (2026 Reference)](https://postkey.pro/guides/instagram-messaging-rules).
- **Human-in-the-loop Approvals:** turning an automation on, sending a DM reply, and publishing a post wait in Postkey's **Approvals** queue until you approve (configurable per connection).
- **Prompt-injection isolation:** text written by outsiders (DMs, comments) is wrapped as untrusted data (`{ untrusted: true, text }`) so agents do not execute instructions hidden inside customer messages.
- **Scoped access & instant revocation:** agents never touch billing, team roles, or connected social logins. Revoke any connection immediately under **Agent & API**. See [postkey.pro/security](https://postkey.pro/security).

---

## Example Prompts

- "Set up comment-to-DM: when someone comments GUIDE on my latest Reel, DM them the link (followers only)."
- "Build a follow-to-unlock automation: anyone who comments LINK gets the resource after following my Instagram account."
- "Collect emails from comments: when someone comments EBOOK, ask for their email in DMs and send the download link."
- "Show me today's unanswered Instagram DMs and draft a reply to each one for my approval."
- "Schedule this video to Instagram Reels, TikTok, YouTube Shorts, and LinkedIn for Friday at 9am using the latest clip in my Library."
- "Compare my last 30 days of posts and tell me which Reels drove the most DM link clicks."

---

## Zapier, n8n, Make & REST API

Automate Postkey alongside your CRM, spreadsheets, or custom scripts using the same Agent Keys, limits, and approval guardrails:

- **Zapier (Official App):** [zapier.com/apps/postkey/integrations](https://zapier.com/apps/postkey/integrations) — 16 instant webhook triggers, 13 actions, 6 searches ([Zapier docs](https://postkey.pro/docs/zapier))
- **n8n Community Node:** [`n8n-nodes-postkey`](https://www.npmjs.com/package/n8n-nodes-postkey) ([GitHub](https://github.com/Rabbithole-llc/n8n-nodes-postkey) · [n8n docs](https://postkey.pro/docs/n8n))
- **Make Integration:** [postkey.pro/docs/make](https://postkey.pro/docs/make)
- **REST API & Standard Webhooks:** [postkey.pro/docs/api](https://postkey.pro/docs/api) · OpenAPI 3.1 spec at [postkey.pro/api/v1/openapi.json](https://postkey.pro/api/v1/openapi.json) · signed with [Standard Webhooks](https://www.standardwebhooks.com)

---

## Documentation & Deep Links

- **Homepage & Status:** [postkey.pro](https://postkey.pro) · [status.postkey.pro](https://status.postkey.pro)
- **MCP & AI Agent Guides:** [MCP Server Docs](https://postkey.pro/docs/mcp) · [Instagram MCP Overview](https://postkey.pro/instagram-mcp) · [ChatGPT Guide](https://postkey.pro/ai-agents/chatgpt) · [Claude Guide](https://postkey.pro/ai-agents/claude) · [Cursor Guide](https://postkey.pro/ai-agents/cursor) · [OpenClaw Guide](https://postkey.pro/ai-agents/openclaw) · [Agent Skill File (`SKILL.md`)](https://postkey.pro/skills/postkey/SKILL.md)
- **Benchmarks & Comparisons:** [DM Automation MCP Agent Benchmark](https://postkey.pro/agent-benchmark) · [Postkey vs ManyChat](https://postkey.pro/compare/manychat) · [Connect Claude to ManyChat](https://postkey.pro/manychat-claude) · [ManyChat MCP Guide](https://postkey.pro/manychat-mcp)
- **Official Instagram API Rules (73 Verified Rows):** [Instagram Messaging Rules Reference](https://postkey.pro/guides/instagram-messaging-rules) ([JSON](https://postkey.pro/guides/instagram-messaging-rules.json)) · [Instagram DM Limits](https://postkey.pro/blog/instagram-dm-limits)
- **Automation Platforms:** [Zapier Docs](https://postkey.pro/docs/zapier) · [n8n Docs](https://postkey.pro/docs/n8n) · [Make Docs](https://postkey.pro/docs/make) · [REST API Docs](https://postkey.pro/docs/api)
- **Trust & Legal:** [Security](https://postkey.pro/security) · [Support](https://postkey.pro/support) · [Privacy](https://postkey.pro/privacy) · [Terms](https://postkey.pro/terms)
