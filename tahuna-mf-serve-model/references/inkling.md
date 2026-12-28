# Inkling 2 Mini serving

## Select a compatible representation

| Version | Use |
| --- | --- |
| `inkling-2-mini@native` | Native inference. Upstream mixed NVFP4/MXFP8 checkpoint with bundled DSpark draft weights, 18.8 GiB. |
| `inkling-2-mini@base` | BF16 base, 49.2 GiB. Use its pinned Prime loader on a configured private pool. |
| `inkling-2-mini@fdd52-lora` | Checkpoint 52. Resolve the BF16 parent and require the separate FDD52 loader. Verify 168 projection pairs and the served ID before scoring. |
| `inkling-2-mini@accounting82-lora` | Prime adapter for checkpoint 82. Requires its own approved loader. Resolve aliases in the target catalog before use. |

The native launcher rejects adapter mounts. Do not claim Accounting 82 parity or speed from native base results. Confirm availability in the target catalog. Never rebuild weights on a GPU when a verified selection exists.

## Native serving recipe

In the Model Factory checkout consult `specs/Compute.md` and `examples/inkling-2-mini/inference.py`. Confirm that the operator pinned the following image on the API and gateway for the reserved environment before using the launcher.

```text
docker.io/vllm/vllm-openai@sha256:eaa63fd6ee3aac77f3158e80ed79ec425db3a53f7cd666bf1954e96abfaf19a7
```

Set `command = ["python3", "-u", "inference.py"]` under `[serve]`. The pinned image provides Python 3 without a bare `python` executable. Use the example as the project's inference entrypoint without overwriting a custom loader. The tested profile uses one 96 GB RTX PRO 6000, CUDA graphs, probabilistic DSpark with seven draft tokens, 0.85 GPU memory utilization, eight maximum sequences, and a 262,144-token context. Keep the image's vLLM dependencies. Allow 900 seconds for startup. With the project synced and paid compute approved, run `tahuna-mf serve create --model inkling-2-mini@native --verbose`. Follow the authenticated probes and cleanup in SKILL.md.

## Interpret speed measurements

The 2026-12-25 staging trial used loopback on a single g7e.2xlarge. Twelve requests per panel used six short prompts twice, temperature 1, thinking enabled and up to 512 output tokens after a greedy warmup.

| Profile | Median single-stream decode |
| --- | ---: |
| Native vLLM without drafting | 157.3 tokens/s |
| DSpark, first launch and restart | 192.3 and 192.1 tokens/s |
| DSpark limited to eight sequences | 192.5 tokens/s (5.20 ms/token) |
| DSpark on separate synthetic finance prompts | 241.4 tokens/s |

The limited profile reached 189.2 tokens/s including prompt time and 45 ms median first text. Some first responses took over two seconds. Fresh compiler cache startup fell from 378 to 224 seconds with the sequence limit. A separate unrestricted restart with local caches warm took 58 seconds. These clocks exclude provisioning and pulling the image.

Run `python3 examples/inkling-2-mini/benchmark.py` in the engine network namespace for the finance panel. See `specs/Systems Engineering.md` for the reference panel. Use completion tokens from server usage, including reasoning. Divide tokens minus one by seconds from first text to stream completion. Measure the authenticated URL separately. Never compare aggregate throughput or the earlier 11 tokens/s idle-inclusive server interval with active single-stream decoding.

## Size the KV cache

