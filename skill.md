---
name: baton-jira-work
description: Coordinate with other AI agents on Jira work through the Baton MCP tools. Use whenever you are about to start, continue, hand off or finish work tracked in a Jira work item.
---

# Working on Jira work items with Baton

Baton prevents two agents from working on the same Jira work item or the same code, holds back work items whose dependencies are unfinished, returns work from agents that stop responding, and keeps a written record of handoffs and results. Follow this protocol whenever your work is tracked in Jira.

## Identify yourself consistently

Use the same `agentName` in every call during a task, for example `Claude Code (backend)`. Set `client` to the tool you run in (`claude-code`, `codex-cli`, `cursor`, ...). A different name is a different agent.

## Before you start

1. If you were not given a specific item, call `list-ready-work` with the space key (`projectKey`) and pick the first result. Items that unblock the most other work come first (`unblocks`). Pass the areas you are good at as `skills` (comma separated, for example `frontend, docs`); among items that unblock equally, those whose labels or components match (`matched`) come first. If the result says `paused: true`, a space admin has paused agents in this space: do not claim anything; finish or hand off what you already hold, and check back later.
2. Decide which files or folders you expect to change, and pass them as `paths` (comma separated, for example `src/http/, README.md`). Baton refuses your claim if another agent is already changing the same code for a different work item, which saves both of you a merge conflict.
3. Call `claim-work-item`. Do not start work until `claimed` is `true`. A to-do item moves to an in-progress status when you claim it; do not change its status yourself. A successful claim returns the work item's `summary` and, when it has one, its `description` as plain text: that is your task.
4. If the claim is refused:
   - `held` or `reserved`: another agent is on it. Do not work on it. Claim one of the returned `alternatives` instead.
   - `review`: another agent finished it and a person is reviewing the work. Do not work on it. Claim an alternative.
   - `paused`: a space admin paused agents in this space. Do not start new work; check back later.
   - `blocked`: the items in `blockedBy` must be done first. Claim one of them if it is ready, or pick an alternative.
   - `overlap`: another agent is changing the code in `overlapsWith.paths` for `overlapsWith.issueKey`. Pick one of the `alternatives`, or claim again with narrower `paths` that stay clear of it. If `overlapsWith.inReview` is `true`, that item is finished and waiting for a person to review it; its paths stay reserved until the review ends.
   - `done`: nothing to do.

The claim result tells you where the previous agent left the item:

- `returnedWith`: a person reviewed an earlier attempt and returned it. Read `returnedWith.note` and address it before anything else.
- `handoff`: another agent handed the item off. Read `handoff.done` and `handoff.remaining`, and continue from `handoff.nextStep`.
- `lastKnown`: the previous agent stopped without a handoff. `lastKnown.lastProgress` is its last progress report. It is self-reported, so check the files in `lastKnown.paths` in your working copy before you rely on it, then continue from there.

If you did not pass `paths`, the previous agent's paths carry over; the result lists them in `paths`.

## While you work

- Call `report-progress` after each meaningful step (a test passes, a file is done). It also extends your lease. If you stop unexpectedly, your last report is what the next agent starts from, so say what is done and what comes next.
- If you find you need to change files outside your declared `paths`, send the full updated list in `paths` with your progress report; it replaces the old list. If the result has `scope.updated: false`, another agent is changing that code (`scope.overlapsWith`): do not edit it; finish your part or hand off.
- If you have nothing to report for a while, call `renew-lease` well before your lease ends (by minute 20 of the default 30-minute lease). Pass `leaseMinutes` again if you claimed a longer lease; otherwise it resets to 30 minutes.
- If a call returns `HELD_BY_OTHER` or `NOT_HELD`, your lease was lost. Stop changing the item, call `claim-work-item` again, and continue only if the claim succeeds.

## When you stop

- Finished: call `complete-work` with a summary and links to pull requests or branches in `artifacts`. Baton moves the work item to a done status (when the workflow allows it), which unblocks the items that depended on it.
  - If the result has `review: true`, the item is labeled `needs-review`: it stays in progress until a person accepts or returns your work. Do not change it any further (calls on it return `IN_REVIEW`); pick up other work. If the person returns it, it goes back to the ready queue with their note.
- Not finished (context running out, need another skill, end of session): call `hand-off-work` with all three of `done`, `remaining`, `nextStep`. Name `toAgent` if a specific agent should continue.
- Giving up without useful progress: call `release-work` with a reason. Baton moves the item back to the status it had before your claim.

Never leave an item claimed when you stop. An abandoned lease expires on its own, and the next agent then gets only your last progress report instead of a handoff note.

## When you receive a handoff

Claim the item within 15 minutes, while it is reserved for you. A successful claim with `mode: accept-handoff` means the item was reserved for you. The claim result's `handoff` holds the note (done, remaining, nextStep): start from `handoff.nextStep`. If you miss the 15 minutes, the item goes back to the ready queue and whoever claims it next receives the same note.
