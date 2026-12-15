# Kalamos LinkedIn skills

Six agent skills that write LinkedIn posts, comments and replies **in your own voice**, from **your own stories**, through the [Kalamos](https://kalamos.so) MCP server. Nothing is sent to LinkedIn until you say yes.

They work in Claude Code, Claude, Cursor, Codex and any other agent that reads `SKILL.md` files and can connect to a remote MCP server.

## What you can ask for

| Say something like | Skill | What happens |
|---|---|---|
| "Write me something to post today" | `linkedin-post` | Picks a story from your Story Bank, agrees the opening with you, writes it in your voice, checks it, and saves it to your Kalamos drafts. Schedules or publishes only on your yes. |
| "What should I comment on today?" | `linkedin-comment` | Finds posts from the people you want to notice you, writes one specific comment for each, and sends the ones you approve. |
| "People commented on my post, help me answer" | `linkedin-replies` | Reads the whole thread, drops the noise, drafts a reply for each comment worth answering. |
| "How did last week go? Plan this week" | `linkedin-week` | Shows who noticed your posts, then plans which stories go out on which days. |
| "Turn this article into a LinkedIn post" | `linkedin-repurpose` | Rebuilds one idea from a link as a post. Keeps other people's facts attributed to them. |
| "Set up Kalamos" / "This doesn't sound like me" | `kalamos-setup` | Connects the server, then builds your Voice Profile and Story Bank from your real writing and a short interview. |

## Why these are different from a prompt

- **Your voice, from your posts.** Kalamos keeps a Voice Profile built from your real writing. Every draft is checked against it.
- **Your facts only.** Posts are built from your Story Bank: what you actually did, with your numbers and dates. The skills ask when a fact is missing. They do not make one up.
- **Checked before you see it.** Each draft goes through Kalamos's checks for AI tells and for lines that don't sound like you, and is fixed before it is saved.
- **You approve everything that leaves.** Publishing, scheduling and sending are two steps: a preview that changes nothing, then your yes.

## Install

You need a Kalamos account: https://kalamos.so

**Claude Code** (installs the skills and connects the server):

```
/plugin marketplace add REPO_OWNER/kalamos-linkedin-skills
/plugin install kalamos-linkedin@kalamos
```

Then run `/mcp` and sign in to Kalamos.

**Any other agent:**

1. Add the skills: `npx skills add REPO_OWNER/kalamos-linkedin-skills`
2. Connect the MCP server at `https://mcp.kalamos.so` (Streamable HTTP, sign-in with OAuth on first use).

| Client | How to connect the server |
|---|---|
| Claude (web, desktop, mobile) | Settings → Connectors → Add custom connector → paste `https://mcp.kalamos.so` |
| Claude Code | `claude mcp add --transport http kalamos https://mcp.kalamos.so` |
| Cursor | Add `{"mcpServers": {"kalamos": {"url": "https://mcp.kalamos.so"}}}` to your MCP settings |
| ChatGPT | Add it as a custom connector. Steps: https://kalamos.so/docs/mcp |

Then say "set up Kalamos" and the `kalamos-setup` skill takes it from there.

## How it works

The skills in this repository are the front door. They decide the order of work, what you are asked, and what you are shown. The writing rules themselves live on the Kalamos server and are loaded at run time, so they stay current without you updating anything.

```
you → skill (this repo) → Kalamos MCP server → your Voice Profile, Story Bank, drafts → LinkedIn, on your yes
```

The full tool list is at https://kalamos.so/docs/mcp.

## What Kalamos will not do

- It does not send connection requests or direct messages.
- It does not post, comment or reply without your approval of the exact text.
- It does not use LinkedIn's official API. It is independent and not affiliated with or endorsed by LinkedIn. How it connects and what that means for your account is explained at https://kalamos.so/linkedin-mcp.

## Price

Kalamos is a paid service with a free trial. Reading and editing your own drafts, Voice Profile and Story Bank does not need a plan. Current pricing: https://kalamos.so

## Licence

The skills are MIT licensed. The Kalamos server is hosted and closed source.