The per-request limit includes prompt, template, reasoning and answer. Three independent 256 Ki-token sequences need 786,432 total token positions. At 32 KiB/token for [BF16 global attention](https://github.com/NielsRogge/inkling-2-mini-hillclimb/blob/main/THEORY.md), budget at least 8 GiB per full window or 24 GiB for three, before local state, drafting and allocator overhead. Eight sequence slots do not reserve eight full contexts. The standalone staging relay allows three in-flight requests per serve. This does not grant access across accounts.

## Verified authenticated capacity

The staging native profile completed **three 256K windows simultaneously** in two trials on one GPU. Each client supplied 253,952 templated input tokens and generated 8,192 forced output tokens. Six of six retrieved their own code in final content, with zero prefix hits or preemptions. Expect staggered prefill. First text took 27–83 s and three-way decode overlapped for 48–51 s. Aggregate output including prefill was 143–176 tokens/s. At 128K (126,976 plus 4,096), first text took 10–31 s. Use shorter inputs when possible.

After warmup vLLM allocated 56.99 GiB for KV. Its 2.22× startup concurrency estimate understated observed capacity for this workload. Treat these numbers as staging measurements under one owner, not guarantees across checkpoints, engines or users. The original staging image and project were restored after testing.

To repeat after confirming the engine pin, authorization and trusted HTTPS API origin, run this from the Model Factory checkout with private client variables `TAHUNA_MF_API_URL` and `TAHUNA_MF_API_KEY`.

```bash
python3 examples/inkling-2-mini/capacity.py --serve-id "$SERVE_ID" --prompt-tokens 253952 --output-tokens 8192 --force-length --seed 0
```

Check token counts, retrieval, overlap, waiting requests, prefix reuse and preemptions. Sample VRAM and KV usage from inside the worker. On that standalone profile a fourth external request, including a metrics probe, receives 429 while all three slots are occupied. Confirm cleanup after the test.

## Request settings and staging measurements

Native Inkling's chat template defaults to high effort. Let callers set top-level `reasoning_effort` per request when the engine supports it. The template recognizes `none`, `minimal`, `low`, `medium`, `high`, `xhigh` and `max`. Engine validation may accept fewer values. `none` is a hint and can still produce reasoning. The template ignores `enable_thinking`. Budget for reasoning and visible output together. Check the finish reason, visible content and task result. A successful stream can consume its budget before displaying an answer.

On 2026-12-27 a temporary staging pool ran one RTX PRO 6000 behind a CPU Ray head, native vLLM, DSpark with seven draft tokens and stream interval 8. This required a staging-specific engine profile. Do not assume a standard pool supports this configuration.

Two bursts per level used 61-token synthetic finance questions, natural stopping, `reasoning_effort="none"` and up to 1,536 generated tokens. All 122 responses contained the expected ID. At 16 concurrent clients, median aggregate throughput was 1,345 generated tokens/s and p95 first visible text took 5.45 s. At 32, throughput reached 1,608 tokens/s and p95 rose to 9.62 s. These counts include reasoning. Matching an ID does not validate the analysis.

For roughly 6,500-token ledgers, none of 58 requests returned the correct code within 1,536 generated tokens. With an 8,192-token budget and fresh data, one batch of four returned all four codes and one batch of eight returned five. Recheck quality on representative prompts before setting a concurrency target.

### Admission limits for 128 simultaneous clients

On the same type of staging pool, Ray queued excess requests immediately before forwarding to a single warm vLLM engine. The engine's `--max-num-seqs` stayed at 128. Each client supplied a 32-token prompt and requested exactly 128 generated tokens. No visible answer appeared within that budget. This measures generation and transport only.

| Active cap | First full sweep, generated tokens/s | p95 first generated token | p95 admission wait |
| ---: | ---: | ---: | ---: |
| 8 | 1,043 | 14.37 s | 13.63 s |
| 16 | 1,727 | 8.35 s | 7.48 s |
| 32 | 2,638 | 4.87 s | 3.92 s |
| 48 | 3,160 | 3.92 s | 3.05 s |
| 64 | 396 | 39.64 s | 32.53 s |
| 128 | 395 | 14.01 s | 0 s |

All 768 first-round streams completed. The repeat reached 906 tokens/s at 128 and 1,965 at 48. At 16, 70 finished, 42 returned 502 and 16 failed stream validation. Health stayed unavailable while the cluster still showed serving. Stop sending work when probes fail. Check the head heartbeat separately from the worker, verify authenticated health and model identity, and retain every failed stream in reliability reports.

The admission limits are private test settings. Changing them does not restart vLLM or change its sequence limit.

### Reliability retest on 27 December 2026

Start at **32 active requests** for this short workload. Ray admitted requests ahead of one native Inkling engine on one Spot RTX PRO 6000 with a separate m6i.large head. The private test used 256 relay slots, 128 vLLM sequence slots, stream interval 8 and seven DSpark draft tokens. Only the admission limit changed. Keep reasoning effort under caller control.

All 3,328 authenticated streams finished with usage and `[DONE]`, including two warmup bursts. Each row excludes warmup and covers 12 bursts of 128 simultaneous clients, alternating the order of the limits. Throughput is the median across bursts. Latencies are pooled across requests and include time waiting for admission.

| Active | Completed | Generated tokens/s, median (range) | p95 wait | p95 first token | p95 completion |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 32 | 1,536/1,536 | 2,649 (1,665–2,688) | 6.26 s | 7.11 s | 8.28 s |
| 48 | 1,536/1,536 | 2,064 (1,532–3,178) | 8.07 s | 8.96 s | 10.18 s |

Each prompt used 32 tokens. The 128 generated tokens were all reasoning. These results measure transport and generation, with no visible answers to score. Triton compiled kernels during early requests. Repeat with representative inputs and enough output for a final answer before sizing a deployment.

Warden now batches logs on a bounded queue so slow log delivery cannot stall the heartbeat loop. Overflow can drop logs. Ray reserves a probe slot and uses a separate HTTP client for vLLM health. During the measured run all 121 authenticated probes succeeded, the slowest took 433 ms and neither sampled heartbeat was older than 4.52 s after readiness. Keep checking both nodes independently. A passing burst test cannot establish long-term availability.

### Three full contexts through Ray

On that same engine, three simultaneous independent requests each used **253,952 input + 8,192 generated = 262,144 tokens**. All three returned the correct code. First tokens arrived at 27.5, 53.9 and 80.5 s. All three decoded together for 44.6 s. The last stream finished at 127.1 s, giving 193 generated tokens/s combined including prefill. Up to two requests waited during prefill. Sampled KV usage peaked at 78.1%, versus 7.0% for short bursts. No prefix hits or preemptions occurred.

Treat three as the verified simultaneous full-window count. The maximum remains unmeasured. At 32 KiB per token for global attention alone, 32 or 48 full windows would need 256 or 384 GiB respectively on a 96 GB GPU. Queue long prompts separately or reduce concurrency.

The test-only Ray route returned a truncated large `/tokenize` JSON response once. The harness read the count from the response prefix and verified all token counts independently against final stream usage. Keep the full-array response issue separate from chat completion reliability. The temporary profiling routes and admission controls are absent from ordinary serving.

### Mixed traffic and token reservations, 27 December 2026

On the private Ray trial, use context-aware admission when short-request latency and KV headroom matter more than batch throughput. Keep count-only admission for comparison. The operator sets the policy on the model digest. Clients retain control of output length and reasoning.

One RTX PRO 6000 served a warm native engine with 128 sequence slots and a CPU head. Both modes admitted up to 32 generations. The budget mode allowed 589,824 reserved tokens per replica, enough for two 262,144-token windows and 65,536 tokens of headroom. Once smaller arrivals consume the waiting request's token cost in aggregate, it gets priority. In the first design a fixed 32 overtakes stopped useful work too early and raised p95 to 84.3 s with 128 short arrivals.

The final comparison used three simultaneous synthetic retrieval prompts of 253,952 input and 8,192 forced output tokens each. Four equal waves of short requests arrived at 4, 26, 50 and 72 s. Each short request used 32 input and 128 generated reasoning tokens. First token includes reasoning. No short request produced a visible answer in that budget.

| Short arrivals | Policy | Short p50 / p95 first token | Last long first token | Peak sampled KV | Batch finish | Generated tokens/s | Codes found |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 32 | Count | 40.5 / 74.5 s | 78.5 s | 77.6% | 125.2 s | 229 | 2/3 |
| 32 | Budget | 14.7 / 48.7 s | 114.0 s | 62.2% | 148.0 s | 194 | 2/3 |
| 128 | Count | 47.7 / 77.3 s | 81.3 s | 78.1% | 131.2 s | 312 | 3/3 |
| 128 | Budget | 22.2 / 52.1 s | 119.8 s | 61.9% | 143.3 s | 286 | 3/3 |

All 716 streams including warmup and short controls passed transport and token-count checks. All 185 health probes succeeded. With 128 short clients alone, count and budget modes achieved 2,646 and 2,651 generated tokens/s. The third long request in the mixed runs waited 86–90 s for budget. Each mode retrieved five of six codes. A completed stream does not establish accuracy.

Each cell represents one run on the same GPU. The order reversed between loads. The matched long prompts differed in the leading log ID to avoid reusing KV pages. There were zero prefix hits and zero preemptions. Exclude an earlier replay that reused 761,664 prefix tokens. Repeat with representative outputs and data before making a latency commitment.
