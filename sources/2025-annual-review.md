<!-- FICTIONAL SAMPLE — made-up company, people, and feedback. Replace with your own review. -->
# 2025 annual self-review — Globex format (fictional sample)

Source: 1:1 notes with Sam Rivera (Engineering Manager). Self-review drafted early in the cycle;
Sam's inline feedback added afterward and reviewed together in a 1:1. Kept here as seed material for
`review-builder`. Answers follow the fictional Globex format in
`.claude/skills/review-builder/references/example-format.md`.

## Headline
Led the migration of the billing service onto the new events platform and cut its tail latency,
while making the team's releases more predictable.

## Self-rating
**Strong — regularly goes beyond expectations.**
> Sam: I agree with this.

## Prompt 1 — What you delivered
- Migrated the billing service to the new events platform; p99 latency dropped from ~800ms to ~210ms and we retired the last of the legacy queue workers.
  > Sam: This one unblocked two other teams who were waiting on the events platform to prove itself. Big deal.
- Cut CI suite runtime from ~22 min to ~9 min by parallelizing jobs and quarantining flaky tests instead of letting people retry blindly.
  > Sam: The whole org feels this every day. Please do a short writeup so other repos can copy the pattern.
- Shipped a "new service" scaffold so teams can stand up a production-ready service (logging, health checks, CI) in a few minutes instead of a day of copy-paste.
  > Sam: Let's demo this at the next eng all-hands.

## Prompt 2 — How you worked
- Ran the billing migration as a sequence of small, reversible steps behind a feature flag, so there was never a risky big-bang cutover.
  > Sam: Your incremental approach kept everyone calm during what could have been a scary migration.
- Kept my code-review turnaround under a day even during the migration, so I wasn't a bottleneck for the rest of the team.

## Prompt 3 — Scope and influence
- Became the de-facto owner of the events platform: wrote the onboarding docs and ran a brown-bag so other teams could adopt it without pulling me into every rollout.
- Mentored a new-grad through their first on-call rotation — walked them through triaging alerts rather than paging myself.
  > Sam: Later this cycle I'd like you to help shape our on-call runbooks more broadly, not just for billing.

## Prompt 4 — Growth and next cycle
- Got a lot more comfortable driving cross-team migrations end to end. Next, I want to grow into more design and architecture ownership, and take a bigger role in reliability and on-call.
