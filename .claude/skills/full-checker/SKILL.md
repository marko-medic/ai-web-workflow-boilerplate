---
name: full-checker
description: Full-codebase health check — runs lint, typecheck, build and the whole test suite, and dispatches the structure and type auditors in parallel, then reports one consolidated verdict. Use before a PR or release, after a big merge, or when asked to check everything.
---

# Full checker

Whole-codebase, not diff-level. (For the current diff before a commit, use
`code-review-checklist` instead — it's much cheaper.)

**Read-only. Fix nothing.** This is a verdict, not a cleanup pass. Anything you fix
mid-run invalidates the results you're reporting.

## 1. Dispatch the auditors first (background)

They're the slow part and independent of everything else, so start them before the
commands so they run while the suite does. Both are read-only — launch in one block:

- `structure-auditor` — feature-first violations
- `type-auditor` — `any`, unsafe casts, unvalidated input

Don't wait on them yet. Never guess or pre-write their findings — if they haven't
reported by the time you write up, say they're still running.

## 2. Run the real commands

In order, from `package.json`:

1. `pnpm install --frozen-lockfile` — only if `node_modules` is missing or the
   lockfile changed. Skip otherwise.
2. `pnpm lint`
3. `pnpm typecheck`
4. `pnpm build`
5. `pnpm test` — the whole suite, no filters, no `-t`, no bail.

Rules:

- **Absent is not a pass.** Scripts may not exist yet — `package.json` ships with
  an empty `scripts` block on purpose (stubs that exit 1 would turn CI red). A
  missing script is *not wired up*: report it as a gap, never as a failure, never
  as a pass. Same for any stub that only echoes a TODO.
- Don't stop at the first red. Run all of them; a lint error shouldn't hide a broken
  build. Only skip a step whose prerequisite genuinely didn't produce output.
- Capture real output. Quote the actual error lines — never paraphrase a failure or
  summarize a stack trace you didn't read.
- Note the test count and any skipped/todo tests. A suite that passes because
  everything in it is skipped is a finding.

## 3. Extra sweeps

Cheap, and nothing else covers them:

- Secrets: any key/token/credential literal committed anywhere in the tree.
- Env drift: vars read in code but missing from `.env.example`, and vice versa.
- Deps: anything in `package.json` nothing imports; two libs doing one job.

## 4. Consolidate

Collect the auditors' reports, then write **one** verdict — not four stacked ones.

Lead with a one-line status: green, or the count of blocking failures. Then:

- **Blocking** — build/lint/typecheck/test failures, secrets, unvalidated input.
  With the real error text and the file:line.
- **Should fix** — structural violations, type holes, env drift.
- **Not wired up** — stub scripts, missing tooling, absent coverage. Distinct from
  failures; this is the "you never set it up" bucket.

Then stop. Don't fix, don't offer to fix everything at once — let the user pick.

**Report honestly.** If the suite failed, lead with that. If you skipped a step, say
which and why. Don't call it green because most of it was.
