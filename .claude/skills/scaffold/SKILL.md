---
name: scaffold
description: Inventory the repo's dev tooling and add/configure whatever's missing (ESLint, Prettier, Husky, lint-staged, TypeScript strict, etc.), matching what the framework needs. Use when asked to scaffold, bootstrap, or set up project tooling.
---

# Scaffold

1. Inventory what already exists — don't assume:
   - `package.json` devDependencies + scripts
   - `.eslintrc*` / `eslint.config.*`
   - `.prettierrc*` / `prettier` key in `package.json`
   - `.husky/` + `prepare` script
   - `lint-staged` config (file or `package.json` key)
   - `tsconfig.json` (`strict: true` present?)
2. Detect the framework (from deps / dir layout) so configs match it (e.g. Next.js
   ESLint config vs plain `@typescript-eslint`, React vs none).
3. List the gaps to the user and confirm before installing — this touches
   `package.json`, the lockfile, and (for Husky) git hooks, so don't run installs
   silently.
4. Add only what's missing, standard order (skip any step already covered):
   - TypeScript strict mode if `tsconfig.json` lacks it.
   - ESLint (flat config) + framework plugin, matching the framework detected.
   - Prettier + `eslint-config-prettier` so lint/format don't fight.
   - Husky (`pnpm dlx husky init`) + `prepare` script.
   - lint-staged wired to the Husky `pre-commit` hook — run lint+format only on
     staged files.
5. Wire `package.json` scripts (`lint`, `format`, `typecheck`, and `dev`/`build`/
   `test` once the framework and runner exist) to the real commands. `scripts` is
   empty by design until then — never add a stub that exits non-zero, since CI runs
   `pnpm run --if-present` and a present-but-failing script turns it red.
6. Never overwrite an existing config file's rules — extend/merge, or ask if a
   real conflict exists (e.g. repo's ESLint rules contradict Prettier defaults).
7. Update `AGENTS.md`'s Commands section to match the real scripts now in place.
8. Run the new `lint`/`typecheck`/`format` once after setup to confirm they pass
   on the current codebase before calling it done.
