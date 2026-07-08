---
name: review-builder
description: This skill should be used when the user wants to turn their logged entries into review or promotion material. Triggers include "build my promotion doc", "draft my annual review", "make my brag doc", "prep my self-review", "summarize my accomplishments", or running /review-builder. Produces either a draft in your employer's format (an example is provided) or a portable generic draft from entries/ and sources/.
argument-hint: "[company|generic] [timeframe]"
allowed-tools: Read, Write, Glob, Grep
---

# Review Builder — synthesize entries into review material

Turn the daily entries (and any seeded `sources/`) into a polished draft the user can hand to HR
or reuse anywhere.

## Steps

1. **Resolve track and timeframe** from `$ARGUMENTS`:
   - Track: `company` (mirrors your employer's format) or `generic` (portable). If missing, ask.
   - Timeframe: e.g. `2026`, `last-quarter`, `2026-01..2026-06`, a half-year. If missing, ask.

2. **Gather source material.**
   - Glob entries in range under `entries/` (paths are `entries/YYYY/MM/YYYY-MM-DD.md`).
   - Read relevant files in `sources/` (past reviews, manager feedback) — they carry forward
     themes and recognition.
   - Scan frontmatter tags to spot patterns worth calling out.

3. **Read the format doc for the chosen track:**
   - company → `references/example-format.md`
   - generic → `references/generic-rubric.md`

4. **Synthesize** to that format's shape:
   - Group accomplishments into themes / narrative arcs.
   - Write STAR-shaped bullets (situation/task → action → result), strongest first.
   - Pull recognition/feedback in verbatim, attributed.
   - Quantify impact wherever the entries give numbers.
   - Call out scope, cross-team influence, and leadership/mentorship explicitly — these carry the
     most weight in a promotion case.
   - Ground every claim in the entries; do not invent. If a section is thin, say so and suggest
     what to log going forward.

5. **Write** the draft to `reviews/<track>-<timeframe>-draft.md` (create `reviews/` if needed; it
   is gitignored). Show it to the user.

6. **Export (only if asked).** Markdown is the deliverable — paste into Google Docs or the HR
   tool. If a Word file is explicitly requested, also write a sibling `.html` and tell the user to
   run `textutil -convert docx reviews/<file>.html` (built into macOS, nothing to install). Do
   not use pandoc.

## Notes
- Two tracks, same evidence: `company` for your employer's format, `generic` so the material
  survives a job change.
- Keep the user's voice. This is advocacy, not fiction.
