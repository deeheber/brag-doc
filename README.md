# brag-doc

**An engineering brag doc that writes itself.** Spend a couple of minutes a day logging what you
shipped. When review season arrives, generate a promotion case or self-review draft from what you
already wrote, in your employer's format or a portable one.

The skills live in this repo, so they travel with your journal. Inspired by
["The Promotion Doc That Writes Itself"](https://dev.to/ohkpond/the-promotion-doc-that-writes-itself-2g1i).

## Why
By the time your review comes around, you've forgotten half of what you shipped, and the half you
remember is hard to turn into a convincing case. Logging daily captures the evidence while it's fresh.

## Requirements
You'll need [Codex](https://developers.openai.com/codex/) or [Claude Code](https://claude.com/claude-code).
Other agents that support Agent Skills may work too, but they're untested here.

## How it works

Open the repo in your agent and pick the command for what you'd like to do.

| Task | Codex CLI | Claude Code |
| --- | --- | --- |
| Log today | `$daily-eval` | `/daily-eval` |
| Backfill a day | `$daily-eval 2026-07-01` | `/daily-eval 2026-07-01` |
| Use your employer's format | `$review-builder company last-quarter` | `/review-builder company last-quarter` |
| Use the portable format | `$review-builder generic last-quarter` | `/review-builder generic last-quarter` |

**1. Log your wins (daily, ~2 minutes).** You can also just say "let's log today's wins."
Your agent asks a few quick questions and appends to `entries/YYYY/MM/YYYY-MM-DD.md`.
You can log as many times a day as you like. Here's [an example entry](.agents/skills/daily-eval/examples/example-entry.md).

**2. Build review material (when you need it).** Pick `generic` or set up `company` in step 3.
Drafts go to `reviews/` (gitignored). Paste the Markdown straight into Google Docs, Notion, or your
HR tool. Read the draft over before submitting. It's advocacy material about you, and only as
complete as what you've logged.

In Claude Code, if drafts come out wordier than you'd like, try Sonnet (`/model sonnet`).

**3. Point the `company` track at your employer (once).** The `company` track mirrors your
employer's real review form. This repo ships a fictional example at
`.agents/skills/review-builder/references/example-format.md`. Swap in your company's actual
questions. If HR gives you a template PDF, drop it in `sources/` (dated, e.g.
`sources/2026_perf_review_template_questions.pdf`) and ask your agent to update the format
from that file. If your agent can't read PDFs, paste the questions into the chat instead. The
`generic` track is employer-agnostic and never needs this.

> The past review in `sources/` is a fictional sample (a company called "Globex" and made-up
> people). `entries/` starts empty. Delete the sample before you add your own material.

## Make it yours
This is written for engineers, but it's plain Markdown, so change whatever doesn't fit your role.
- **Daily questions and tags:** `.agents/skills/daily-eval/SKILL.md`
- **Entry sections:** `.agents/skills/daily-eval/assets/template.md`, plus the section names in
  `daily-eval`'s `SKILL.md`
- **Portable review dimensions:** `.agents/skills/review-builder/references/generic-rubric.md`
- **Your company's review form:** `.agents/skills/review-builder/references/example-format.md`

## Taking it further

This is a manual starting point. You run the skills and review what they write. You don't
need to set up a scheduled job or connect any work accounts.

A weekday Slack reminder might be all you need.

```
/remind me to log today's wins at 4pm every weekday
```

If you'd like to automate more, here are a few ideas you could build on top of the skills.

- Schedule a weekday draft and tag it `draft` until you've checked it and added context.
- Pull in activity from GitHub, Jira, Slack, or your calendar to jog your memory.
- Summarize the week and flag entries where you logged what shipped but left out the impact.
- Generate a first pass at your self-review at the end of each quarter.

Check your employer's policies before connecting work accounts or sharing internal information
with an AI agent.

## Layout
```
entries/                         daily journal entries (empty to start)
sources/                         past reviews and feedback (fictional sample included)
reviews/                         generated drafts (gitignored)
.agents/skills/daily-eval/       capture skill
.agents/skills/review-builder/   synthesis skill
.claude/skills/                  one symlink per skill for Claude Code
AGENTS.md                        shared project instructions
CLAUDE.md                        imports AGENTS.md
```

Edit the skills in `.agents/skills/` and the project instructions in `AGENTS.md`.
Both agents pick up those changes. Claude Code needs Git to check out the symlinks.
On Windows, you may need to enable Developer Mode and clone with `git clone -c core.symlinks=true <repo-url>`.

## Privacy (read this before you use it for real)
This repo is a public template, so everything in it is fictional. But once you start logging,
your `entries/` and `sources/` will hold **real names, manager feedback, and candid notes**. Treat
that as private:
- Do your real journaling in a private repo. Clone this one, create an empty private repo, and point
  `origin` at it with `git remote set-url origin <your-private-repo-url>`. Don't fork it, because
  GitHub forks of public repos can't be made private.
- Or, if you must keep your working copy public, uncomment the `entries/` and `sources/` lines in
  `.gitignore` so they never get committed. You lose version history of the journal, so a private
  repo is the better option.
- Commits use whatever git identity you configure. Consider a GitHub noreply email so no personal
  address ends up in history.
