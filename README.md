# ai-web-boilerplate

AI-agent tooling layer for web app projects. No app code included — drop in your
framework (Next.js, Vite, etc.) and run `/scaffold` to wire up the tooling.

## Instructions

- `AGENTS.md` — canonical agent instructions (structure, conventions, security, agent
  behavior). Read natively by Codex, Cursor, and other AGENTS.md-aware tools. **This is
  the file to edit.**
- `CLAUDE.md` — short Claude Code entry point. Imports `AGENTS.md` via `@AGENTS.md`
  and adds Claude-only rules (terse output, skill/agent registry).

## Code structure

Feature-first, not type-first: code lives in `src/features/<feature-name>/`, with
`src/shared/` only for things a second feature actually needs. There is no top-level
`components/`, `hooks/`, `utils/`, or `constants/`. Full rules in `AGENTS.md`.

## Skills

`.claude/skills/` — Claude Code slash commands, usable as manual checklists by any
other agent.

| Skill | Purpose |
| --- | --- |
| `feature-planner <desc>` | Grill out the ambiguity, write a plan to `.claude/plans/` |
| `feature <desc\|plan>` | Branch `feat/TICKET/desc`, implement — no commit, no tests |
| `fix <desc>` | Same for a bugfix; root cause first; can stay on the current branch |
| `new-component` | Scaffold a component into the right feature folder |
| `add-api-route` | Scaffold a route/handler with Zod validation |
| `wrap-it-up` | Stage, conventional commit, push, short summary |
| `wrap-it-up-and-deploy` | Same, then find and run the deploy path (asks first) |
| `code-review-checklist` | Repo-specific pass over the current diff |
| `full-checker` | Whole-repo: lint/typecheck/build/tests + both auditors |
| `audit` | Read-only drift sweep: docs vs reality, self-contradictions, dead refs |
| `doc-generator <PR\|JIRA\|MD>` | Write the current work up in one of three formats |
| `scaffold` | Add missing dev tooling (ESLint, Prettier, Husky, lint-staged) |
| `ai-refresher` | Rescan the codebase, update `AGENTS.md`/`CLAUDE.md` where stale |

Typical flow: `feature-planner` → `feature` → review → `test-writer` → `wrap-it-up`.

## Subagents

`.claude/agents/` — run in their own context and report back.

- `test-writer` — writes the colocated tests `feature`/`fix` skip. **Tests are a
  separate pass**; this agent owns it.
- `structure-auditor` — read-only sweep for feature-first violations.
- `type-auditor` — read-only sweep for `any`, unsafe casts, unvalidated input.

## Guardrails

`.claude/settings.json` holds two, both enforced by the harness rather than by
convention:

- **`.env` files are unwritable.** `.env.example` stays editable on purpose — deny
  rules beat allow rules, so the secret-bearing names are enumerated rather than
  globbed.
- **A `PreToolUse` hook blocks writes** into top-level `src/components/`, `utils/`,
  `lib/`, etc., pointing you at the feature folder instead. It guards `Write`/`Edit`
  only — `mkdir` via Bash slips past, so `structure-auditor` is the backstop.

`.claude/settings.local.json` is gitignored for personal overrides.

## Setup

```
pnpm install
cp .env.example .env
```

Then add your framework and run `/scaffold`.

`package.json` ships with an **empty `scripts` block on purpose**. CI runs
`pnpm run --if-present`, which skips a script only when it is *absent* — a stub that
exits non-zero would turn CI red rather than being skipped. `/scaffold` adds the real
scripts.

## CI

`.github/workflows/ci.yml` runs lint, typecheck, build, and test on push to
`main`/`master` and on every PR. Each step is skipped while its script is absent, so
CI is green before you've added a framework. `--frozen-lockfile` is applied only once
`pnpm-lock.yaml` is committed.

## Adding this to an existing repo

Copy `AGENTS.md`, `CLAUDE.md`, and `.claude/` in; merge `AGENTS.md`'s conventions
with your existing docs rather than overwriting. Then run `/audit` to catch anything
that contradicts what's already there.

## Why AGENTS.md + CLAUDE.md

One canonical instructions file (`AGENTS.md`) avoids drift between tools. `CLAUDE.md`
stays a thin pointer plus whatever is genuinely Claude-specific.
