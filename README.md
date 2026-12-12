# Postkey MCP server: Instagram DM automation & social scheduling for AI agents

[![Postkey MCP connector](https://glama.ai/mcp/connectors/pro.postkey/postkey/badges/score.svg)](https://glama.ai/mcp/connectors/pro.postkey/postkey)

[Postkey](https://postkey.pro) (`postkey.pro`, built by [Rabbithole LLC](https://rabbithole.pro)) is agentic Instagram DM automation, multi-network post scheduling, and video editing over the official Instagram API. Connect your AI agent (**Claude**, **ChatGPT**, **Cursor**, **Grok Bot**, **OpenClaw**, **Hermes Agent**, or any MCP client) to build comment-to-DM automations, gate links behind a follow (follow to unlock), collect emails, draft and approve DM replies, edit videos, and schedule posts across 21 social networks.

People use Postkey as an agentic ManyChat alternative with a built-in post scheduler: the AI agent builds, edits, previews, and triggers workflows itself while human approvals keep live sends safe.

```
https://postkey.pro/mcp
```

Remote MCP server, Streamable HTTP, OAuth 2.1 sign-in (dynamic client registration, PKCE S256). Nothing to install. Live in the **Official MCP Registry** (`pro.postkey/postkey`), **Claude Connectors & Plugins Directory**, and **Glama** (Verified Healthy).

This repository holds the public directory metadata (`server.json` matches the Official MCP Registry entry) and brand assets.

## Connect

You need a Postkey profile (Free plan included) with an Instagram professional account connected for DM tools. Most assistants send you to Postkey's OAuth consent screen to pick a profile and scopes; Cursor and scripts can also use an Agent Key made under **Agent & API**.

| Client | Setup |
|---|---|
| **Claude** (web, desktop, mobile, Claude Code) | Install **Postkey** directly from the **Claude Connectors Directory** or **Claude Plugins Directory** ([Rabbithole-llc/postkey-claude-plugin](https://github.com/Rabbithole-llc/postkey-claude-plugin)), or add `https://postkey.pro/mcp` as a custom connector. Guide: [postkey.pro/ai-agents/claude](https://postkey.pro/ai-agents/claude). |
| **ChatGPT** (Plus and above; Codex too) | Open [chatgpt.com/plugins](https://chatgpt.com/plugins), press the plus button, choose "Add custom MCP server", and paste `https://postkey.pro/mcp`. Guide: [postkey.pro/ai-agents/chatgpt](https://postkey.pro/ai-agents/chatgpt). |
| **Cursor** | Make an Agent Key in Postkey (**Agent & API**), then add to `~/.cursor/mcp.json`: `{"mcpServers":{"postkey":{"url":"https://postkey.pro/mcp","headers":{"Authorization":"Bearer YOUR_AGENT_KEY"}}}}`. Guide: [postkey.pro/ai-agents/cursor](https://postkey.pro/ai-agents/cursor). |
| **Grok Bot** | On grok.com: Plugins -> Connectors -> New Connector -> Custom; paste `https://postkey.pro/mcp` under Server URL. |
| **OpenClaw** | `openclaw mcp add postkey --url https://postkey.pro/mcp --transport streamable-http`, then `openclaw mcp login postkey`. Guide: [postkey.pro/ai-agents/openclaw](https://postkey.pro/ai-agents/openclaw). |
| **Hermes Agent** | `hermes mcp add postkey --url https://postkey.pro/mcp --auth oauth` |
| **VS Code** | `.vscode/mcp.json`: `{"servers":{"postkey":{"type":"http","url":"https://postkey.pro/mcp"}}}`, then start the server. |
| **Any other MCP client** | Point it at `https://postkey.pro/mcp` (OAuth 2.1 + DCR, or `Authorization: Bearer <agent_key>`). |

Full steps and screenshots: [postkey.pro/docs/mcp](https://postkey.pro/docs/mcp).

## What your agent can do

All tools are prefixed `postkey_*`. A connection only sees the tools its granted OAuth or Agent Key scopes allow.

- **Instagram & Messenger DM automations:** list templates (comment to link, follow to unlock, collect emails, story replies, DM keyword replies), create drafts, edit keywords/links/messages, turn automations on or pause them, and check starts, DMs sent, link clicks, and sequences.
- **DM inbox:** list and read conversations, find unanswered DMs, draft replies, assign conversations, add labels and internal team notes.
- **Contacts:** search, inspect, and tag contacts.
- **Multi-network post scheduling:** draft posts, attach or upload media library assets, set video covers, bulk schedule or unschedule across 21 social networks (Instagram, TikTok, Facebook, YouTube, LinkedIn, Threads, Pinterest, Bluesky, X, Telegram, Google Business, and more).
- **Video editing:** cut retakes and long pauses from transcript, edit captions/hooks/music, reframe 9:16 or 16:9, clone video styles, or turn long videos into short clips with undoable edits.
- **Analytics & results:** pull 7/30/90-day views, engagement rate, follower growth, top posts, DM sends, link clicks, click rates, and captured emails.
- **Start and safety:** `postkey_get_started`, `postkey_guide`, `postkey_preview_action` (dry-run preview before send), and the Approvals queue.
- **X safety toolkit:** check-before-send guardrails (rules, quiet hours, limits, STOP list) for agents running on X.

## You stay in control

- **Human-in-the-loop Approvals:** turning an automation on, sending a DM reply, and publishing a post wait in Postkey's **Approvals** until you press Approve (configurable per connection).
- **Prompt-injection isolation:** text written by outsiders (DMs, comments) is returned wrapped as untrusted data (`{ untrusted: true, text }`) so agents do not execute instructions hidden inside customer messages.
- **Scoped access:** agents never see passwords and cannot touch billing, team roles, or connected social accounts. Revoke any connection immediately under **Agent & API**.

## Example prompts

- "Set up comment-to-DM: when someone comments GUIDE, DM them the link, followers only."
- "Make a follow-to-unlock automation: people who comment LINK get the link once they follow me."
- "Collect emails from comments: when someone comments EBOOK, ask for their email, then send the download link."
- "Show me today's unanswered Instagram DMs and draft a reply to each one for me to approve."
- "Schedule this post to Instagram, TikTok, and LinkedIn for Friday at 9am using the latest clip in my Library."
- "How did my accounts do over the last 30 days, and which posts drove the most DMs?"

## REST API, webhooks & n8n

Scripts, n8n, Make, and Zapier can also use Postkey's REST API ([postkey.pro/docs/api](https://postkey.pro/docs/api), OpenAPI 3.1 at [postkey.pro/api/v1/openapi.json](https://postkey.pro/api/v1/openapi.json)) with the same Agent Keys, limits, and approval rules. Webhooks are signed with [Standard Webhooks](https://www.standardwebhooks.com).

- **n8n community node:** [`n8n-nodes-postkey`](https://www.npmjs.com/package/n8n-nodes-postkey) ([GitHub](https://github.com/Rabbithole-llc/n8n-nodes-postkey) · [n8n setup docs](https://postkey.pro/docs/n8n))

## Links

- Website: [postkey.pro](https://postkey.pro) · Status: [status.postkey.pro](https://status.postkey.pro)
- MCP docs: [postkey.pro/docs/mcp](https://postkey.pro/docs/mcp) · Instagram MCP overview: [postkey.pro/instagram-mcp](https://postkey.pro/instagram-mcp)
- Claude plugin & guide: [postkey.pro/ai-agents/claude](https://postkey.pro/ai-agents/claude) · [Rabbithole-llc/postkey-claude-plugin](https://github.com/Rabbithole-llc/postkey-claude-plugin)
- ManyChat vs Postkey & Claude+ManyChat: [postkey.pro/compare/manychat](https://postkey.pro/compare/manychat) · [postkey.pro/manychat-claude](https://postkey.pro/manychat-claude) · [postkey.pro/agent-benchmark](https://postkey.pro/agent-benchmark)
- Instagram messaging rules reference: [postkey.pro/guides/instagram-messaging-rules](https://postkey.pro/guides/instagram-messaging-rules)
- REST API docs: [postkey.pro/docs/api](https://postkey.pro/docs/api) · n8n docs: [postkey.pro/docs/n8n](https://postkey.pro/docs/n8n)
- Agent skill file: [postkey.pro/skills/postkey/SKILL.md](https://postkey.pro/skills/postkey/SKILL.md)
- Support: [postkey.pro/support](https://postkey.pro/support) · Security: [postkey.pro/security](https://postkey.pro/security) · Privacy: [postkey.pro/privacy](https://postkey.pro/privacy) · Terms: [postkey.pro/terms](https://postkey.pro/terms)
