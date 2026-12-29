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

## Private Ray pool

Run `tahuna-mf serve create --help` and check the target account, approved environment, network, digest, loader, GPU count and spend. Each private cluster reserves a CPU head plus 1–4 GPUs. Staging and production have separate networks with one active cluster each. GPU workers try all configured On-Demand subnets first. Only explicit capacity rejection permits Spot fallback in opted-in pools. Spot can interrupt a stream. Save evaluation results per task and retry only incomplete work.

- Use `tahuna-mf serve create --ray --model <name@version> --replicas 1 --verbose` for one Ray GPU. A count of 2–4 selects Ray automatically. Omitting both flags and adapters starts an ordinary standalone serve. On older CLIs use authenticated `POST /api/clusters` with `environment_id`, `model`, and explicit `replicas`.
- For one adapter, select it with `--model`. Its parent mounts automatically. For multiple standard PEFT adapters use `--ray --model <base@version> --adapter <model@a> --adapter <model@b>`. The API accepts an `adapters` array of up to eight distinct catalog references sharing the exact parent. Each replica starts one vLLM process and preloads all compatible adapters. Pick the served ID in each request's `model` field. Never send local paths or load arbitrary code through inference.
- A custom loader is operator-approved for a specific model digest. Confirm the loader is available before launch. The Inkling BF16 and FDD52 routes use separate launches. The Prime projection loader serves one policy per replica. Keep these separate from standard multi-LoRA and native DSpark.
- Check `idle_timeout_seconds` in the cluster response. Idle starts on readiness or after the final generation finishes. Waiting and streaming calls hold the cluster open. Health checks and listing models do not extend it. `expires_at` is a scheduled cleanup estimate. Stop the group explicitly when finished.
- Treat the cluster ID as the head serve ID. Poll `GET /api/clusters/{id}` until every node is serving. Check authenticated health and verify each expected replica slot via repeated `GET /v1/models` calls. A healthy head alone proves little about worker readiness.
- Check the matching digest profile. Pool defaults are 16 relay streams and four sequences per worker. The sequence setting limits vLLM and the worker's HTTP pool. Ray reserves a separate health slot. Higher relay limits need a compatible Warden. Tune `profile.streamInterval` separately. Grouping tokens can reduce streaming overhead and delay visible updates. Keep the default of 1 until measured.
- Check whether the operator enabled `profile.admission` for the pinned digest. Read `active` as the per-replica generation limit, `context` as the window per request, and `tokens` as the shared reservation budget per replica. These settings are internal. Use a single completion and set a realistic output limit. Missing limits and custom template or reasoning settings conservatively reserve a full window. Preserve the user's reasoning choices.
- Benchmark short and long requests together. Report first generated token, visible answer, long-request queue delay, retrieval accuracy, KV peak and preemptions. Use independent prompt prefixes and inspect the prefix-hit counter before comparing runs.
- Stop the cluster with authenticated `POST /api/clusters/{id}/stop`. Poll until stopped and verify every backing session, instance and disposable disk. Keep the network reserved until cleanup finishes.

## Request parameters and measurement

Use the model name returned by the endpoint. Let callers choose supported sampling and reasoning parameters on each request. Preserve defaults when omitted. Never reduce reasoning effort to relieve load. For native Inkling see the [request settings and staging measurements](references/inkling.md#request-settings-and-staging-measurements).

For load tests, record prompt and output lengths, simultaneous clients, active engine requests, wait time, time to first generated token, time to first visible answer, completion usage, finish reasons and correctness. Count truncated outputs separately. Compare the same workload through the authenticated route. Queue excess requests or back off on 429. During relay recovery, recheck health and model identity before sending new work. A recovered connection cannot resume an interrupted stream.


## Verify the endpoint

```bash
tahuna-mf serve show --id "$SERVE_ID" --verbose
tahuna-mf serve logs --id "$SERVE_ID" --tail 100
```

Wait for `serving` and a connected relay. Use the inference URL printed by human-readable `serve show`, or resolve the returned inference path against the trusted Model Factory API origin. The URL belongs to this serve ID. Never use a GPU IP. Set `INFERENCE_URL` to that verified URL without a trailing slash. Reuse the owning account’s Model Factory API key in `TAHUNA_MF_API_KEY`. No separate vLLM key is needed. The dashboard can use its signed-in same-origin session. Keep keys out of browser code, logs, prompts and the worker.

For owner diagnostics, set `OPENAI_BASE_URL="$INFERENCE_URL/v1"` with the account key. This URL belongs to one serve.

For external text chat use `https://modelfactory.anystate.co/api/v1` and a dedicated inference key. Never give clients the account key. With owner authorization, PUT `/api/inference/routes` using the active serve or Ray head ID, exact live model ID, verified context, output, country, region and USD prices per token. POST `/api/inference/keys` with model, name, days and rpm. For authorized provider traffic only, the compute owner can omit rpm and request `"provider":true`. Verify provider=true and rpm=null. Capacity limits still apply. Store the returned secret once outside the workspace. Revoke via DELETE `/api/inference/keys/{id}`. Verify discovery, chat, usage and streaming through the scoped URL. Discovery survives idle shutdown. Generation requires a running model. Repeat the PUT with the same model ID when replacing the backend. See the serving guide for the JSON fields.

For an OpenAI-compatible application, use the following probes. Substitute the configured health path and served model name. Other applications define their own routes.

```bash
curl -fsS -H "Authorization: Bearer $TAHUNA_MF_API_KEY" "$INFERENCE_URL/health"
curl -fsS -H "Authorization: Bearer $TAHUNA_MF_API_KEY" "$INFERENCE_URL/v1/models"
curl -fsSN -H "Authorization: Bearer $TAHUNA_MF_API_KEY" \
  -H 'Content-Type: application/json' "$INFERENCE_URL/v1/chat/completions" \
  -d '{"model":"inkling-2-mini","messages":[{"role":"user","content":"What is 7 + 5?"}],"stream":true,"max_tokens":128,"stream_options":{"include_usage":true}}'
```

Check incremental text, completion usage and `[DONE]`. An unauthenticated request should fail. Standalone serves admit three simultaneous requests. A private Ray head with a capacity-aware Warden admits 16 across its workers by default, subject to the digest profile and advertised capacity. Streaming requests can run until completion, cancellation or disconnect when both components support it. Older deployments can still cut off streams after ten minutes. New requests get 429 while all slots are occupied. Health, models and metrics probes count too. Verify the deployed versions before assuming parallel support. Check logs after a disconnect before retrying. Do not replay partially generated requests automatically.

## Stop and hand off

```bash
tahuna-mf serve stop --id "$SERVE_ID"
tahuna-mf serve show --id "$SERVE_ID"
```

For authorized immediate shutdown use `tahuna-mf serve stop --force --id "$SERVE_ID"`. Confirm routing stops, the backing session terminates and the provider releases the machine and disposable volume. A reported failure schedules cleanup immediately. Silent workers are checked on the recovery schedule after the heartbeat grace period. A failed serve alone does not prove billing stopped. Report serve ID, model and digest, health, URL, auth method, measured scope, remaining cost exposure and stop command. Never include the key.
