---
name: new-component
description: Scaffold a new UI component matching existing repo conventions (no test — test-writer owns that pass). Use when asked to create/add a component.
---

# New component

1. If the name wasn't given, ask.
2. Decide where it goes — see the Structure section in `AGENTS.md`:
   - Belongs to one feature → `src/features/<feature-name>/components/`. This is the
     default; prefer it whenever the component is tied to a domain concept.
   - Design-system primitive a second feature already needs (Button, Input, Modal) →
     `src/shared/components/`.
   - Never create a top-level `components/`.
   If it's unclear which feature owns it, ask rather than dropping it in `shared/`.
3. Find an existing component in that same location and copy its shape: file naming,
   export style (default vs named), styling approach, props typing. If none exists
   yet, use plain function component + TypeScript props interface + named export.
4. Create `ComponentName.tsx` (or the extension the repo already uses).
   **No test file** — tests are a separate pass owned by `test-writer`, so this
   skill stays usable inside `feature`/`fix`, which forbid tests. Note the
   component as outstanding for that pass in your hand-off.
5. If the feature has an `index.ts` public surface and this component is part of it,
   export it there. Don't introduce a barrel the repo doesn't already use.
6. Don't add Storybook, styling library, or state management the repo doesn't
   already have.
