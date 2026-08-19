---
name: audit
description: Read-only sweep for drift and contradictions — docs that no longer match the code, config that can't work, rules one file states and another violates, dead references. Use when asked to review the repo for issues, misalignments, or room for improvement.
---

# Audit

Finds where the repo **contradicts itself**. Distinct from the other checks:

- `full-checker` — does the code build and pass? (runs commands)
- `code-review-checklist` — is this diff okay? (diff-level)
- `audit` — do the docs, config, and rules agree with reality? (whole repo, static)

**Read-only. Fix nothing.** Report, rank, let the user choose. Fixing as you go
turns a survey into an unreviewable diff.

## 1. Read everything first

Actually read it — every `*.md`, every config, every workflow, `package.json`,
`.gitignore`, `.env.example`, `.claude/**`. Don't sample. Drift lives in the file
nobody has opened in months, and a summary won't surface a contradiction between
two files you only skimmed.

## 2. What to look for

**Claims that are false.** Any doc sentence asserting behavior — "CI skips this",
"this is gitignored", "X is optional". Verify each against the actual file. Prose
that was true when written is the most common defect here.

**Config that cannot work.** Trace it concretely, don't eyeball it:
- Workflow/script steps against the scripts that actually exist, including whether
  a stub exits non-zero. A present-but-failing script is not a skipped one.
- Trigger branches against branches that exist.
- `--frozen-lockfile` (or equivalent) against whether a lockfile is committed.
- Referenced paths, files, and env vars against what's on disk.

**Rules one file states and another breaks.** The expensive category. Cross-read
`AGENTS.md` against every skill and agent: where one says *never* and another does
it anyway, the newer decision usually didn't get propagated. Check that a rule
changed mid-stream reached every file that encodes it.

**Dead references.** Skills, agents, commands, files, or scripts named in prose but
deleted or renamed. Grep each name in the registries against what's on disk, both
directions — listed-but-missing and present-but-unlisted.

**Gaps.** Something enforced in one place and nowhere else: a convention with no
check, a check that runs in one context but not the equivalent one, a file that
should be ignored and isn't.

## 3. Verify before reporting

Every finding needs proof you actually ran or read — the file line, the command
output, the resolved path. Anything you couldn't confirm ships as *suspected* and
says why.

No speculative findings, no style opinions, no "consider maybe". If you can't name
what breaks and for whom, drop it.

## 4. Report

One list, ranked by consequence — not by category, not by file order:

1. **Broken** — cannot work as written. Quote the proof.
2. **Misaligned** — docs/rules contradict reality or each other. Name both sides.
3. **Gaps** — missing coverage worth adding.

Per finding: what's wrong, why it matters, the specific fix. Keep each to a few
lines. Skip what passes — no clean-bill-of-health narration.

Close with the two or three worth doing first, and offer to fix them. Don't start.
