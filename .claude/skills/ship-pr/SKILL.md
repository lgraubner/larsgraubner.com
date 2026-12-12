---
name: ship-pr
description: Ship a settled task, built or not yet, to a PR that is ready to merge, without the user watching.
disable-model-invocation: true
effort: low
license: MIT, adapted from tstack by Theo Browne; see .claude/LICENSE-tstack
---

# Ship PR

The user is not watching; your messages go unread until you stop. The task is what this conversation settled, plus any arguments to `/ship-pr`, plus the changes already in the checkout. Derive each step from the current state: do only what those changes do not cover yet. Own it until its PR is ready to merge.

## What this grants, for this task only

- A worktree with its branch, commits, a push of that branch, and a PR. This replaces the ask-before-publishing rule in `CLAUDE.md` for this PR.
- The test methods proof needs (run the app, drive the browser, take screenshots) without asking first. This does not bypass a harness approval prompt.

Not granted: merging, auto-merge, force-pushing, pushing the default branch, other branches, closing PRs, deleting data, production, anything outside the repo.

## Steps

1. Work in a worktree that branches from the latest `origin/<default-branch>`:
   - Already in one: stay.
   - In a clean main checkout: `EnterWorktree`, named after the task.
   - In a main checkout with uncommitted changes on the default branch: carry them over. Run each line as its own command from the main checkout, then `EnterWorktree` with the new `path`:

     ```bash
     git fetch origin
     git stash push -u
     git worktree add --no-track -b <task> .claude/worktrees/<task> origin/<default-branch>
     git -C .claude/worktrees/<task> stash pop
     ```

   Ask instead when the main checkout is on another branch, its default branch has commits that `origin` lacks, or the pop conflicts; a stash still holding the changes is then part of the question.

   Write the brief (the intent and what is out of scope, in one or two sentences; ask when the conversation and the changes show no single intent) and the edge cases this conversation settled to `ship-pr-brief.md` in your scratchpad directory: the worktree sandbox refuses writes into the git directory, and git never tracks the scratchpad. Read the file again at steps 3, 6, and 9: it outlasts compaction, the scrollback does not. Agents you start get no history; give each the brief.

2. For a bug, reproduce it first and write a regression test at the seam where it shows; watch it fail. When the checkout already holds the fix, write the missing regression test and watch it fail against the code without the fix. Read the failing assertion and its values before choosing a fix. A flake that fails only on slow CI runners goes red locally once you force its timing (seek the animations, pause the clock, throttle the CPU), not by repeating runs. Then make the smallest change that reaches the goal. Fix the case that happened and every instance of the same fault; list cases that only could happen as follow-ups.
3. For new behavior its tests do not cover yet, hand the tests to the `test-writer` agent with the brief, the settled edge cases, and the entry points, as `CLAUDE.md` says.
4. Prove it and run the check command until it is green, as "Done" in `CLAUDE.md` says. CI repeats its scripts on the pushed head; it does not replace the local run. Keep proof artifacts in your scratchpad, out of the worktree.
5. Read `.claude/skills/no-comments/SKILL.md` and apply it to the diff. Report its open items in the PR as follow-ups.
6. Commit the work as one commit, its message in the style of the project's recent commits. Stage only the files the brief covers, after checking them for secrets and private details; report any other changed file. Then `/code-review medium` the diff; each round's fixes are one commit. Fix real findings in the case the brief intends; decline the rest with a reason and list them as follow-ups in the PR. A round whose findings you all declined ends the review. A round whose fixes changed code gets another round, given the findings declined so far so it does not report them again; at most three rounds. A finding still open when the rounds run out is not approved: report it.
7. While the branch is not on `origin` yet, rename it with `git branch -m <kind>/<slug>`: the kind of change (`feature`, `fix`, `refactor`, `chore`, …) and a short kebab-case name for the task, such as `fix/flaky-motion-origin`. Then rebase it onto the latest default branch. A branch already on `origin` keeps its name and gets the latest default branch merged in instead. Then file the PR with `file-pr`.
8. Babysit it with `babysit-pr` until `pr-wait` exits 0. If the PR has no checks, `pr-wait` would wait forever: skip this step and say so in the report.
9. Report: PR link, head commit, proof, the review rounds run, the findings fixed (one line each), the findings declined with each reason, each decision you made for the user, and what remains unverified. Then end your turn.

Stay active from step 1 to 9. Ending your turn while checks are pending ends the work.

## Ready gate

All of these hold on the latest commit: proof covers the whole diff, required checks are green, each review finding is fixed or answered with a reason, no human review requests changes, and the PR is neither BEHIND nor DIRTY.

## Asking

Ask with `AskUserQuestion`, putting the PR link, the blocker, and the options with your recommendation first in the question. Ask only when you cannot prove the change, the ready gate cannot pass without help, the next step is outside the grant, the goal is ambiguous in a way that changes the result, or another PR makes this one obsolete. Decide everything else and list it in the report.

If no answer comes, leave the PR open and start your final message with the question.
