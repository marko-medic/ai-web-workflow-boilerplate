---
name: wrap-it-up
description: Finish a chunk of work — stage, commit with a conventional message, push to origin, and report a short summary. Use when the user says to wrap up, commit and push, or ship what's done.
---

# Wrap it up

Runs at the end of a `feature`/`fix` (or any finished chunk). Those skills
deliberately leave work uncommitted for review — this is the step that lands it.

## 1. Review what's there

1. `git status` and `git diff` (staged + unstaged).
2. Stage only what belongs to this work. Never stage files the user didn't touch,
   build output, or anything that looks like a secret — if a filename is innocuous
   but the content might not be, read it before staging.
3. If the diff spans two unrelated things, say so and ask whether to split it
   rather than bundling them into one commit.

## 2. Commit

- Conventional commit: `type(scope): subject` — feat, fix, chore, docs, refactor,
  test, style, perf. Scope from the top-level dir touched (`api`, `ui`, …).
- Subject imperative, <72 chars.
- Body only if the *why* isn't obvious from the diff. Never restate what changed
  line by line.
- Show the message before committing unless the user already approved the content.
- Never `--amend`, never rewrite history, without asking.

## 3. Push

1. Never push directly to the base branch (`main`/`master`). If that's the current
   branch, stop and ask — offer to move the work onto a branch first.
2. No remote configured? Say so, leave the commit in place, skip to the summary —
   don't add a remote on your own.
3. First push on this branch: `git push -u origin <branch>`. Otherwise `git push`.
4. Never `--force`. If the push is rejected, report why and ask — don't resolve it
   by force-pushing or auto-merging.

## 4. Summary

Short and concise — a few lines, not a report:

- Branch + commit subject.
- What landed, in one or two lines (the *why*, not a file list).
- Anything left undone or worth a follow-up — including tests, since `feature` and
  `fix` skip them by design.
- PR link if the remote printed one, or the command to open a PR.

If the user asks for a PR description: `## Summary` (1-3 bullets, why not what) +
`## Test plan` (checklist). Keep it as short as accurately possible.
