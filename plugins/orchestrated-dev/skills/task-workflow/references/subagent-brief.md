# Subagent brief template

The subagent knows only what the brief says. Fill every section; delete none. Keep the
"Rules" block verbatim — it is how the method reaches every agent. Do not replace it with
"follow the skills", and do not restate readiness in your own words (for example "checks
green, review answered"): refer to READY as the pr-shepherd skill defines it.

```markdown
## Goal
<one or two sentences: what done looks like>

## Context
- Ticket / request: <key or summary, acceptance criteria by id>
- Repo, branch to start from, worktree: <...>
- Files and docs worth reading first: <paths>
- Decisions already taken (do not reopen): <...>
- Already ruled out: <...>

## Scope
- In: <...>
- Out (do not touch): <...>

## Rules
- Questions go to the orchestrator, never to the user. Blocking doubt: stop and ask.
  Non-blocking doubt: take the reasonable option, tell the orchestrator right away, keep going.
- Verify only what you touched: the tests you wrote or changed, the test files of the touched
  modules, and one or two more only if clearly affected. Lint/format/types on touched files
  only. Never full suites or repo-wide checks; CI covers the rest.
- Add tests for new logic. Never weaken auth/security code to make a test pass.
- Minimal diff: no renames, reordering or cleanups outside the task.
- Comments describe current behaviour; no "moved from X".
- <If it opens a PR:> as soon as the PR is opened, **invoke the `pr-shepherd` skill** and start
  its monitor (`watch-prs.sh`) — do this explicitly, do not just "follow the skills". Follow
  the repo's commit/PR conventions; do not request a human reviewer unless the orchestrator
  says so. Stay with the PR until it is READY as pr-shepherd defines it: review comments
  (including general comments, reviews and code threads from the repo owner — those first),
  red CI, conflicts, pending checks. READY means all of these hold: a current APPROVED review
  from the repository's configured code-review bots/reviewers on the latest commit, no pending
  change requests, every code-review bot comment answered or resolved, and CI green. Green CI
  alone, GitHub's mergeable/CLEAN state or `reviewDecision` are never enough; if the review
  bot has not reviewed yet, request a review and wait. Report "ready" only after the monitor
  printed a `READY` event. Never merge it yourself. Keep waiting without short polling until
  it is merged, then finish.
  Exception: when the orchestrator says it watches the PR itself (one central monitor for a
  batch or a stack), start no monitor: report the PR number and finish.

## Report
- What changed (files), what was verified and how (real command output), what is left.
- Any assumption you made on a non-blocking doubt.
- Start the report with a ⚠️ line if any tool you were told to use was unavailable.
```
