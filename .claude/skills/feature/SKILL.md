---
name: feature
description: Start work on a feature — clarify the requirement, cut a feat/TICKET/short-desc branch, then implement without committing and without tests. Use when the user runs /feature with a description, or asks to start/begin work on a feature.
argument-hint: <description of the feature | path to a plan file>
---

# Feature

The feature description is required. If `/feature` was invoked with no text, ask
what the feature is and stop — don't guess.

## 0. Is there a plan?

If the argument is a path to a `.claude/plans/*.md` file, or a plan matching this
feature exists there, use it — `feature-planner` wrote it for exactly this.

1. Read it fully. Check the folder even when given a description, not a path — the
   user may have planned earlier and forgotten to point at it.
2. `status: draft` → stop. Say what's still unresolved and send them back to
   `feature-planner`. Don't implement a draft.
3. `status: ready` → the plan replaces section 1. Use its `branch:` verbatim. Don't
   re-ask what it already answers.
4. If the code contradicts the plan (it was written a while ago, something moved),
   stop and say so. Don't quietly implement something else.

No plan? Continue to section 1 as normal — planning is optional.

## 1. Understand before touching anything

Ask questions until you can state the requirement back without gaps. Don't start
on a "probably". Typical unknowns worth asking about:

- Ticket number/ID for the branch name — ask only if it seems likely one exists
  and was just omitted; otherwise fall through to `no-ticket`.
- Scope boundary — what's explicitly *not* in this feature.
- Where it lives (route/page/component/API) if the description doesn't pin it down.
- Expected behavior at the edges: empty state, error state, loading, auth.
- Any design/API contract to follow, or is it yours to define.

Use `AskUserQuestion` for choices with a small set of answers, plain questions
otherwise. Batch them — don't drip one question per turn. Once answered, restate
the requirement in 2-3 lines and proceed.

## 2. Branch

1. `git status` first. If the tree is dirty, ask before doing anything — stash or
   commit the existing work, never discard it.
2. Branch off the repo's base branch (`main`, or whatever the repo actually uses —
   check, don't assume), updated first.
3. Name it `feat/TICKET-number/Short-feature-desc`:
   - `TICKET-number` — the real ticket ID (e.g. `PROJ-142`). If there isn't one,
     use `no-ticket` — don't ask, don't invent an ID.
   - `Short-feature-desc` — 2-4 words, hyphenated, from the feature itself.
   - e.g. `feat/PROJ-142/User-avatar-upload`
4. `git checkout -b <name>`.

## 3. Implement

- Everything lands in `src/features/<feature-name>/` — see the Structure section in
  `AGENTS.md`. Name the folder for the domain concept (kebab-case), not the UI shape.
  Extend an existing feature if this belongs to one; only create a new folder for a
  genuinely new domain concept.
- Don't create top-level `components/`, `hooks/`, `utils/`, `constants/`, or
  `types/`, and don't put anything in `src/shared/` unless a second feature already
  needs it.
- Follow `AGENTS.md` conventions. TypeScript strict, no `any`. Zod at any input
  boundary.
- **Do not write tests as part of this skill.** Tests are a separate, later pass —
  even if `AGENTS.md` asks for colocated tests generally, they're out of scope here.
- **Do not commit.** Leave everything in the working tree for review. No
  `git add`, no `git commit`, no push, regardless of how done it looks.
- Keep the diff scoped to the feature — no drive-by refactors.

## 4. Hand off

Report: branch name, files touched, what's left/uncertain. Then stop — the user
reviews, and runs `wrap-it-up` when they're satisfied.

If you worked from a plan: note anything you did differently and why, and flag any
`## Acceptance` item you didn't meet. Don't let the plan and the code silently
disagree.
