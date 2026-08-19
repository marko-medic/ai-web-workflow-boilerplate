---
name: fix
description: Start work on a bugfix — clarify the bug, cut a fix/TICKET/short-desc branch (or stay put if asked), then fix it without committing and without tests. Use when the user runs /fix with a description, or asks to start work on a bug.
argument-hint: <description of the bug>
---

# Fix

The bug description is required. If `/fix` was invoked with no text, ask what's
broken and stop — don't guess.

## 1. Understand the bug before touching anything

Ask questions until you can state the actual vs expected behavior without gaps.
Don't start on a "probably". Typical unknowns worth asking about:

- Repro steps — what input/state triggers it.
- Actual vs expected behavior, concretely.
- Error message / stack trace / failing log line, if there is one.
- Scope — fix the symptom here, or the root cause wherever it lives.
- Ticket number/ID for the branch name — ask only if it seems likely one exists
  and was just omitted; otherwise fall through to `no-ticket`.

Use `AskUserQuestion` for choices with a small set of answers, plain questions
otherwise. Batch them — don't drip one question per turn.

Then **find the root cause before editing**. Read the code path, confirm the
mechanism, and say what it is. Don't patch a symptom you haven't explained.

## 2. Branch

**If the user said to stay on the current branch** — "stay on same branch", "don't
branch", "on this branch", or they're clearly mid-work on a related branch — skip
this whole section and work where you are. Don't checkout, don't create anything.

Otherwise:

1. `git status` first. If the tree is dirty, ask before doing anything — stash or
   commit the existing work, never discard it.
2. Branch off the repo's base branch (`main`, or whatever the repo actually uses —
   check, don't assume), updated first.
3. Name it `fix/TICKET-number/Short-bug-desc`:
   - `TICKET-number` — the real ticket ID (e.g. `PROJ-142`). If there isn't one,
     use `no-ticket` — don't ask, don't invent an ID.
   - `Short-bug-desc` — 2-4 words, hyphenated, describing the bug.
   - e.g. `fix/PROJ-142/Avatar-upload-timeout`
4. `git checkout -b <name>`.

## 3. Implement

- Smallest diff that fixes the root cause. A bugfix is not a refactor — resist
  cleaning up surrounding code, even if it's tempting.
- Follow `AGENTS.md` conventions. TypeScript strict, no `any`. Zod at any input
  boundary.
- **Do not write tests as part of this skill.** Even a regression test for this
  exact bug is a separate, later pass.
- **Do not commit.** Leave everything in the working tree for review. No
  `git add`, no `git commit`, no push, regardless of how done it looks.

## 4. Hand off

Report: branch name (or that you stayed put), the root cause in one or two lines,
files touched, and how to verify the fix. Then stop — the user reviews, and runs
`wrap-it-up` when they're satisfied.
