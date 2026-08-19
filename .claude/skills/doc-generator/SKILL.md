---
name: doc-generator
description: Write up the current work as a PR description, a JIRA comment, or a docs/ markdown file. Takes one argument — PR, JIRA, or MD. Use when asked to document, write up, or describe what changed.
argument-hint: PR | JIRA | MD
---

# Doc generator

Takes exactly one argument: `PR`, `JIRA`, or `MD` (case-insensitive).

- No argument → ask which of the three. Don't guess.
- Anything else (`confluence`, `slack`, `notion`, …) → say it's not one of the three
  and ask. Don't improvise a fourth format.

## Gather first — same for all three

Never write from memory of the conversation. Read the actual state:

1. `git status`, `git diff` (staged + unstaged), and `git log <base>..HEAD` for
   commits on this branch.
2. Branch name — it carries the ticket ID (`feat/PROJ-142/...`).
3. Read the changed files where the diff alone doesn't explain the *why*.

If there's nothing to describe (clean tree, no branch commits), say so and stop.

## Rules for all three

Short and concise. The reader is a busy colleague, not a compliance audit.

- Lead with *why*, not a file-by-file walkthrough — the diff already lists files.
- No invented context: no ticket IDs, dates, reviewer names, metrics, or "as
  discussed" you can't source from the branch, the diff, or the user.
- Don't claim tests pass unless you ran them. `feature`/`fix` skip tests by design,
  so the honest line is usually "tests not included — separate pass".
- Note anything intentionally left out or worth a follow-up.
- No emoji, no filler openers ("This PR aims to…"), no restating the title.

## PR

```markdown
## Summary
1-3 bullets. What changed and why. No file list.

## Test plan
- [ ] Checklist a reviewer can actually run
```

Add `## Notes` only if there's a real caveat (migration, breaking change, follow-up).
Skip it otherwise. Print it to the conversation — don't push or open a PR here;
that's `wrap-it-up`'s job.

## JIRA

A comment on an existing ticket, not a ticket description. Assume the reader knows
the ticket — don't restate the requirement back at them.

- 2-4 lines of plain prose, or a few bullets. No headings.
- What was done, anything that changed the approach, what's left.
- Reference the branch name so it's traceable.
- Jira markup, not GitHub markdown: `*bold*`, `{{code}}`, `-` bullets.

Print it for the user to paste. You have no Jira access — never claim it was posted.

## MD

A file in `docs/`, created if the folder doesn't exist.

- Filename: kebab-case, named for the subject (`docs/auth-flow.md`) — not
  `docs/changes.md` or a dated filename.
- **Check `docs/` for an existing file on this subject first.** Update it rather
  than adding a near-duplicate.
- Structure: one-line summary → context/why → how it works → gotchas. Only the
  sections that carry content; don't pad with empty headings.
- Document the design and the *why*, not the diff. A changelog entry belongs in
  git history, not in `docs/`.
- Link to real files as relative paths; verify each path exists before writing it.
- Keep it under a screen unless the subject genuinely needs more.

Tell the user the path when done.
