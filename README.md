# brag-doc

**An engineering brag doc that writes itself.** Spend a couple of minutes a day logging what you
shipped. When review season arrives, generate a promotion case or self-review draft from what you
already wrote, in your employer's format or a portable one.

It's built as self-contained [Claude Code](https://claude.com/claude-code) skills that live in
`.claude/skills/`, so the tooling travels with the journal. Inspired by
["The Promotion Doc That Writes Itself"](https://dev.to/ohkpond/the-promotion-doc-that-writes-itself-2g1i).

## Why
By the time your review comes around, you've forgotten half of what you shipped, and the half you
remember is hard to turn into a convincing case. Logging daily captures the evidence while it's fresh.

## Requirements
- [Claude Code](https://claude.com/claude-code). It's the only dependency.

## How it works

**1. Log your wins (daily, ~2 minutes).** In Claude Code, from this repo:
```
/daily-eval
```
or just say "let's log today's wins." It asks a few quick questions and appends to
`entries/YYYY/MM/YYYY-MM-DD.md`. Entries are append-only, so log as many times a day as you like.
Backfill a past day with `/daily-eval 2026-07-01`. See
`.claude/skills/daily-eval/examples/example-entry.md` for what a day looks like.

**2. Build review material (when you need it).**
```
/review-builder company last-quarter   # your employer's format (see step 3)
/review-builder generic last-quarter    # portable, works anywhere
```
Drafts go to `reviews/` (gitignored). Paste the Markdown straight into Google Docs, Notion, or your
HR tool. Read the draft over before submitting. It's advocacy material about you, and only as
complete as what you've logged.

If drafts come out wordier than you'd like, try Sonnet (`/model sonnet`).

**3. Point the `company` track at your employer (once).** The `company` track mirrors your
employer's real review form. This repo ships a fictional example at
`.claude/skills/review-builder/references/example-format.md`. Swap in your company's actual
questions. If HR gives you a template PDF, drop it in `sources/` (dated, e.g.
`sources/2026_perf_review_template_questions.pdf`) and ask Claude: "update the company format from
the template in `sources/`." Claude reads the PDF directly and rewrites the format doc to match. The
`generic` track is employer-agnostic and never needs this.

> The past review in `sources/` is a fictional sample (a company called "Globex" and made-up
> people). `entries/` starts empty. Delete the sample before you add your own material.

## Make it yours
This is written for engineers, but it's plain Markdown, so change whatever doesn't fit your role.
- **Daily questions and tags:** `.claude/skills/daily-eval/SKILL.md`
- **Entry sections:** `.claude/skills/daily-eval/assets/template.md`, plus the section names in
  `daily-eval`'s `SKILL.md`
- **Portable review dimensions:** `.claude/skills/review-builder/references/generic-rubric.md`
- **Your company's review form:** `.claude/skills/review-builder/references/example-format.md`

## Keep the habit
Set a Slack reminder:
```
/remind me to log today's wins at 4pm every weekday
```

## Layout
```
entries/    daily journal entries (source of truth; empty to start)
sources/    raw inputs: past reviews, manager feedback (sample here is fictional)
reviews/    generated drafts (gitignored)
.claude/skills/daily-eval/       capture skill
.claude/skills/review-builder/   synthesis skill
```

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
