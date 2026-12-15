---
name: linkedin-post
description: Write, edit, schedule or publish a LinkedIn post in the user's own voice through Kalamos, from a rough note, something that happened, a topic, or nothing at all. Use this whenever the user wants a LinkedIn post, "something to post today", a draft about a launch, a lesson or a customer story, a rewrite of a LinkedIn draft that sounds like AI, or an image or carousel for a post, even when they don't mention Kalamos.
---

# LinkedIn post, with Kalamos

Turn what the user actually did or thinks into a LinkedIn post that sounds like them, saved to their Kalamos desk, and published only when they say so.

## Before you start

**1. Check that Kalamos is connected.** These steps use the Kalamos MCP tools (`get_voice_profile`, `get_story_bank`, `save_draft` and others; your client may show them with a prefix). If you don't have them, stop and tell the user in two lines: Kalamos isn't connected, and the `kalamos-setup` skill (or https://kalamos.so/docs/mcp) connects it in about a minute. Don't write the post from general knowledge instead. Without their Voice Profile and Story Bank it would be generic, with invented details, which is what they installed this to avoid.

**2. Load Kalamos's craft rules for this job.** Try these in order and stop at the first that works:

1. `load_skill` with name `linkedin-post-writer`.
2. `read_reference` with skill `linkedin-post-writer` and path `SKILL.md`.
3. The MCP resource `kalamos://skills/linkedin-post-writer`.

Then read `../../references/hook-formulas.md` with `read_reference` (same skill name). You need it: the opening you choose is saved by its code and name from that file.

That text was written for a setup with local files and scripts. Use its craft rules (structure, length, templates, what to avoid). Ignore its plumbing: anything about Publora, `lib.` calls, `APIFY_TOKEN`, cloning a repository, or its own approval card. The tools and the order of work are the ones in this file. Two things always win over it:

- **A Kalamos check beats the skill text.** When `humanizer_audit`, `save_draft` or `draft_engagements` refuses something the skill told you to do, the check is right. Fix what it names.
- **Their Voice Profile beats any template's style.** Templates set structure. How it reads (case, punctuation, sentence length, emoji) comes from the Voice Profile and their own recent posts.

**3. Three rules that never bend, and why.**

- **Only their facts.** Every number, name, date and event comes from the Story Bank, the Voice Profile or what they said in this conversation. A missing fact is a question to ask or a line to leave out, never a gap to fill. One invented figure under their name costs them more than a week of silence.
- **Nothing reaches LinkedIn without their yes.** The sending tools take `confirm`. Call with `confirm=false` first: it changes nothing and returns the exact text, target and time. Show that. Call again with `confirm=true` only after they say yes to it in this conversation. A no is final for that item.
- **Pass refusals on as they are.** When a tool says a plan doesn't cover something, LinkedIn isn't connected, or a scope is missing, tell the user in its words and stop that step. Don't try another route to the same thing.

## Steps

### 1. Read who they are and what is already out

Call these together: `get_voice_profile`, `get_story_bank`, and `list_posts`.

- From the Voice Profile: how they write, their topics, and the "Known for" line if it is filled. An empty "Known for" is fine; work from the topics.
- From `list_posts`: what they have drafted or published recently. Use it to avoid a story they already have a draft or post on, and to notice if something went out today (then say so and suggest scheduling this one for another day).
- Read one or two of their latest published posts with `get_post`. The Voice Profile can be older than their habits. If their recent posts are all lowercase or open a certain way, that is how this one is written.

If the Voice Profile is empty, say so in one line and offer `kalamos-setup` first, because a post written without it won't sound like them. If they want the post anyway, write it plainly and say what you had to guess.

### 2. Find the material

- **They gave a note or a story.** Match it to a Story Bank entry if one exists and use that entry's facts. A post needs three things: what happened, what changed, and the point. If one is missing, ask for it. One question at a time, two at most for the whole post.
- **They gave only a topic.** Look in the Story Bank for a story, position or number on it. Offer two or three in one line each and let them pick. If the bank has nothing on it, ask what happened.
- **They gave nothing ("write me something for today").** Call `get_plan` with `week_of` set to today's date. Use today's entry only if the plan's `week_of` is this week; a plan from another week is not today's plan. No plan is normal: offer two or three Story Bank stories they haven't posted on, one line each. Don't tell them to make a plan.

A Story Bank entry marked as missing something is still usable if the post doesn't need the missing part. If it does, ask.

Something they tell you here that isn't in the Story Bank is worth keeping. After the post is saved, offer to add it with `add_story_items`, in their words.

### 3. Agree the opening

Decide what the post is for: `comments`, `reposts`, `likes` or `saves`. If they didn't say, pick from the material (a contested opinion earns comments, a how-to earns saves) and tell them in the final summary.

Call `suggest_formulas` with that `goal` and two or three openings from the formulas file that fit this material, each with a one-line `fit`, then wait for their pick. Describe every opening by what it does ("Lead with an exact money figure"). The codes (F7) and formula names are internal; never show them. Skip this step when they already said how to open, or told you to write it without asking ("write it", "just draft it", "you pick"), and choose the best fit yourself. When no formula fits well, take the closest one and write to its structure; a plain announcement or a short update needs none, and is saved with `no_formula`. An announcement that also argues a point is a post with a point: give it a formula.

### 4. Write, then check

Write the post to the chosen formula's structure, in their voice. `save_draft` checks the post against its formula from the first line to the last, and refuses one that only borrows the opening. So choose the formula before you write, and write to its beats in order, in their words. If following a formula would force a line they would never write, pick a different formula, or for a post that honestly fits none, save with `no_formula` and the reason.

Two more things the checks enforce, so save yourself a round:

- **End on their point, not on a question to the reader.** The audit blocks a closing question even where the loaded skill recommends one.
- **Short is fine.** If the facts make a 600-character post, write a 600-character post. Padding a thin story with general reasoning to reach a length target reads as filler.

Run `humanizer_audit` on the text with `kind` `post`. Fix every `block` finding and every `voice_gaps` item and run it again until both are clear. An audit that passes with only lesser findings is a pass. For those lesser findings, fix them unless one of these is true: the fix would remove one of their own habits (lowercase, emoji, casual spelling); the finding is plainly wrong for this text; or it asks for something the facts don't hold, such as more length or a number they don't have. Leave those and move on. An AI tell is never a habit.

The loaded skill has optional modes and extra steps (founder angles, its own approval card). Use them only if the user asks for them.

### 5. Save it and show it

Asking for a post is asking for a draft, and a draft publishes nothing, so save it and let them react to the real thing on their desk. Call `save_draft` with:

- `text`: the post exactly as it should appear on LinkedIn
- `topic`: one line on what it is about
- `skill`: `linkedin-post-writer`
- `formula`: code and name, for example `F7 Odd-Precision Money Ledger`. For an announcement or short update that truly needs none, pass `no_formula` with the reason instead. For the user's own text saved untouched, pass `as_written: true`.
- `goal` and `pillar`
- `story_ids`: the ids of the Story Bank stories it is built on, as `get_story_bank` shows them. Leave it out when the material came from this conversation.
- `first_comment`: any link. Links never go in the post itself.

The `pillar` is one of their topics from the Voice Profile, copied exactly as it is written there, or `"off"` for news, an announcement or a one-off. When the profile gives the topics on one line, each part between semicolons is one topic. Kalamos counts only the first three; if the post fits none of those, use `"off"`. Don't shorten or reword a topic. A save that succeeds with a note that the post is off their topics is still saved: pass the note on in one line only if the post was meant to build what they are known for.

If `save_draft` refuses, it says why. Fix exactly that and save again.

Then show the user:

```
[the post, in full, exactly as saved]

Saved to your Kalamos drafts.
Opening: [what the opening does, in plain words]
Built on: [the story or fact it uses]
[Up to two lines, only for things that need their decision]
```

No commentary on how good it is. For the decision lines, in this order of importance: a post already went out today, so when should this one go; a fact the post is waiting on; an offer to save new material to the Story Bank. Offer an image only when they ask what else could go with it, or when the post is built on a number or a list.

### 6. Changes

Every change goes through `update_post` with the full new text, then show the new version. A change that adds a fact needs the fact from them.

### 7. Throwing a draft away

When they don't want a draft, call `delete_post` with its `post_id` and `confirm=false`, show the post it returns, and delete with `confirm=true` only after their yes. It works on drafts; a scheduled post is unscheduled first with `unschedule_post`, and a published post can't be deleted from here.

### 8. Image, only when it helps

Offer one image when the post has something to show: a number, a before and after, a list, one strong line. Read `kalamos/cards.md` with `read_reference` first, then call `render_card`. Anything with words or numbers on it is a card; `generate_image` is only for a scene with no words. Show the image and get a yes before attaching it with `update_post`.

### 9. Publish or schedule

Only when they ask. Call `linkedin_status` first. If LinkedIn isn't connected, say once: "Connect LinkedIn in Kalamos to publish from here. The draft is saved." Otherwise call `schedule_post` or `publish_post` with `confirm=false`, show the preview it returns, and wait. On yes, call again with `confirm=true` and report when it goes out.

## When things go wrong

- **The note has no real event in it** ("write about leadership"). Don't write an opinion piece from nothing. Ask what happened that made them think of it.
- **They ask for a number you don't have.** Ask for it. If they don't know it, write the post without it.
- **They turned a topic or story down before.** Don't offer it again in this conversation.
- **They paste a draft and say it sounds like AI.** Load `linkedin-humanizer` the same way, run `humanizer_audit`, and fix what it finds while keeping every fact and their habits. Save with `update_post` if it is already in Kalamos.
