---
name: file-pr
description: File a concise pull request. Use when the user asks to open a PR.
---

# File PR

1. Check whether a PR for this branch already exists; if one does, update it with `gh pr edit` below instead of creating one. Diff against the base branch: done when every commit and file belongs to the goal.
2. Title: a squash merge makes it the commit, so match recently merged PR titles (`gh pr list --state merged --limit 20`) and the default branch's history, merge commits aside. Say why the change matters, not the mechanism:
   - ❌ `perf(server): negotiate permessage-deflate on the websocket`
   - ✅ `perf(server): cut websocket frame size by 70% with compression`
3. Description, written to a body file in your scratchpad: open with the problem in the user's terms, then the fix in one or two sentences:
   - ❌ Removed workspace carry-over from every new-thread entry point and deleted `buildContextualThreadOptions` and the sidebar's seed-context code.
   - ✅ New threads ignored my "new worktree" default when started from an existing worktree. Now the configured defaults always apply.

   List each deliberate shortcut with its limit. End with a `## Verification` section: proof the change works, quicker to review than the diff, such as the command and its output for a CLI or the request and response for an API. Name every entry point you did not verify.

4. For a visible change, take a screenshot of the running app for each viewport the change affects, such as phone and desktop. Set the width through the browser tool's viewport or device emulation, never the window size: Chrome lays a window narrower than 500px out at 500px and crops it. Save them next to the body file and reference each under Verification as `![<what it shows>](./<name>.png)`.
5. Check the title, description, and screenshots for secrets and private details.
6. Open a real PR, not a draft, so CI and review bots run: `gh pr create --title <title> --body-file <file> --attach ./<name>.png` for each screenshot. `gh` uploads them and rewrites the references. Done when `gh pr view --json body` shows no `./` image path left.
