# Results — Voting App on AWS

Infrastructure: Terraform in `infra/` (split by concern, local module `infra/modules/service`).
Pipeline: `.github/workflows/deploy.yml` + reusable `.github/workflows/deploy-env.yml`.
Region `eu-north-1`, name prefix `adam`, OIDC role only (no access keys).

## F1 — First push creates dev and prod
- Pushed the pipeline to `main`.
- `checks` → `build` (3 images tagged with the commit SHA) → `deploy dev` → approval → `deploy prod`.
- Both smoke tests and both version checks were green.
- A vote on the dev `vote_url` appeared on `result_url` within seconds.
- Proof: Actions run "Pipeline: deploy dev and prod".

## F2 — Option A = Pizza only in dev
- PR "F2: Pizza in dev" added `option_a = "Pizza"` to `infra/envs/dev.tfvars`.
- `plan (dev)` showed `OPTION_A: "ביבי" -> "Pizza"` in the vote task definition.
- `plan (prod)` did not mention `OPTION_A` (only the image tag changed).
- After merge: dev shows Pizza, prod (after approval) still shows ביבי.

## F3 — New image without downtime
- PR "F3: change vote page text" changed the tip text in `services/vote/templates/index.html`.
- During `deploy dev`, a loop called the vote page every 2 seconds:
  every answer was `200`, old and new versions alternated for about one minute, then only new.
- After approval, `deploy prod` used the same image tag as dev (`69578…`), no rebuild.
- prod shows "Version 2" and still ביבי.

## F4 — A broken version rolls back by itself
- PR "F4: break vote on purpose" added `raise SystemExit(1)` at the top of `services/vote/app.py`.
- ECS tried the new task definition, the circuit breaker rolled back to the previous one.
- `/healthz` on dev answered `200` the whole time.
- `Apply` and `Smoke test` were green, `Version check` was red:
  `task_definition adam-dev-vote:4 -> adam-dev-vote:5`, exit code 2.
- `deploy prod` was skipped (never touched).
- Fixed with a Revert PR.

## F5 — Cleanup
- `terraform destroy` of prod and dev: 43 resources each.
- The bootstrap (state bucket, ECR, OIDC role) is kept until grading, then destroyed.
