---
name: pr-shepherd
description: Stay with an open pull request (or a stack or batch of them) until it is merged — a small-model watcher runs a monitor that prints only events (new comment or review, failed check, conflict, base change, READY, merged), escalates what needs a decision, gets it fixed, re-arms itself when it expires, and cleans up after the merge. Use right after opening any PR, for "watch the PR", "stay on it until it's mergeable", "keep an eye on the stack", or /pr-shepherd.
compatibility: Claude Code with the GitHub CLI (gh) authenticated and jq installed. The monitor works best with a background monitor/shell tool.
---

# PR shepherd

Every PR opened as part of a task gets a shepherd from the moment it is opened until it is
merged or closed — without the user having to ask. Watching is a **small-model** job (Haiku
unless it is not enough): the watcher runs the monitor and escalates to the orchestrator only
when something needs a decision. The orchestrator decides who acts and with which model.

## Definitions

- **READY to merge** (also "mergeable", "ready to merge") = **all** of these hold at once:
  1. A current **APPROVED** review from the repository's configured code-review bots/reviewers
     **on the latest commit** (the review's commit is the PR's head). An approval on an older
     commit does not count, even if `reviewDecision` still says `APPROVED`.
  2. No pending change requests (no reviewer whose latest review is `CHANGES_REQUESTED`).
  3. Every comment from a code-review bot answered or resolved (general comments, review
     bodies and inline threads).
  4. CI green: every check passed (none failing, cancelled or pending).

  Green CI alone is **never** enough. A bot's "commented" review, resolved threads or a clean
  merge state do not count as approval. If the review bot has not reviewed the latest commit
  yet, request a review and wait for it; never skip it.

  How to check it, and what it is not:
  - **Do not rely on `reviewDecision`.** It is empty when branch protection requires no
    approvals, even when the bot has approved, and it can still say `APPROVED` after new
    commits. Compute approval from the reviews list: take each reviewer's latest review
    (ignoring plain comments); it counts only if its state is `APPROVED` and its commit is the
    head sha.
  - **GitHub's `mergeable = MERGEABLE` or `mergeStateStatus = CLEAN` is not READY.** It only
    means there are no conflicts and branch protection is satisfied, which may require nothing.
  - **A standing instruction from the user such as "merge when it's mergeable" means "merge
    when READY".** It never waives any READY condition.
- **Merge** never happens — automatically or by hand — unless the PR is READY as defined
  above, and only with an explicit OK from the user (in chat, or an "OK"/"LGTM" comment or
  approval of theirs on the PR). The user's OK does not replace a missing READY condition:
  report what is missing instead of merging. Never enable auto-merge on your own.
- **Whoever merges loads this skill first** — the orchestrator/main thread or a supervisor as
  much as a worker. Merge only on a `READY` event from the monitor, or right after re-checking
  every READY condition above with the same rule (`scripts/watch-prs.sh --once` prints `READY`
  only when the review, change-request, thread and check conditions hold). Never merge on
  your own reading of the PR page or of GitHub's merge state.
- **Reporting "ready"**: an agent says a PR is ready only after it saw a `READY` event (and
  checked the bot comments were answered). Handoffs, briefs and specs refer to READY as
  defined here and never restate it in their own words (for example "checks green, review
  answered"): a paraphrase drops conditions.

## The monitor

Use the bundled read-only script [scripts/watch-prs.sh](scripts/watch-prs.sh). It prints one
tab-separated line per event and nothing else, so each line can wake the watcher:

```bash
scripts/watch-prs.sh [-R owner/repo] [-i 120] [-r login,login] PR [PR...]
```

`-r` (or `WATCH_PRS_REQUIRED_REVIEWERS`) lists the logins of the repository's configured
code-review bots/reviewers that must approve; without it, any reviewer's approval on the head
counts. `READY` never depends on `reviewDecision`.

Events: `COMMENT`, `REVIEW`, `THREAD` (inline code comment), `CHECK_FAIL` (per check and head
sha), `CONFLICT`, `BASE`, `DRAFT`/`UNDRAFT`, `READY`, `MERGED`/`CLOSED`, `ERROR`. The first
poll takes existing comments as a baseline but reports current failures, conflicts and READY.
`--once` polls once and exits (handy to check the state by hand).

Run it under a monitor tool (or a background shell that notifies on output). No short polling
loops in the agent itself: 2 minutes between polls is plenty.

**Monitors and wake-ups expire.** Re-arm them before or right after they expire, without
asking. If you find a watcher whose monitor expired without re-arming, re-arm it on the spot
and just mention it in the next update.

## What each event triggers

| Event                                | Action                                                                                                       |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `COMMENT` / `REVIEW` / `THREAD`      | Read it. Apply the fix or answer it on the PR, one push per round. Comments from the repo owner go first.    |
| `CHECK_FAIL`                         | Read the failing log, fix the cause (not the test, unless the test is wrong), push.                          |
| `CONFLICT`                           | Rebase on the base branch, resolve, push with `--force-with-lease`.                                          |
| `BASE`                               | Expected after a parent PR in a stack merges; check the diff still shows only this PR's changes.             |
| `READY`                              | Confirm the conditions the monitor cannot see (bot comments answered), then tell the orchestrator/user it is ready. Keep watching: it can stop being ready. |
| `MERGED`                             | Clean up (below) and finish.                                                                                 |
| `CLOSED`                             | Report it and finish.                                                                                        |
| `ERROR`                              | Usually a network blip; it retries. Escalate only if it repeats for many polls.                              |

**Review comments live in three places** — general conversation comments, review bodies, and
inline code threads. Read all three; missing a general comment because only threads were
checked is the classic failure. Comments from the repo owner are top priority and are answered
on the PR itself.

If the repo has its own skill or script for handling automated reviewers (for example an AI
code reviewer bot), use it for those comments.

## Stacks and batches

For several PRs at once, run **one central monitor** owned by the orchestrator's watcher,
passing all the PR numbers. Subagents implement their piece and finish; they do not each keep a
monitor (theirs expire or only report "no changes"). Stacked series, cascade rebases and
merging a stack: [references/stacked-prs.md](references/stacked-prs.md).

## Stalled agents

Re-activate stalled agents without waiting for the user to notice or asking. Signals: a turn
that ended on a connection error, timeout or "overloaded" with the agent idle; a prompt you
sent that is still unsubmitted; an expired monitor. Tell the agent its last turn was cut with
that error and to resume exactly where it left off, then check it is active again.

## After the merge

- Make sure the worktree/branch that produced the PR has a clean status and nothing unpushed,
  stop its agent, and remove the worktree — without asking. If several PRs share a worktree
  (a stack made by one agent), remove it only when all of them are merged.
- Move the ticket on according to the team's flow (if the user has said where merged work
  goes, follow that).
