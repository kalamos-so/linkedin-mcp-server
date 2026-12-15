---
name: linkedin-week
description: Review the user's last LinkedIn week and plan the next one through Kalamos. Shows who answered their posts and who came back, plans which stories go out on which days, and can write the week's drafts. Use this whenever the user asks how their LinkedIn went, who engaged with a post, what to post this week, for a content plan or calendar, or for a weekly LinkedIn routine, even if they only say "plan my week".
---

# Your LinkedIn week, with Kalamos

Two jobs that belong together: look at what last week's posts earned, then decide what goes out this week. The measure is whether the people the user wants to reach noticed them, not how many reactions a post collected.

Do only the half they asked for. "How did it go" is a review. "Plan my week" is a plan.

## Before you start

**1. Check that Kalamos is connected.** These steps use the Kalamos MCP tools (`get_review`, `get_plan`, `save_plan` and others; your client may show them with a prefix). If you don't have them, stop and tell the user in two lines: Kalamos isn't connected, and the `kalamos-setup` skill (or https://kalamos.so/docs/mcp) connects it in about a minute. Don't write the plan from general knowledge instead. Without their Voice Profile and Story Bank it would be generic, with invented details, which is what they installed this to avoid.

**2. Load Kalamos's craft rules for this job.** Try these in order and stop at the first that works:

1. `load_skill` with name `linkedin-content-planner`.
2. `read_reference` with skill `linkedin-content-planner` and path `SKILL.md`.
3. The MCP resource `kalamos://skills/linkedin-content-planner`.

You only need the craft rules for the plan, not for the review. For the plan, also read `../../references/hook-formulas.md` with `read_reference`: each planned post names its opening by code and name from that file.

That text was written for a setup with local files and scripts. Use its craft rules (structure, length, templates, what to avoid). Ignore its plumbing: anything about Publora, `lib.` calls, `APIFY_TOKEN`, cloning a repository, or its own approval card. The tools and the order of work are the ones in this file. Two things always win over it:

- **A Kalamos check beats the skill text.** When `humanizer_audit`, `save_draft` or `draft_engagements` refuses something the skill told you to do, the check is right. Fix what it names.
- **Their Voice Profile beats any template's style.** Templates set structure. How it reads (case, punctuation, sentence length, emoji) comes from the Voice Profile and their own recent posts.

**3. Three rules that never bend, and why.**

- **Only their facts.** Every number, name, date and event comes from the Story Bank, the Voice Profile or what they said in this conversation. A missing fact is a question to ask or a line to leave out, never a gap to fill. One invented figure under their name costs them more than a week of silence.
- **Nothing reaches LinkedIn without their yes.** The sending tools take `confirm`. Call with `confirm=false` first: it changes nothing and returns the exact text, target and time. Show that. Call again with `confirm=true` only after they say yes to it in this conversation. A no is final for that item.
- **Pass refusals on as they are.** When a tool says a plan doesn't cover something, LinkedIn isn't connected, or a scope is missing, tell the user in its words and stop that step. Don't try another route to the same thing.

## Review: how did it go?

1. Call `get_review`. Say which week it covers. It returns what went out, who in their circle answered each post, who asked to connect, which circle members came back, and how many posts stayed on their topics.
2. Say it plainly, people first:

```
Week of [date]: [n] posts.

Who noticed
- [Name], [who they are]: [what they did, on which post]

On your topics: [n of n], [what was off, if anything]
Worth doing next: [one or two concrete things, each tied to a person or a post above]
```

Rules for this summary:

- Report only what the review returns. It has no count of comments received, so don't state one.
- Never turn it into a score. Don't lead with reactions or reach; mention them only if the user asks.
- If it gives a weekly minimum and they were under it, say so once, plainly ("3 posts, one short of your 4").
- If the week was quiet, say so in one line without softening it.
- **An empty circle** (the review's `circle` is null or an empty list) means Kalamos has nobody to watch for, so "who noticed" will be thin. Say that, then call `list_circle` and name two or three of its suggestions (people who already engaged) as candidates. Add someone with `add_to_circle` only after the user names them.

3. **Who engaged with one post, in depth.** Only when they ask, and only for their own posts: `run_engager_analytics` with the post's `linkedin_url` from `list_posts`, then judge the people it returns and call `save_engager_report`. It is a paid read, so run it once. When you talk to the user, call these people "your circle" or "people you want to notice you".

## Plan: what goes out this week?

A plan is optional. Nobody has to plan to use Kalamos. Make one when they ask.

### 1. Read the ground

Call together: `get_voice_profile`, `get_story_bank`, `list_posts`, and `get_plan` with `week_of` set to today.

- `list_posts` shows what already went out or is scheduled this week. A plan for "three days" counts from what is left of the week; say what you assumed. Days already posted stay out of the plan's `days`; mention them in `notes`.
- It also hints at which stories they have used, by each post's topic line. It carries no story ids and no text, so when you can't tell whether a story was used, say so instead of guessing.
- Unpublished drafts are the cheapest plan days. If they have drafts sitting there, offer those first.
- If `get_plan` returns a plan whose `week_of` is this week, they already have one: show it and ask what to change. A plan from another week is history, not this week's plan.

### 2. Ask only what you can't read

How many days they want to post, and anything happening this week (a launch, an event, travel). Plan times are local clock times. `list_posts` gives times in UTC and nothing tells you their time zone, so use the time they gave you if they gave one, else the times in an earlier plan if `get_plan` returned one, else ask once what time they like to post. If the loaded skill wants more inputs than that (theme, plan type, pillar mix), choose sensible defaults and say what you chose; don't run an interview. `plan_type` is `general` unless they ask for a founder plan.

### 3. Build the week

One story per posting day, from stories they haven't posted on. The planner's rules about mixing goals and formats are written for a four or five day week; with fewer days, keep one story per day and vary what you can.

- A story marked as missing something can be planned: put the question in the day's `needs_fact`, leave its first line empty, and tell the user which fact it waits on.
- **People to comment on** are real only when `search_posts` returned them: `kind: "person"` with the author's `profile_url` copied exactly. Two searches at most, plain words, and no `author_keywords` on the first one, because several keywords together often return nothing. When the searches find nobody useful, plan a kind of person instead: `kind: "group"` with `who`, `author_keywords` and `topic`. Never write a person's name the search didn't return.

### 4. Save it

Call `save_plan` with the week inside a `plan` object. The fields that trip people up:

- `week_of` is the Monday of the week.
- Each day's `topic` is one of their Voice Profile topics copied exactly, or `"off"`.
- Each day's `formula` is code and name, for example `F4 Time-Anchor Confession`.
- `pillar_mix` is required: the planner's content categories for the days you planned (the loaded skill names them), each with a `share` in percent, adding up to 100.
- Each day also has its own `pillar`: one of the same category names you used in `pillar_mix`.
- A person in `comment_targets` carries what the search returned for them: `who`, `profile_url`, `headline`, and `last_post` with its `url`.
- `comment_count_target` is how many comments to aim for that day. Use 3 unless they ask for more; the loaded skill's higher numbers are for people who do this full time.

`save_plan` returns the rendered plan and rule checks. Fix every `fix` finding and save again with the same `plan_id`.

### 5. Show it

Show a short table of your own: day, time, story, how the post opens (in plain words), and who to comment on. Don't paste the plan as `save_plan` renders it, because that carries formula codes and names, which are internal. Under the table, three short lines: which Story Bank entries it uses, which days wait on a fact from them, and what you assumed (days counted, times).

## Write the week's drafts

When they want the posts written too, call `get_plan` with the `plan_id` you saved and write each posting day with the `linkedin-post` skill. The plan already fixed each day's opening, so skip agreeing the opening and write to that one. Save each with `save_draft`, passing `plan_id` and `plan_day`. Show all of them, then schedule only the ones they approve, each through `schedule_post` with `confirm=false` first.

A day that waits on a fact stays unwritten until they give it, or swap it for another story and say so.
