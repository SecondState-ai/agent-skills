---
name: tahuna-mf-track-metrics
description: Capture and troubleshoot Weights & Biases (W&B) training metrics in Second State Model Factory. Use when enabling model training telemetry, instrumenting a PyTorch loop or a Transformers, TRL, or Accelerate project, diagnosing missing loss or evaluation charts, or verifying that a metric is available to Auto-Research.
---

# Track Model Factory Training Metrics with W&B

## How it works

The W&B Python SDK sends the training metrics your code emits. Model Factory gives each worker a tracking endpoint and a runtime key through `WANDB_BASE_URL` and `WANDB_API_KEY`, then stores supported numeric metrics on the Model Factory run. Use the injected settings for Model Factory tracking. W&B Cloud accounts, `wandb login`, and personal API keys are unnecessary for this path. Use `tahuna-mf login` to authenticate the CLI separately.

Model Factory captures numeric history and summary data plus supported run metadata and configuration files. Save checkpoints and other deliverables under the `[project].output_dir` configured in `tahuna.toml` for artifact sync.

## Instrument the active entrypoint

1. Read the training command and dependency group in `tahuna.toml`. Check that the selected Python environment has `wandb` in its declared dependencies and update the lockfile when adding it.
2. Follow the actual training path and choose one logging owner.
   - Transformers Trainer or TRL SFTTrainer. Set `report_to=["wandb"]` in the training config and let the callback initialize the run. Enable logging and evaluation with a cadence the smoke run will reach.
   - Accelerate. Use `Accelerator(log_with="wandb")`, `init_trackers`, `accelerator.log`, and `end_training`. Reduce metrics across ranks before logging aggregate values.
   - Custom PyTorch or another loop. Initialize one run on the primary process, log finite scalar numbers at increasing optimizer steps, and finish the run on normal exit.
3. Preserve stable metric names and step numbers. Emit at least one training point and one evaluation point when evaluation is part of the task. Avoid underscore-prefixed metric names. Keep gradient watching, media logging, and W&B artifact uploads off for the scalar smoke test.

See [instrumentation examples](references/instrumentation.md) for all three paths.

## Verify the run

Use an existing run when available. For a requested smoke test, use a small workload that still reaches the logging and evaluation steps:

```bash
tahuna-mf train --no-keep-warm
tahuna-mf run logs --tail 100 <run_id>
tahuna-mf run logs --verbose <run_id>
tahuna-mf run metrics --metric train/loss eval/loss --tail 5 <run_id>
```

Discover metric names in the dashboard or in `recent_metrics` from the verbose logs. Check for `source: "wandb"` there. Trainer commonly reports `train/loss` and `eval/loss`. The `run metrics` command requires at least one named metric. A console loss line alone only confirms stdout logging. Use the exact captured key for Auto-Research, for example `--metric final:eval/loss`.

## Diagnose an empty chart

- Confirm the run reached training. Check its status and logs for provisioning, dependency install, import, or dataset errors.
- Use `tahuna-mf env_vars list` to inspect override names on the linked environment. Check whether `WANDB_BASE_URL`, `WANDB_API_KEY`, or `WANDB_MODE` are overridden. Inspect project dotenv loading, tracker settings, and launcher env forwarding. Preserve deliberate W&B Cloud settings unless the user asks to switch that project to Model Factory tracking.
- Check for `WANDB_MODE=offline` or `disabled`, `WANDB_DISABLED` in older integrations, `report_to="none"`, or evaluation disabled by the training config.
- Verify that logging happens before the job exits, values are finite scalars instead of tensors or nested structures, and step numbers increase. In distributed training, check for a single logger and aggregate metrics across workers.
- For W&B authentication or connection errors, check the endpoint host, the presence of the key, and the worker's network route to the deployment. Never print the key. For self-hosted workers, verify that the runtime URL is reachable from the worker.
- Check for a graceful tracker finish. If history is still missing, report the exact run ID, SDK and framework versions, integration type, and first relevant error with secrets removed.
