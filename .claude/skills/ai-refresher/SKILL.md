---
name: ai-refresher
description: Scan the codebase and refresh AGENTS.md (and any AI tool files that import/mirror it) so stale sections match current reality. Use when asked to update/refresh/sync the AI instructions, or when AGENTS.md/CLAUDE.md look out of date vs the code.
---

# AI refresher

1. Read `AGENTS.md` fully — it's canonical. Note every placeholder/TODO and every
   claim that could go stale (framework, commands, dir layout, conventions).
2. Inspect actual state:
   - `package.json` scripts → real `dev`/`build`/`lint`/`typecheck`/`test` commands.
     Skip any still stubbed as `TODO`/`exit 1`.
   - Framework/deps → what's actually installed, not assumed.
   - Dir layout → real entry points and structure, one paragraph worth.
   - Test setup → colocated or separate, what runner.
   - `.env.example` → matches `.gitignore`d `.env` vars actually referenced in code.
   - Lint/format config files present → confirms "formatting is source of truth" still holds.
3. Find other AI tool files that import or duplicate AGENTS.md (`CLAUDE.md`,
   `.cursorrules`, `.github/copilot-instructions.md`, etc. — check what exists,
   don't assume). If a file just does `@AGENTS.md`-style import, leave it alone.
   If one hand-duplicates content, update it to match rather than letting it drift.
4. Edit `AGENTS.md` in place, section by section:
   - Only change what the scan actually contradicts or fills in (e.g. a placeholder
     command now has a real implementation, a framework was chosen, a new convention
     is visibly enforced by config).
   - Don't invent conventions from a single example — only record patterns that
     repeat, or explicit config (linter rules, tsconfig strictness, etc.).
   - Preserve sections that are still accurate and still placeholders that are
     still genuinely unfilled (e.g. framework not yet chosen).
5. Show the user a summary of what changed and why before considering the task
   done — this is a doc edit, not code, but stale instructions mislead every
   future session, so don't silently under- or over-write.
