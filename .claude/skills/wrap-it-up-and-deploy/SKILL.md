---
name: wrap-it-up-and-deploy
description: Everything wrap-it-up does (stage, commit, push, summary), then find the repo's deploy mechanism and run it after confirming. Use when the user says to ship, release, or commit and deploy.
---

# Wrap it up and deploy

## 1. Commit and push

Do everything in the `wrap-it-up` skill first — same staging rules, same
conventional commit, same push guards. Read it and follow it; don't reimplement it
here. Hold the summary until the end.

If any of it stops (dirty unrelated diff, push to base branch, no remote, rejected
push), **stop there**. Don't deploy work that isn't pushed.

## 2. Find the deploy mechanism

Look, don't assume — this repo may have none:

- `package.json` scripts: `deploy`, `release`, `publish`, `ship`, or similar.
- `.github/workflows/*.yml` — is deploy triggered by the push you just made, by a
  tag, or by manual `workflow_dispatch`?
- Platform config: `vercel.json`, `netlify.toml`, `fly.toml`, `Dockerfile` +
  compose, `Procfile`, `serverless.yml`, IaC dirs (`terraform/`, `cdk/`).
- Deploy scripts: `scripts/deploy*`, `Makefile` targets, `bin/deploy`.
- `README.md` / `AGENTS.md` deploy section — often the only place the real
  procedure is written down.

Report what you found. **If you find nothing, say so and stop** — don't invent a
deploy path, don't `vercel deploy` a repo that never asked for it.

## 3. Confirm before deploying

Deploying is outward-facing and hard to undo. Always show, and get an explicit
go-ahead:

- The exact command you're about to run.
- Which environment it hits (prod? staging? can you actually tell? if not, say
  you can't).
- Whether it's already happening on its own — if CI deploys on push to this
  branch, the deploy is running; don't fire a second one. Report the run instead.

Approval to commit and push is **not** approval to deploy. Ask, unless the user
already said to deploy without stopping in this session.

## 4. Deploy

1. Run the repo's own deploy command — the one that exists, not one you prefer.
2. Run build/typecheck/lint first only if the deploy path doesn't already, and
   don't deploy over a failing build.
3. Stream the output. If it fails, stop and report — no retrying with different
   flags, no falling back to a second deploy method.
4. Never touch production secrets/env vars to make a deploy work. If one is
   missing, that's a stop-and-report.

## 5. Summary

The `wrap-it-up` summary, plus:

- Deploy command run, and where it went.
- Result: succeeded, failed (with the actual error), or handed off to CI.
- Deployment/run URL if one was printed.
- Rollback command, if the platform has an obvious one.
