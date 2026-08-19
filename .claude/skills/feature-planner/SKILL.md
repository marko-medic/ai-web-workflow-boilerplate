---
name: feature-planner
description: Think a feature through before building it — explore the code, grill the user until every ambiguity is resolved, then write a plan file that /feature implements from. Use when asked to plan, scope, or design a feature, or before starting anything non-trivial.
argument-hint: <description of the feature>
---

# Feature planner

Produces a plan file. Writes **no** implementation code, creates no branch.

Pairs with `feature`, which reads the file this produces. Skip this for a one-file
change — go straight to `feature`.

## 1. Explore before asking

Read the code first so your questions are informed. Don't ask what you could look up.

- Does part of this already exist? Which feature folder owns this area?
- What's the established pattern for the pieces involved (data fetching, forms,
  auth, error handling)?
- What actually constrains the approach — framework, existing schema, deps present?

Report what you found in a few lines before moving on.

## 2. Grill the user until the ambiguity is gone

This is the point of the skill. **Keep asking until nothing material is unresolved
— multiple rounds, not one polite batch.** A plan built on a guess is worse than no
plan, because the guess becomes invisible once it's written down.

Do not move on while you're still reaching for words like *probably*, *presumably*,
*I'll assume*, *something like*, or *for now*. Each one is a question you haven't
asked yet.

Batch per round (3-4 questions, `AskUserQuestion` where answers are a small set,
prose otherwise), then read the answers and **ask the follow-ups they open up**. An
answer that raises a new unknown is progress, not a reason to stop. Expect two or
three rounds on anything non-trivial.

Push back on vague answers. "Handle errors properly", "make it fast", "the usual
auth" are not answers — ask what specifically, and what happens in the bad case.

Ambiguity smells, each worth a question:

- A noun you can't point to in the codebase or a schema.
- A verb hiding a decision — "sync", "validate", "handle", "process".
- Any plural: how many, paginated, what's the cap, what at zero.
- "Just like X" — how far does the analogy actually go?
- Silence on failure: what the user sees when it breaks, and what's retried.
- Scope boundary — what's explicitly *not* in this feature.
- Data: what's persisted, where it lives, what shape, who owns it.
- States: empty, loading, error, unauthorized, offline, concurrent edit.
- Permissions — who can do this, and what happens when someone who can't, tries.
- Contract: existing API to follow, or yours to design.
- Migration/backfill for anything touching existing data.

Two things not to do: don't ask what the codebase already answers (that's step 1),
and don't drip one question per turn. Where a sensible default exists, propose it
as a default and let the user veto — that's faster than an open question, and still
surfaces the decision.

Stop when you can state the whole feature back with no gaps and the user confirms
it. Say plainly that you're done asking.

## 3. Agree on the approach

State the approach in a few lines *before* writing the file. If there's a real fork
(two viable designs with different tradeoffs), present both with a recommendation —
don't silently pick.

Iterate until the user agrees. This is the part worth spending time on.

## 4. Write the plan

Path: `.claude/plans/<ticket>-<short-desc>.md`, kebab-case
(`.claude/plans/PROJ-142-user-avatar-upload.md`; `no-ticket-` prefix if there's no
ticket). Check the folder first — update the existing plan rather than adding a
near-duplicate.

```markdown
---
feature: user-avatar-upload
ticket: PROJ-142
branch: feat/PROJ-142/User-avatar-upload
status: ready
---

## Problem
Why this exists. 2-3 lines.

## Scope
In: bullets.
Out: bullets — the boundary matters more than the inclusions.

## Approach
The design and *why*, including options rejected and the reason.

## Files
Paths to add/change under `src/features/<feature>/`, one line each on its role.

## Acceptance
Checklist. Observable behavior, not implementation steps.

## Risks / open questions
Anything unresolved. Empty is a valid answer.

## Tests (deferred)
What test-writer should cover later. `feature` does not write these.
```

`status: draft` while anything material is unresolved; `ready` only once the user
has agreed to the approach. `feature` refuses to implement a draft.

Keep it tight — a page. A plan nobody reads is worse than no plan.

## 5. Hand off

Give the path and the exact next command: `/feature <plan-path>`. Then stop.
