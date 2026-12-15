<p align="center"><a href="https://kalamos.so/linkedin-mcp"><img src=".github/cover.png" alt="Kalamos: a LinkedIn MCP server for Claude, ChatGPT, Claude Code and Cursor that writes posts in your own voice and waits for your yes" width="100%"></a></p>

# LinkedIn MCP Server and Claude Skills

[![Claude](https://img.shields.io/badge/Claude-connector-141413?style=flat-square)](#claude-web-desktop-mobile-the-linkedin-connector-for-claude)
[![Claude Code](https://img.shields.io/badge/Claude_Code-plugin-141413?style=flat-square)](#claude-code)
[![ChatGPT](https://img.shields.io/badge/ChatGPT-connector-141413?style=flat-square)](#chatgpt)
[![Cursor and Codex](https://img.shields.io/badge/Cursor_%C2%B7_Codex-MCP-141413?style=flat-square)](#cursor-codex-and-other-mcp-clients)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-so.kalamos%2Flinkedin-10756a?style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers?search=so.kalamos)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-10756a?style=flat-square)](LICENSE)

A LinkedIn MCP server for Claude, ChatGPT, Cursor and Codex, with six agent skills that write LinkedIn posts, comments and replies **in your own voice**, from **your own stories**. Nothing is posted to LinkedIn until you approve the exact text.

It runs on [Kalamos](https://kalamos.so/linkedin-mcp)'s hosted MCP server. There is nothing to host and no API key to manage: you add one address and sign in.

```
https://mcp.kalamos.so
```

```
You:    write me something to post on linkedin today
Claude: You have no plan for today, so here are three stories from your Story Bank
        you haven't posted on. Which one?
You:    the second
Claude: [the post, in your voice]
        Saved to your Kalamos drafts.
        Opening: leads with the exact number before anything else.
        Built on: your story about the first enterprise deal.
You:    schedule it for tomorrow 9am
Claude: Here is exactly what will go out, and when. Confirm?
```

## Contents

- [What is a LinkedIn MCP server?](#what-is-a-linkedin-mcp-server)
- [What you can ask for](#what-you-can-ask-for)
- [Install](#install)
- [How this one differs from other LinkedIn MCP servers](#how-this-one-differs-from-other-linkedin-mcp-servers)
- [The skills](#the-skills)
- [Questions](#questions)

## What is a LinkedIn MCP server?

MCP (Model Context Protocol) is the open standard that lets an AI assistant use another product's tools. A LinkedIn MCP server gives an assistant such as Claude or ChatGPT tools for LinkedIn, so you can ask for a post, a comment or a reply in the chat and have it drafted, saved and, with your approval, published.

This one is a writing desk. It has about 50 tools for drafting, checking, planning and reviewing (a few more if you run a team), and 4 of them can reach LinkedIn. Publishing, scheduling and sending a comment each show you the exact text and wait for your yes. The fourth pulls a scheduled post back.

## What you can ask for

| Say something like | Skill | What happens |
|---|---|---|
| "Write me something to post today" | `linkedin-post` | Picks a story from your Story Bank, agrees the opening with you, writes it in your voice, checks it, and saves it to your drafts. Schedules or publishes only on your yes. |
| "What should I comment on today?" | `linkedin-comment` | Finds posts from the people you want to notice you, writes one specific comment for each, and sends the ones you approve. |
| "People commented on my post, help me answer" | `linkedin-replies` | Reads the whole thread, drops the noise, and drafts a reply for each comment worth answering. |
| "How did last week go? Plan this week" | `linkedin-week` | Shows who noticed your posts, then plans which stories go out on which days. |
| "Turn this article into a LinkedIn post" | `linkedin-repurpose` | Rebuilds one idea from a link as a post. Other people's facts stay attributed to them. |
| "Set up Kalamos" / "This doesn't sound like me" | `kalamos-setup` | Connects the server, then builds your Voice Profile and Story Bank from your real writing and a short interview. |

## Install

You need a Kalamos account: https://kalamos.so

### Claude Code

Installs the skills and connects the LinkedIn MCP server in one step:

```
/plugin marketplace add kalamos-so/linkedin-mcp-server
/plugin install kalamos-linkedin@kalamos
```

Then run `/mcp` and sign in to Kalamos.

### Claude (web, desktop, mobile): the LinkedIn connector for Claude

Settings → Connectors → Add custom connector, paste `https://mcp.kalamos.so`, and sign in to Kalamos when asked.

### ChatGPT

Add it as a custom connector with the same address. The current menu path is at https://kalamos.so/docs/mcp.

### Cursor, Codex and other MCP clients

Add the server to your MCP settings:

```json
{ "mcpServers": { "kalamos": { "url": "https://mcp.kalamos.so" } } }
```

and the skills with:

```
npx skills add kalamos-so/linkedin-mcp-server
```

The server speaks Streamable HTTP and signs you in with OAuth on first use. Then say "set up Kalamos" and the `kalamos-setup` skill takes it from there.

## How this one differs from other LinkedIn MCP servers

LinkedIn MCP servers fall into a few kinds. Pick by the job.

| Kind | What it is for | This server |
|---|---|---|
| Scrapers and data APIs | Reading other people's profiles, companies and jobs in bulk | No |
| Outreach tools | Connection requests and direct messages at volume | No. It has no tool for either |
| Publishing tools | Pushing a post you already wrote to LinkedIn | Yes, with approval |
| Writing desks | Deciding what to say, in your voice, from your own material, then publishing | **Yes. This is what it is built for** |

What that means in practice:

- **Your voice, from your posts.** Kalamos keeps a Voice Profile built from your real writing. Every draft is checked against it.
- **Your facts only.** Posts are built from your Story Bank: what you actually did, with your numbers and dates. The skills ask when a fact is missing. They do not make one up.
- **Checked before you see it.** Each draft goes through checks for AI tells and for lines that don't sound like you, and is fixed before it is saved.
- **You approve everything that leaves.** Publishing, scheduling and sending are two steps: a preview that changes nothing, then your yes.

## The skills

The skills in this repository are the front door. They decide the order of work, what you are asked, and what you are shown. The writing rules live on the Kalamos server and are loaded at run time, so they stay current without you updating anything.

```
you → skill (this repo) → Kalamos MCP server → your Voice Profile, Story Bank and drafts → LinkedIn, on your yes
```

Each skill is one `SKILL.md` file under [`skills/`](skills/), in the Agent Skills format that Claude Code, Claude, Cursor and Codex read. The full tool list for the server is at https://kalamos.so/docs/mcp.

## Questions

### Is there an official LinkedIn MCP server?

Not for writing and publishing posts, as far as we know (checked December 2026). The LinkedIn MCP servers you find for that, this one included, are built by other companies. Kalamos is independent and not affiliated with or endorsed by LinkedIn.

### Is there a LinkedIn connector for Claude?

Yes. Any remote MCP server can be added to Claude as a custom connector. For this one: Settings → Connectors → Add custom connector → `https://mcp.kalamos.so`.

### Can ChatGPT post to LinkedIn?

Yes, through a connector like this one. ChatGPT drafts in your voice using the Kalamos tools, and the post goes out after you approve the preview.

### Will it put my LinkedIn account at risk?

Kalamos does not use LinkedIn's official API. It reaches your account through a third-party connector, and only when you approve an action: it publishes posts you approved at times you chose, and sends comments and replies you approved. It never sends connection requests or direct messages. Nobody outside LinkedIn can promise how LinkedIn treats an account, so we don't. The full explanation is at https://kalamos.so/linkedin-mcp.

### What does it not do?

- No connection requests and no direct messages. There is no tool for either.
- No posting, commenting or replying without your approval of the exact text.
- No scraping of profiles in bulk.

### What does it cost?

One plan: $39 a month after a 7-day trial. Reading and editing your own drafts, Voice Profile and Story Bank does not need a plan. Current pricing is at https://kalamos.so.

### Do I need to use the skills?

No. The server works on its own in any MCP client. The skills make an assistant follow the right steps in the right order, which matters most in clients that don't show a server's own instructions to the model.

## Licence

The skills are MIT licensed. The Kalamos server is hosted and closed source, with its own [terms](https://kalamos.so/terms).
