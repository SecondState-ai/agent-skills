---
name: tahuna-mf-serve-model
description: Deploy trained model artifacts as Model Factory serves and operate long-running inference compute. Use when the task involves configuring inference.py or serve settings, choosing a run artifact or storage prefix, creating tahuna-mf serve deployments, preparing API-key-authenticated inference calls, monitoring serve status/logs, controlling serving cost, or stopping a running serve.
---

# Model Factory Serve Model

## Goal

Turn a trained model artifact into a Model Factory serve from the project directory using the `tahuna-mf` CLI.

Before starting a serve, verify that the artifact, compute settings, and expected duration fit the user's request. Include the stop command in the handoff.

## Preflight

Check the project and model source:

```bash
pwd
test -f tahuna.toml && sed -n '1,260p' tahuna.toml
test -f inference.py && sed -n '1,220p' inference.py
tahuna-mf run list
tahuna-mf serve list
```

If the user wants to serve a completed training run, identify:

- run ID
- artifact path inside the run output, such as `outputs/model` or `outputs/adapter`
- whether `inference.py` expects `TAHUNA_MODEL_ROOT`

If the user wants to serve an existing storage prefix, identify the exact prefix before creating the serve.

If AWS provisioning is unavailable, have the deployment operator check the AWS configuration and GPU catalog before creating the serve.

## Cost And Lifecycle Safety

Serves are long-running compute. Always check existing serves before creating another one:

```bash
tahuna-mf serve list
```

To stop a serve the user has authorized you to shut down:

```bash
tahuna-mf serve stop <serve_id>
```

Do not create duplicate serves for the same model unless the user explicitly wants parallel deployments. If pricing is not displayed by Model Factory, avoid estimating exact cost and make the long-running risk explicit.

## Inference App Contract

The user's inference app owns request and response semantics. Model Factory owns provisioning, model materialization, health checks, logs, lifecycle, and authenticated proxying.

The inference process should:

- listen on the configured serve port
- expose the configured health path
- load the model from `TAHUNA_MODEL_ROOT` when possible
- avoid embedding API keys or secrets in source
- keep startup logs informative enough to debug model loading

Use Model Factory env vars for runtime secrets:

```bash
tahuna-mf env_vars set HF_TOKEN=...
```

Do not put user-facing Model Factory API keys, provider credentials, or runtime tokens in `inference.py`. The Python app should trust the Model Factory proxy for user authentication and only handle inference semantics.

## Configure Serve Settings

Check that `tahuna.toml` has a `[serve]` section when serving is expected. It should include a command, dependency group if needed, port, health path, and default model path.

Common expectations:

- command runs from the project root
- command is an array of tokens
- dependency group is empty for base dependencies or the selected serve group
- health path returns success only when the app is ready
- default model path matches the artifact path produced by training

If the serve dependency group is missing packages used by `inference.py`, update the user's `pyproject.toml` only with their approval.

Local smoke check when safe:

```bash
uv run python -m py_compile inference.py
```

If the app has a fast local health check, run it. Skip local startup when it would download large models or require unavailable GPU hardware.

## Create A Serve

From a completed run:

```bash
tahuna-mf serve create --from-run <run_id> --model-path <artifact_path>
```

From a storage prefix:

```bash
tahuna-mf serve create --from-storage-prefix <prefix>
```

Use the explicit `--model-path` for run artifacts when there is any ambiguity. Do not guess between adapter-only and full-model directories; inspect the training output or ask the user.

If serving from a run, use `tahuna-mf run show <run_id>` to confirm the artifact path. If serving from a storage prefix, copy the prefix exactly from Model Factory's storage/dashboard surface.

## Monitor

Use:

```bash
tahuna-mf serve list
tahuna-mf serve show <serve_id>
tahuna-mf serve logs <serve_id>
```

For startup failures, inspect:

- model path or storage prefix
- dependency group
- port and health path
- recent serve logs
- whether the app binds to the expected host/port
- whether model downloads require an env var such as `HF_TOKEN`

Do not treat a serve as ready until `tahuna-mf serve show <serve_id>` reports a serving/healthy state and the configured health path has passed.

## Call Inference

Send inference requests to the Model Factory deployment used to create the serve:

```text
/api/serves/{serve_id}/inference[/...]
```

The path after `/inference` is forwarded to the user's app. The payload shape is whatever `inference.py` implements.

For non-browser calls, the user needs a Model Factory API key from the Model Factory dashboard. Keep that API key outside source control and shell history where possible.

Example shape:

```bash
curl -X POST "https://modelfactory.trysecondstate.com/api/serves/<serve_id>/inference" \
  -H "Authorization: Bearer <model_factory_api_key>" \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Hello"}'
```

Do not promise OpenAI-compatible routes unless the user's `inference.py` implements them.

If the app exposes nested routes, append the route after `/inference`, for example:

```text
/api/serves/{serve_id}/inference/v1/chat/completions
```

Only use this shape when `inference.py` actually implements that route.

## Stop

Serves are long-running. Stop them when no longer needed:

```bash
tahuna-mf serve stop <serve_id>
```

Use force only when graceful stop does not work:

```bash
tahuna-mf serve stop <serve_id> --force
```

End with a short handoff:

- serve ID
- model source
- health/status
- inference URL
- stop command
- API-key requirement for non-browser clients
- any active duplicate serves that should be reviewed
