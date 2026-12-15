---
name: kalamos-setup
description: Connect Kalamos to this assistant and set up the two things every draft depends on, the user's Voice Profile and Story Bank. Use this whenever Kalamos tools are missing or a call fails for sign-in, scope or plan reasons, when the user asks how to connect Kalamos or LinkedIn, when their Voice Profile or Story Bank is empty, when they say drafts don't sound like them, or when they want to be interviewed for stories to post about.
---

# Set up Kalamos

Kalamos keeps two things about the user: how they write (the Voice Profile) and what they have actually done (the Story Bank). Every post, comment and reply is built from those two. Setup is getting connected and filling them in.

Work through the stages in order and stop at the first one that isn't done. Say where they are in one line before you start ("Kalamos is connected and your voice is set. Your Story Bank is empty, so let's start there.").

## Stage 1: Connect the server

You are connected if you can see Kalamos tools such as `get_voice_profile` and `linkedin_status`. If not, give the user the steps for their app and wait:

- **Server address:** `https://mcp.kalamos.so`
- **Claude (web, desktop, mobile):** Settings → Connectors → Add custom connector, paste the address, then sign in to Kalamos when asked.
- **Claude Code:** `claude mcp add --transport http kalamos https://mcp.kalamos.so`, then `/mcp` to sign in.
- **Cursor and other editors:** add a server named `kalamos` with the URL `https://mcp.kalamos.so` to the MCP settings.
- **ChatGPT:** add it as a custom connector with the same address. The current menu path is at https://kalamos.so/docs/mcp.

They need a Kalamos account (https://kalamos.so). Signing in happens in the browser; never ask for a password or a token in the chat.

If a tool answers that a scope is missing, name the scope it names and tell them to reconnect with it. If it says their plan doesn't cover something, pass that on as written.

## Stage 2: Connect LinkedIn

Call `linkedin_status`. If LinkedIn isn't connected, tell them to connect it in Kalamos (Settings). Drafting works without it; publishing, scheduling and reading their own posts do not. Say that once and move on if they'd rather do it later.

## Stage 3: The Voice Profile

Call `get_voice_profile`. If it already has rules, a "Known for" line and up to three topics, read the key points back in three or four lines and ask if anything is wrong. That is the whole stage. If it is filled but "Known for" is empty or there are more than three topics, fix only that: propose the line and the three topics from what is there, and save after they agree.

If it is empty or thin:

1. Load Kalamos's rules for this: `load_skill` with `linkedin-humanizer`, or if that tool doesn't exist, `read_reference` with skill `linkedin-humanizer` and path `SKILL.md`. Then read `sub-skills/voice-profile.md` the same way and follow it. It was written for a setup with local files: where it says to write a file, call `update_voice_profile` instead.
2. Get their real writing. Ask them to paste three to six LinkedIn posts or comments that sound like them: ones they wrote themselves, not ones a tool wrote for them. Links work too: read each with `fetch_post`. `get_linkedin_profile` adds their headline and About, which helps with who they are but is not enough on its own to hear how they write.
3. Work out how they write from those samples: sentence length, openers, punctuation, capitals, emoji, what they never say. Work out what they want to be known for (one line, under 160 characters, plain words) and their topics. Three topics at most: every post is filed under one, and more than three stops meaning anything.
4. Read it back to them in plain language and let them correct it. Then save with `update_voice_profile`, passing only the fields you are setting.

Build it only from their samples and their words. A voice you made up is worse than an empty profile, because every later draft will copy it.

## Stage 4: The Story Bank

Call `get_story_bank`. If it has stories, say how many and what they cover, and ask whether they want to add more.

To fill it, load `linkedin-interviewer` the same way (`load_skill`, or `read_reference` with path `SKILL.md`) and run the interview it describes:

- One question at a time. Follow up on what they say before moving on. Ask for the outcome of each story.
- A story is one moment told whole: what happened, what changed, the point, with its numbers, names and dates. Keep their wording where it is vivid.
- Read each story back in plain text before saving it, and fix it if they correct it. Then save with `add_story_items`. (Kalamos's own app has a read-back card for this; over MCP you do the read-back yourself.)
- Ask who they are free to name, who they must never name, and what is off limits. Save those with `update_story_bank`.
- Five or six good stories are enough to start. Stop when they are tired of it, and tell them they can come back.

Never add anything they didn't say. If you inferred it, ask.

## When it's done

Tell them, in three lines at most, what is set up and what they can ask for next: a post, comments for today, replies on a post, or a plan for the week.
