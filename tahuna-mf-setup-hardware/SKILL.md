---
name: tahuna-mf-setup-hardware
description: Initialize a local Python ML project for Model Factory and choose safe compute settings. Use when the task involves installing or logging into the `tahuna-mf` CLI, confirming account/provider readiness, running tahuna-mf init, inspecting project readiness, choosing GPU type/count/volume, configuring data/output paths, controlling setup cost risk, or recovering from no-capacity GPU selection.
---

# Model Factory Setup Hardware

## Goal

Prepare a local Python ML project for Model Factory and choose compute that is likely to fit the job without overspending. Work from the user's ML project directory.

Keep the selected GPU, GPU count, volume size, command, and cleanup path within the user's authorized scope and budget.

## Inspect The Project

Start from the project root:

```bash
pwd
ls
find . -maxdepth 2 -name 'pyproject.toml' -o -name 'uv.lock' -o -name 'tahuna.toml' -o -name 'train.py' -o -name 'inference.py'
```

Look for:

- `pyproject.toml` and `uv.lock`
- a training entrypoint such as `train.py`
- an optional serving entrypoint such as `inference.py`
- a data directory
- an output/model directory
- large local artifacts that should not be synced as code

Do not rewrite the user's training code unless they explicitly ask. If required files are missing, explain the gap and propose the smallest project change needed.

## Install, Auth, and AWS Readiness

Install the CLI when `tahuna-mf` is missing:

```bash
curl -fsSL https://modelfactory.trysecondstate.com/install.sh | bash
```

Then authenticate:

```bash
tahuna-mf login
```

Verify the CLI and auth without launching compute:

```bash
tahuna-mf version
tahuna-mf env list
tahuna-mf gpus list
```

The installer targets the hosted Model Factory platform. For self-hosted use, set `TAHUNA_MF_API_URL` to the deployment URL and `TAHUNA_MF_CONFIG_DIR` to a separate profile directory before logging in. Confirm the target before launching compute.

The deployment operator configures AWS provisioning credentials and networking. Use `tahuna-mf gpus list` to check the available catalog. If AWS provisioning fails, check the selected region, instance availability and quotas, runtime image access, and whether workers can reach the deployment. Keep AWS provisioning credentials out of the training project and runtime environment. Use `tahuna-mf env_vars` for dependencies such as `HF_TOKEN`. Model Factory supplies its runtime and W&B tracking credentials when the worker starts.

## Project Readiness

Before `tahuna-mf init .`, check that the local project can be reasoned about:

```bash
test -f pyproject.toml && sed -n '1,220p' pyproject.toml
test -f uv.lock && echo "uv.lock present"
test -f .gitignore && sed -n '1,220p' .gitignore
```

If the training entrypoint is obvious, compile it when safe:

```bash
uv run python -m py_compile train.py
```

Skip local execution if it would download large models, start a long training run, require secrets, or mutate data. Prefer a compile/import check or the user's documented smoke-test command.

## Initialize

Run setup from the project root:

```bash
tahuna-mf init .
```

During prompts, keep choices aligned with the project:

- choose the detected training file if it is correct
- choose the actual data directory, not the whole repository
- choose the output directory where training writes model artifacts
- choose dependency groups from `pyproject.toml` when present
- leave dependency group empty when the project should use base dependencies

After init, verify:

```bash
test -f tahuna.toml && sed -n '1,220p' tahuna.toml
test -f .tahuna/environment_id && cat .tahuna/environment_id
```

Treat `tahuna.toml` as the source of truth. Treat `.tahuna/` as local state.

## Choose Compute

Use the GPU catalog shown by Model Factory prompts or `tahuna-mf gpus list` as the live source of truth. Do not hardcode catalog availability or pricing.

Pick the smallest GPU class that has enough memory:

- small experiments, CPU-light preprocessing, or smoke tests: choose a cheaper low/mid VRAM GPU from the available catalog
- image models, embeddings, or medium fine-tunes: choose a mid/high VRAM GPU
- LLM fine-tuning, large checkpoints, high context, or multiple workers: choose a high VRAM GPU such as A100/H100 class when available

Prefer one GPU first unless the training code explicitly supports distributed or tensor-parallel execution. Increasing `gpu_count` without code support usually wastes money.

Choose volume size with headroom:

```text
volume_gb >= dataset + base model/cache + dependencies + outputs + 30% headroom
```

Hugging Face model caches and generated artifacts can be larger than the repository itself. If uncertain, choose a larger volume before choosing a larger GPU.

## Cost And Lifecycle Safety

Before choosing paid compute, check for already-running work:

```bash
tahuna-mf run list
tahuna-mf serve list
```

Tell the user that training runs are finite but serves are long-running until stopped. Do not estimate total spend unless Model Factory displays reliable pricing for the selected GPU. When pricing is missing, describe the risk qualitatively and keep the compute choice conservative.

Check these settings before launch:

- selected GPU type
- GPU count
- volume size
- whether the run will be foreground or detached
- whether any existing serves should be stopped first
- command to stop/cancel later

## Capacity Fallback

If Model Factory reports no capacity:

1. Keep the same memory requirement.
2. Select another available GPU with similar or larger VRAM.
3. Avoid retrying the exact GPU type that just failed.
4. Use a fallback within the authorized budget and memory requirement. Resolve any missing constraints before selecting a more expensive GPU.

For a one-off run, GPU overrides can be applied later during training:

```bash
tahuna-mf train --gpu-type "<gpu name>" --gpu-count 1 --volume-gb 80
```

For the default environment config, use Model Factory's environment update flow when available:

```bash
tahuna-mf env update
```

## Finish

End setup with a short handoff:

- auth/provider readiness
- project root
- selected training command
- selected data/output directories
- selected GPU/count/volume
- whether `tahuna.toml` and `.tahuna/environment_id` exist
- any active runs or serves observed
- next command, usually `tahuna-mf sync` or `tahuna-mf train`
