# W&B instrumentation in Model Factory

From the project directory, add `wandb` to the same dependency group that runs training. Use the project's package manager and refresh its lockfile. For example, `uv add wandb` adds it to the base dependencies of a uv project. For a named dependency group, use `uv add --group <group> wandb`.

## Transformers Trainer and TRL

Set the following fields on your existing `TrainingArguments` or TRL `SFTConfig`. Use a valid evaluation dataset when enabling evaluation.

```python
from transformers import TrainingArguments

args = TrainingArguments(
    output_dir="outputs",
    report_to=["wandb"],
    logging_strategy="steps",
    logging_steps=1,
    eval_strategy="epoch",
)
```

Pass `args` to the existing Trainer. Use the project's configured output directory. Set `logging_steps=1` for a smoke test, then choose a suitable production cadence. For a smoke test that ends before a full epoch, configure step-based evaluation and set `eval_steps` within the test budget. The Trainer callback creates and writes the W&B run. Remove an extra manual `wandb.init()` if it is only duplicating the callback.

Leave model artifact uploads and gradient watching off for scalar tracking. If the launch environment enables them, set `WANDB_LOG_MODEL=false` and `WANDB_WATCH=false` for the smoke test.

## Custom training loop

Initialize one tracker on the primary process. Convert scalar tensors to Python numbers and use increasing global optimizer steps. Merge values from multiple workers before reading the scalar on rank 0.

```python
import math
import wandb

def train_with_metrics(train_batches, train_step, is_main_process):
    run = wandb.init(project="my-training-project") if is_main_process else None
    try:
        for step, batch in enumerate(train_batches, start=1):
            loss = train_step(batch)
            value = float(loss.detach().item())
            if run is not None and math.isfinite(value):
                run.log({"train/loss": value}, step=step)
    finally:
        if run is not None:
            run.finish()
```

When training and evaluation emit at the same step, combine their values in one call or use the SDK's `commit=False` on intermediate writes and commit once per step.

## Accelerate

Let Accelerate coordinate the logging process. Use a metric reduced across workers when reporting a global training loss.

```python
from accelerate import Accelerator

accelerator = Accelerator(log_with="wandb")

def train_with_metrics(accelerator, train_batches, train_step):
    accelerator.init_trackers("my-training-project")
    try:
        for step, batch in enumerate(train_batches, start=1):
            loss = train_step(batch)
            mean_loss = accelerator.reduce(loss.detach(), reduction="mean")
            accelerator.log({"train/loss": float(mean_loss.item())}, step=step)
    finally:
        accelerator.end_training()
```

In an existing Accelerate project, keep the same `Accelerator` instance that prepares the model, dataloader, and optimizer. Use `gather_for_metrics` when computing whole-dataset evaluation metrics, or reduce the relevant totals and sample counts.

## Inspect runtime configuration without exposing credentials

In the actual worker, this temporary diagnostic prints only the endpoint host, mode, and whether a key is present. Use it when logs suggest the worker is hitting a different endpoint or missing configuration.

```python
import os
from urllib.parse import urlsplit

print(
    "wandb host:", urlsplit(os.getenv("WANDB_BASE_URL", "")).hostname,
    "mode:", os.getenv("WANDB_MODE", "online"),
    "key configured:", bool(os.getenv("WANDB_API_KEY")),
)
```

Once the run is training, verify metrics with `tahuna-mf run metrics --verbose --tail 5 <run_id>`. Use the run's artifact list to verify saved models separately.

## Upstream references

- [Weights & Biases Python SDK logging](https://docs.wandb.ai/models/track/log)
- [Transformers W&B callback](https://huggingface.co/docs/transformers/main/en/main_classes/callback)
- [Accelerate experiment trackers](https://huggingface.co/docs/accelerate/main/usage_guides/tracking)
