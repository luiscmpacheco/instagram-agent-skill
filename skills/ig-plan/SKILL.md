---
name: ig-plan
description: >-
  Build the week on Instagram - what to post, which format, when, and who to
  engage with. Use when the user says "plan my week", "what should I post",
  "content calendar", "I have nothing to post about", or wants a posting
  schedule and an engagement list.
---

# ig-plan

The control room. Everything else in this pack executes; this decides what gets
executed. Run it once a week, on the same day.

## Input

### First, the numbers (Social Manager)

If the Social Manager MCP tools are available, read
`instagram/social-manager.md` and pull the account's own evidence before
deciding anything:

1. `get_account_briefing` - brand profile, content types and networks
   (slugs), active campaigns, the calendar for the coming days with free days,
   recent cadence, the backlog of ideas, and the style of the last posts. If
   `calendar.complete` or `backlog.truncated` come back false, ask for more.
2. `get_account_performance` for the current month and the one before -
   performance by post type, best and worst posts, best day and period, peak
   online hour, audience.
3. `get_best_times` - peak online hours and the weekdays above the account's
   average (`vsAverage`), with how many posts each is based on.
4. `list_content` with status `PUBLISHED` for the last 60 days, then
   `get_post_performance` on those ids, to see which themes and formats earned
   saves, shares and comments.

Turn that into four lines at the top of the plan: **repeat** (what worked, with
the number), **avoid** (what did not), **when** (days and hours from the data),
and **gaps** (free days in the calendar, ideas already in the backlog that fit
this week). Use backlog ideas before inventing new ones, and never plan on a day
that already has a post. If the evidence rests on fewer than 10 posts, say so.

If the account appears in `needsReconnect` (from `get_inbox_summary`), warn that
the numbers may be stale.

If `~/.claude/instagram/voice.md`, `swipe.md` and `log.md` exist, read them.
The swipe file is the user's own evidence from `/ig-viral` about which formulas
are landing in their niche right now, and it outranks anything in this file.
The log stops the plan repeating a theme from the last fortnight.

If they do not exist, ask for four things and write them down:

1. What the user sells, and to whom.
2. The three or four themes they want to be known for.
3. What actually happened this week: a client call, a number, a mistake, a
   thing they built, an argument they had. This is where posts come from.
4. Ten accounts worth being visible to.

## What to post

Four to five posts a week, and at least three of them Reels. Reels are the only
format on Instagram that reliably reaches people who do not follow the account.
Carousels go deep with the people who already do. Stories are daily and are
planned separately.

Mix across the week, never two of the same type back to back:

| type | share | job |
| --- | --- | --- |
| **Proof** | 1 per week | something that happened, with a number. Reel. |
| **Teach** | 1 to 2 per week | one thing the viewer can do today. Reel or carousel. |
| **Opinion** | 1 per week | a position that could lose you followers. Reel. |
| **Story** | 1 per fortnight | a scene with a cost. Reel. |
| **Offer** | 1 per fortnight | what you sell, said plainly, no apology. Carousel or stories. |

For each slot give: the theme, the specific angle from what actually happened
this week, the format, and the hook formula number from `ig-reel/hooks.json`.
Not a topic, an angle. "AI" is not a plan. "The proposal we lost because the
draft had an em dash in it" is a Reel.

## When to post

Post when the user's audience is awake and not at work. For most consumer
audiences that is early evening local time; for a business audience, early
morning.

But say this plainly: **the hour matters far less than the first two seconds.**
Instagram will keep showing a Reel for days if it performs, and will bury a
well-timed one that does not. If the user is optimising posting times before
their hooks work, they are polishing the wrong thing, and you should say so.

Anchor times to the audience's timezone, not the user's, if those differ.

When Social Manager data exists, use it instead of these defaults: pick the
hours from `peakOnlineHours` and the days from `bestWeekdays`, and say how many
posts each is based on. A weekday "1.6x the average" from two posts is a hint,
not a rule.

## The engagement round, which is not optional

20 minutes a day, before posting, not after. Build a list of 10:

- **5 reach** - accounts with an audience the user wants, where a good comment
  gets seen. Comment early, before the thread is 200 deep.
- **3 peers** - same size, same field. This is the group that reciprocates.
- **2 buyers** - people who could actually buy. Comment for weeks before any
  DM, and never pitch in a comment.

Hand the list to `/ig-comment`.

## Output

```
WEEK OF SEP 15

MON  engage only  (20 min, list below)
TUE  7:30pm  REEL      PROOF    #5  Time Collapse   - 5hr proposal to 20 min
WED  stories only + engage
THU  7:00pm  CAROUSEL  TEACH    Job B caption       - the 4-slide clause breakdown
FRI  7:30pm  REEL      OPINION  #2  Negative Command - stop doing discovery calls
SAT  -
SUN  6:00pm  REEL      STORY    #21 Mid-Sentence    - the refund email

STORIES  every day, 3 to 5 frames, question box on Thursday.

ENGAGE  (5 reach / 3 peers / 2 buyers)
  ...

Say "write Tuesday" and I will draft it.
```

Write the plan to `~/.claude/instagram/plan.md` so the other skills can read
it.

## Into the app's calendar

When the Social Manager tools are available, offer to put the week in the app
as ideas. Only after the user says yes:

1. Build one item per post (stories and engage-only days stay out):
   - `title`: the angle, short (e.g. "Reel: o sistema dos brinquedos").
   - `contentTypeSlug`: `reel`, `carousel`, `post` or `story`, from the briefing.
   - `platformSlugs`: `["instagram"]`, plus `facebook` only if asked.
   - `scheduledAt`: the slot's date and time, ISO 8601 with the Lisbon offset.
   - `description`: the caption draft if one exists, otherwise leave it out.
   - `notes`: type (Proof/Teach/...), hook formula number, the evidence behind
     the slot, and the keyword (e.g. CASA, EU QUERO) if the post has one.
   - `campaignId` only if a campaign from the briefing fits.
2. Run `check_ideas` with the same items. Fix every error; show the warnings
   (collisions, busy days, titles too close to existing posts) and adjust.
3. Call `create_content_ideas` once with all items, then list the `url` of
   each idea so the user can review it in the app.

This creates ideas only. Nothing is scheduled, approved or posted, and the
skill never edits or deletes existing posts. The user runs the plan.
