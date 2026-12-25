---
name: tahuna-mf-serve-model
description: Use for Model Factory compute-session serving with tahuna-mf serve, catalog weights or LoRA, custom inference.py, authenticated streaming, health checks, session cleanup, or measuring vLLM throughput and KV cache capacity.
---

# Serve a model on Model Factory

Use a serve for a reusable endpoint. A finite evaluation that starts a private engine inside a training job exits with the job. Leave unrelated workloads running.

## Check the project and source

In the linked project, inspect `tahuna.toml`, `inference.py` and dependency groups without printing secrets. Confirm the account, environment and target API. Before spending money, check for an existing serve and a ready catalog version.

```bash
tahuna-mf serve list
tahuna-mf models list
tahuna-mf models versions inkling-2-mini
tahuna-mf models show inkling-2-mini@native
```

Substitute the requested model. Verify the digest, format, parent and loader. For Inkling read [Native serving and capacity](references/inkling.md) before choosing an engine or quoting speed. Never silently substitute the base for a requested adapter.

- Catalog versions mount read-only at `TAHUNA_MODEL_DIR` with `TAHUNA_MODEL_DIGEST`. An adapter also gets its parent at `TAHUNA_BASE_MODEL_DIR` with `TAHUNA_BASE_MODEL_DIGEST`. The app must apply the adapter.
- For a completed run inspect `tahuna-mf run show <run-id>` and the output path. For storage use the exact prefix. These sources use a pinned snapshot at `TAHUNA_MODEL_ROOT`. Reject resumable training checkpoints as inference inputs.

## Configure and launch

The serve owns routing and readiness. Its compute session owns the machine. Confirm the approved GPU count and type, volume, hourly cost when available, expected duration and stop plan. Avoid duplicate sessions. Obtain authorization for paid compute if missing.

Check the environment's pinned engine supports the model, quantization and parsers. Model selection alone does not install an engine. In `[serve]` configure a tokenized command, dependencies, port, health path and startup deadline. Warden starts the process from the workspace. On the session relay bind loopback on `TAHUNA_SERVE_PORT` and return success on `TAHUNA_SERVE_HEALTH_PATH` only after loading. Keep provider credentials, runtime tokens and client keys out of the application.

Sync changed code with `tahuna-mf sync code`. Choose **one** source. A configured `[serve].model` supplies the default when no explicit source is given.

```bash
tahuna-mf serve create --model <name>@<version> --verbose
tahuna-mf serve create --from-run <run-id> --model-path outputs/model
tahuna-mf serve create --from-storage-prefix <prefix>
```

The CLI retries a dropped create request once with the same request ID. A new invocation gets a new ID and can allocate another GPU. If the result is uncertain, check `tahuna-mf serve list` and inspect the matching environment and launch time before trying again.

## Verify the endpoint

```bash
tahuna-mf serve show --id "$SERVE_ID" --verbose
tahuna-mf serve logs --id "$SERVE_ID" --tail 100
```

Wait for `serving` and a connected relay. Use the inference URL printed by human-readable `serve show`, or resolve the returned inference path against the trusted Model Factory API origin. The URL belongs to this serve ID. Never use a GPU IP. Set `INFERENCE_URL` to that verified URL without a trailing slash. Reuse the owning account’s Model Factory API key in `TAHUNA_MF_API_KEY`. No separate vLLM key is needed. The dashboard can use its signed-in same-origin session. Keep keys out of browser code, logs, prompts and the worker.

For OpenAI-compatible clients set `OPENAI_BASE_URL="$INFERENCE_URL/v1"` and pass the Model Factory key as the client API key. The current route is per serve. There is no shared origin-level `/v1` router. Read the model name from `/v1/models`. A stopped serve cannot accept requests, even if its proxy path is visible. A new serve requires a new URL.

For an OpenAI-compatible application, use the following probes. Substitute the configured health path and served model name. Other applications define their own routes.

```bash
curl -fsS -H "Authorization: Bearer $TAHUNA_MF_API_KEY" "$INFERENCE_URL/health"
curl -fsS -H "Authorization: Bearer $TAHUNA_MF_API_KEY" "$INFERENCE_URL/v1/models"
curl -fsSN -H "Authorization: Bearer $TAHUNA_MF_API_KEY" \
  -H 'Content-Type: application/json' "$INFERENCE_URL/v1/chat/completions" \
  -d '{"model":"inkling-2-mini","messages":[{"role":"user","content":"What is 7 + 5?"}],"stream":true,"max_tokens":128,"stream_options":{"include_usage":true}}'
```

Check incremental text, completion usage and `[DONE]`. An unauthenticated request should fail. The relay and Warden admit three simultaneous requests per serve with independent ten-minute deadlines. A fourth gets 429 while all slots are occupied. Health, models and metrics probes count too. Verify the deployed versions before assuming parallel support. Check logs after a disconnect before retrying. Do not replay partially generated requests automatically.

## Stop and hand off

```bash
tahuna-mf serve stop --id "$SERVE_ID"
tahuna-mf serve show --id "$SERVE_ID"
```

For authorized immediate shutdown use `tahuna-mf serve stop --force --id "$SERVE_ID"`. Confirm routing stops, the backing session terminates and the provider releases the machine and disposable volume. A reported failure schedules cleanup immediately. Silent workers are checked on the recovery schedule after the heartbeat grace period. A failed serve alone does not prove billing stopped. Report serve ID, model and digest, health, URL, auth method, measured scope, remaining cost exposure and stop command. Never include the key.
