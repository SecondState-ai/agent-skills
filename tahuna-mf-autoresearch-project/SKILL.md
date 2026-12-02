---
name: tahuna-mf-autoresearch-project
description: Run bounded Model Factory Auto-Research loops from a local Model Factory project. Use when the user asks to start or resume autoresearch, iterate from a program.md brief, make tracked-file candidate patches, call tahuna-mf research run --resume with --trial-title, inspect Dashboard Hillclimb or tahuna-mf research graph, or stop on budget/time/inconclusive limits.
---

# Model Factory Autoresearch Project

## Quick start

From the Model Factory project root, inspect the project and brief before any paid compute:

```bash
pwd
test -f tahuna.toml && sed -n '1,220p' tahuna.toml
test -f .tahuna/environment_id && cat .tahuna/environment_id
test -f program.md && sed -n '1,260p' program.md
git status --short
```

If `tahuna.toml` or `.tahuna/environment_id` is missing, use `$tahuna-mf-setup-hardware` first. If `program.md` is missing, ask for the objective, editable scope, metric, direction, and budget before creating one.

Start a session only after the objective, metric, direction, budget, editable paths, and expected wall-clock duration are clear:

```bash
tahuna-mf research run \
  --program program.md \
  --metric final:<metric> \
  --minimize \
  --max-trials <n> \
  --max-spend-usd <usd> \
  --max-trial-minutes <minutes> \
  --editable <path>
```

Use `--maximize` when higher metric values are better. The `tahuna-mf` CLI runs and records each trial. The agent proposes and applies the candidate changes.

When the user is authenticated, the CLI best-effort syncs the session snapshot to Model Factory after local session saves. The local `.tahuna/research/<session-id>.json` file remains the resume source of truth; the synced backend metadata is for Dashboard Hillclimb visibility.

## Warm compute

Auto-Research is ready to reuse warm Model Factory compute when every trial keeps the same runtime spec and only changes tracked code inside the editable allowlist.

Before starting a long loop, prefer one explicit warm baseline run when the user accepts the cost:

```bash
tahuna-mf research run \
  --program program.md \
  --metric final:<metric> \
  --minimize \
  --max-trials <n> \
  --max-spend-usd <usd> \
  --max-trial-minutes <minutes> \
  --keep-warm-minutes <warm-minutes> \
  --editable <path>
```

The baseline run starts the warm compute session. Subsequent `tahuna-mf research run --resume <session-id> --trial-title "<short label>"` trials reuse the environment's current warm compute session. The canonical link is backend-owned by the Model Factory environment; do not look for a session in `.tahuna/`.

Warm compute constraints:

- keep the same environment runtime spec for the whole session
- do not edit `tahuna.toml` runtime fields unless the user explicitly agrees to stale and replace the warm session
- do not change GPU type/count, volume, framework, framework version, Python version, or image
- changing tracked code and synced data is fine
- run only one trial at a time per warm environment
- if warm compute is stale or busy, stop and report it; do not silently fall back to cold ephemeral compute

If a trial requires a runtime spec change, treat it as a new compute decision: explain that the current warm session will be terminated and ask before continuing.

## Session workflow

1. Read `program.md` and `.tahuna/research/<session-id>.json`.
2. Confirm the session status is `awaiting_patch` before editing. Stop if it is `budget_exhausted`, `running`, `running_trial`, or `failed`.
3. Re-read the editable allowlist, metric name, direction, baseline value, incumbent value, prior trial labels, and recent inconclusive reasons.
4. Make one coherent tracked-file candidate patch inside the editable allowlist.
5. Do not add untracked files. Current Model Factory Auto-Research only supports tracked-file candidate patches.
6. Preserve the runtime spec unless the user explicitly approves replacing warm compute.
7. Run cheap local validation when it is obvious and safe for the project.
8. Verify the diff scope:

```bash
git diff --name-only
git status --short
```

9. Choose a short, human-readable trial title that describes the candidate patch. Prefer labels such as `add 5% warmup`, `lower lr to 5e-5`, or `rank 16 lora`, not generic labels like `trial 3`.
10. Resume exactly one trial:

```bash
tahuna-mf research run --resume <session-id> --trial-title "<short label>"
```

11. After the trial, inspect the updated session JSON and regenerate the graph when useful:

```bash
tahuna-mf research graph <session-id>
```

The default graph path is `.tahuna/research/<session-id>/progress.svg`. It shows the baseline, accepted trials, rejected trials, inconclusive trials, and running best line.

The Dashboard Hillclimb view reads synced research metadata when available. Use it to compare all baseline/trial points, latest/final values, verdicts, and the running-best line. If a session was created before backend sync existed, the dashboard may fall back to run-name inference and have less readable labels.

## Loop rules

- Loop only for the user-requested wall-clock duration, for example 2 hours.
- Let Model Factory decide accept, reject, or inconclusive. Do not implement a separate scorer or local ledger.
- Preserve the exact metric key emitted by the baseline. For W&B and Transformers this may be `eval/loss`, so use `--metric final:eval/loss` after confirming the key in `recent_metrics` from `tahuna-mf run logs --verbose <run_id>`. Use `$tahuna-mf-track-metrics` if the baseline is missing the metric.
- Always pass `--trial-title` on resume so the Dashboard graph and table have readable experiment labels.
- Never edit outside the session editable allowlist.
- Never change provider credentials, runtime secrets, lockfiles, or data files unless the user explicitly expands scope.
- Never change `tahuna.toml` runtime fields during warm Auto-Research unless the user explicitly accepts replacing the warm session.
- Stop after repeated inconclusive failures, especially repeated missing metrics, sync failures, timeouts, or candidate patches with no tracked diff.
- Stop immediately when the session status becomes `budget_exhausted`.

## Candidate patch guidance

Prefer narrow hypotheses that can be evaluated by one Model Factory trial:

- tune learning rate, warmup, batch size, sequence length, LoRA rank, alpha, or dropout
- adjust one training-loop behavior at a time
- simplify or correct metric logging without changing the objective
- keep edits small enough to understand from `git diff`

Avoid broad rewrites, multi-file migrations, new dependencies, untracked files, or changes that make rejected/inconclusive patch restore ambiguous.

## Handoff

End with:

- session id
- baseline run id and value
- best accepted run id and metric value
- current session status
- trial count by label: accepted, rejected, inconclusive
- graph path
- Dashboard Hillclimb status when synced metadata is available
- files changed in the best accepted patch
- remaining wall-clock or budget constraints
- recommended next hypotheses
