---
name: daily-eval
description: This skill should be used when the user wants to log a work journal or accomplishments entry for a day. Triggers include "let's log today", "log today's wins", "daily eval", "capture what I did", "journal my work", "add to my brag doc", or running /daily-eval. Captures shipped work, impact, recognition, scope/influence, and challenges into a dated markdown entry.
argument-hint: "[YYYY-MM-DD]"
allowed-tools: Read, Write, Edit, Bash
---

# Daily Eval — capture today's work

Capture one day's accomplishments into `entries/YYYY/MM/YYYY-MM-DD.md`. The goal is durable,
queryable evidence for future promotion cases and reviews. Keep it fast and conversational.

## Steps

1. **Resolve the date.** If `$ARGUMENTS` contains a `YYYY-MM-DD`, use it. Otherwise run
   `date +%F` via the Bash tool for today. Get the weekday and ISO week number of that same date
   for the frontmatter: `date -j -f %F <date> '+%A %V'` (macOS) or `date -d <date> '+%A %V'` (Linux).

2. **Find the entry file** at `entries/<YYYY>/<MM>/<YYYY-MM-DD>.md`.
   - If it **exists**, read it and **append** — never overwrite prior content. Logging several
     times a day is expected.
   - If it does **not** exist, create it from `assets/template.md` (in this skill directory) and
     fill the frontmatter.

3. **Ask the guided questions, one at a time.** Wait for each answer before asking the next.
   Any question can be skipped. Ask the four core questions every time; ask about a challenge
   only when the day's answers suggest there was one, so a normal day stays fast.
   - What did you ship or move forward today, even if it was small?
   - What was the impact — on the team, product, or a customer?
   - Any recognition or feedback? Who, and what did they say?
   - Did this stretch your scope, cross a team boundary, or involve leading/mentoring someone?
   - (only if it came up) Any challenge you worked through, and how did you handle it?

4. **Write it up.** Put concise bullets under the matching sections (Shipped / Impact /
   Recognition / Scope / Influence / Challenges). Add `tags` from what came up (e.g. `shipped`,
   `cross-team`, `recognition`, `mentorship`, `blocked`, `infra`, `monitoring`). Fill Challenges
   only when there was one; otherwise leave it empty. When appending to an existing entry, add
   bullets under the right sections without duplicating or removing what's already there.

5. **Confirm** the file path written and show the user the entry.

## Notes
- Use the user's own words; tighten into bullets, don't inflate.
- A filled reference is in `examples/example-entry.md`.
- See the repo `CLAUDE.md` for commit and identity conventions.
