# brag-doc

A self-contained record of work accomplishments, plus the Codex and Claude Code skills that maintain it.
Used to build promotion cases and annual-review material.

## What lives where
- `entries/YYYY/MM/YYYY-MM-DD.md` — daily journal entries (the source of truth).
- `sources/` — raw inputs like past reviews and manager feedback. The sample shipped here is
  fictional; your real inputs go here and are sensitive.
- `reviews/` — generated review drafts (gitignored).
- `.agents/skills/daily-eval/` — captures entries.
- `.agents/skills/review-builder/` — synthesizes entries into review material.

Edit shared skills in `.agents/skills/`. For each new skill, add a matching symlink in
`.claude/skills/` so Claude Code can find it.


## Naming conventions
- Name each review cycle's files by the **year being reviewed**, not the year it was conducted.
  Example: a 2025 annual review (done in early 2026) is `sources/2025-annual-review.md` and, if you
  have one, `sources/2025_perf_review_template_questions.pdf`.
- Keep each cycle's template PDF alongside its review; add new ones as dated files rather than
  overwriting, so the history of how the format evolved is preserved.

## Rules
- **Entries are append-only.** Never overwrite an existing day's entry; add to it.
- **Commit identity.** Use whatever git identity is configured locally. If you don't want a personal
  address in history, set a GitHub noreply email once:
  ```
  git config user.email "YOUR_ID+YOUR_USERNAME@users.noreply.github.com"
  git config user.name "YOUR_USERNAME"
  ```
- **Privacy.** This template is public, but real `entries/` and `sources/` contain real names and
  manager feedback. Do your real journaling in a private repo (see README), and never commit real
  entry or source content to a public repo.
