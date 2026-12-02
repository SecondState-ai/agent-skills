---
name: tahuna-mf-train-project
description: Prepare, launch, monitor, and troubleshoot Model Factory training runs from a local Python project. Use when the task involves validating tahuna.toml, smoke-checking project readiness, syncing code/data, setting runtime environment variables, launching tahuna-mf train, monitoring logs/status, inspecting storage/artifacts, controlling compute lifecycle, or debugging failed training runs.
---

# Model Factory Train Project

## Goal

Launch and inspect Model Factory training runs from the project directory. Keep the workflow focused on project files and `tahuna-mf` CLI commands.

Before launch, check that the command, compute settings, output path, and expected provider cost fit the user's request.

## Preflight

Check the project state:

```bash
pwd
test -f tahuna.toml && sed -n '1,220p' tahuna.toml
test -f pyproject.toml && sed -n '1,220p' pyproject.toml
test -f .tahuna/environment_id && cat .tahuna/environment_id
```

If `tahuna.toml` or `.tahuna/environment_id` is missing, use `$tahuna-mf-setup-hardware` first.

Verify the training command in `tahuna.toml`:

- it should run from the project root
- it should be an array of tokens, not a shell string
- it should write artifacts to the configured output directory
- it should not require secrets hardcoded in source files

Check active work before launching more compute:

```bash
tahuna-mf run list
tahuna-mf serve list
```

Check for an existing run for the same task before launching a duplicate. Stop existing runs or serves only within the user's authorized scope.

## Local Smoke Check

Prefer a fast local check before syncing:

```bash
uv run python -m py_compile train.py
```

If the project has a documented smoke-test or dry-run command, use that instead. Avoid starting a full local training run, downloading large models, or printing secrets.

Confirm the training script writes to the same output directory configured in `tahuna.toml`. If the script writes `outputs/adapter` but the config expects `outputs/model`, fix the mismatch before spending compute.

## Runtime Secrets

Use Model Factory env vars for runtime secrets such as model hub tokens:

```bash
tahuna-mf env_vars list
tahuna-mf env_vars set HF_TOKEN=...
tahuna-mf env_vars set --from-file .env.local
```

Do not print secret values in logs or summaries. If using a file, inspect only the variable names unless the user explicitly asks.

The deployment operator configures AWS provisioning credentials. Model Factory injects the tracking endpoint and key on each worker. For instrumentation and missing metrics, use `$tahuna-mf-track-metrics`.

## Sync

Sync before training when the user wants to confirm what will be uploaded:

```bash
tahuna-mf sync
```

Remember:

- `tahuna-mf train` auto-syncs code and data before creating a run
- `tahuna-mf sync code` uploads code only
- `tahuna-mf sync data` uploads the configured data directory only
- local output directories are excluded from local-to-remote sync
- generated training artifacts are uploaded from the machine after the run

Use storage/data commands for existing uploaded data:

```bash
tahuna-mf data list
tahuna-mf data show <data_id>
```

If the data directory is huge or wrong, stop and fix `tahuna.toml` before syncing. Ensure `.gitignore` excludes local caches and large generated files that are not meant to be code.

Never sync secrets as files. Use `tahuna-mf env_vars` for runtime secrets.

## Launch

Foreground run:

```bash
tahuna-mf train
```

Detached run:

```bash
tahuna-mf train -d
```

One-off compute override:

```bash
tahuna-mf train --gpu-type "<gpu name>" --gpu-count 1 --volume-gb 80
```

Use one GPU unless the user's training code is known to support multi-GPU execution.

For a small smoke run that should release compute at completion, use `tahuna-mf train --no-keep-warm` with the smallest viable GPU.

Warm compute for fast iteration:

```bash
tahuna-mf train --keep-warm-minutes 10
tahuna-mf sync
tahuna-mf train --warm
```

Warm compute is owned by the backend environment, not by `.tahuna/`. One environment has one current warm compute session. `tahuna-mf train --warm` attaches only to that canonical session and does not silently fall back to a cold run.

Keep these constraints explicit:

- code/data changes are fine; sync them before `--warm`
- runtime spec changes stale the warm session and schedule it for termination
- runtime spec means GPU type/count, volume, framework, framework version, Python version, and image
- do not combine `--warm` with GPU or volume overrides
- if warm compute is stale, start a new `--keep-warm-minutes` run
- if warm compute is busy, wait or ask whether to cancel/monitor the active run

## Monitor

Use run commands after launch:

```bash
tahuna-mf run list
tahuna-mf run show <run_id>
tahuna-mf run logs <run_id>
tahuna-mf run watch <run_id>
tahuna-mf run metrics --metric eval/loss --tail 5 <run_id>
```

Replace `eval/loss` with the metric key shown in the dashboard or in `recent_metrics` from `tahuna-mf run logs --verbose <run_id>`.

To stop active work:

```bash
tahuna-mf run cancel <run_id>
tahuna-mf run cancel <run_id> --force
```

Use force only when graceful cancellation is stuck or the user accepts that artifacts may not be saved.

For debugging, gather:

- run ID
- status
- recent logs
- selected GPU/count/volume
- training command
- output directory

Do not assume a run failed just because logs are quiet during dependency install or model download. Inspect status and logs together.

## Artifacts

After completion:

```bash
tahuna-mf run show <run_id>
```

Confirm that expected model files are present under the configured output directory and surfaced on the run. Use this path later for serving, for example:

```bash
tahuna-mf serve create --from-run <run_id> --model-path outputs/model
```

If the run completed but expected artifacts are missing, inspect the training script's output path and update either the script or `tahuna.toml` so they match.

For storage cleanup or browsing beyond the CLI surface, use the Model Factory dashboard Storage view. Do not delete run artifacts unless the user explicitly asks.

## Troubleshooting

Use these first checks:

- authentication failure: run `tahuna-mf login`
- missing environment: run `tahuna-mf init .`
- no synced code: run `tahuna-mf sync`
- no GPU capacity: choose another GPU with similar or larger VRAM
- missing dependency: update `pyproject.toml`, lock dependencies, and rerun
- missing secret: set it with `tahuna-mf env_vars set`
- out of disk: increase volume before increasing GPU
- out of memory: choose a GPU with more VRAM, reduce batch size, or use a smaller model
- AWS provisioning failure: check the GPU catalog and have the deployment operator verify region, quota, credentials, and networking
- quiet startup: check whether dependencies or model weights are still installing/downloading
- artifact mismatch: align `tahuna.toml` output directory with the script's actual output path
- stale active compute: cancel active runs or stop unneeded serves

## Cleanup And Handoff

End with:

- run ID and status
- command used
- selected GPU/count/volume
- artifact path to serve
- relevant logs or error summary
- cleanup command if the run is still active
- next step, usually `$tahuna-mf-serve-model` for completed model artifacts
