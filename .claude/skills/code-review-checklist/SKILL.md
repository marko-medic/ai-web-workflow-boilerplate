---
name: code-review-checklist
description: Repo-specific review pass over the current diff, complementing the general-purpose /code-review command. Use when asked to review changes before commit/PR.
---

# Code review checklist

Run over the current diff (`git diff`), in addition to (not instead of) general
correctness review:

- [ ] Any new env var used? → added to `.env.example`, no real value committed.
- [ ] Any secret/token/key literal in the diff? → reject, flag it.
- [ ] New dependency added? → confirm it's not already covered by an existing one.
- [ ] New logic has a colocated test, **or** is explicitly listed as outstanding for
      `test-writer`. Tests are a separate pass — missing tests straight out of
      `feature`/`fix` are expected, not a finding. Untested *and* unlisted is.
- [ ] External input (API body/query/params, form data) validated at the boundary.
- [ ] No unrelated refactor bundled into this diff.
- [ ] New files live under `src/features/<feature>/` — no new top-level
      `components/`, `hooks/`, `utils/`, `constants/`, `types/`.
- [ ] Anything added to `src/shared/` is used by 2+ features; no feature imports
      another feature's internals.
- [ ] Follows `AGENTS.md` conventions (naming, commit type, file layout).

Report findings as a short list: file, issue, why it matters. Skip anything that
passes — don't narrate what's fine.

## Security

The items above are the always-run, diff-level security pass. They are not an
audit. Escalate to the built-in `/security-review` — don't hand-roll a deeper pass
here — when the diff touches:

- auth, authz, sessions, or tokens
- file upload/download, or anything writing to disk
- SQL/shell/template construction from user input
- CORS, CSP, cookie flags, or redirect targets
- a new dependency with network or filesystem access

Say you're escalating and why, rather than silently going deeper.
