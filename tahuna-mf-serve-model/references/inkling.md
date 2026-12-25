# Inkling 2 Mini serving

## Select a compatible representation

| Version | Use |
| --- | --- |
| `inkling-2-mini@native` | Native inference. Upstream mixed NVFP4/MXFP8 checkpoint with bundled DSpark draft weights, 18.8 GiB. |
| `inkling-2-mini@base` | BF16 training base, 49.2 GiB. Use a BF16-compatible server for inference. |
| `inkling-2-mini@accounting82` | Alias for `@accounting82-lora`. This 21.4 MB adapter requires the BF16 parent and an adapter-aware loader. |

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

The per-request limit includes prompt, template, reasoning and answer. Three independent 256 Ki-token sequences need 786,432 total token positions. At 32 KiB/token for [BF16 global attention](https://github.com/NielsRogge/inkling-2-mini-hillclimb/blob/main/THEORY.md), budget at least 8 GiB per full window or 24 GiB for three, before local state, drafting and allocator overhead. Eight sequence slots do not reserve eight full contexts. The updated staging relay allows three in-flight requests per serve. This does not grant access across accounts.

## Verified authenticated capacity

The staging native profile completed **three 256K windows simultaneously** in two trials on one GPU. Each client supplied 253,952 templated input tokens and generated 8,192 forced output tokens. Six of six retrieved their own code in final content, with zero prefix hits or preemptions. Expect staggered prefill. First text took 27–83 s and three-way decode overlapped for 48–51 s. Aggregate output including prefill was 143–176 tokens/s. At 128K (126,976 plus 4,096), first text took 10–31 s. Use shorter inputs when possible.

After warmup vLLM allocated 56.99 GiB for KV. Its 2.22× startup concurrency estimate understated observed capacity for this workload. Treat these numbers as staging measurements under one owner, not guarantees across checkpoints, engines or users. The original staging image and project were restored after testing.

To repeat after confirming the engine pin, authorization and trusted HTTPS API origin, run this from the Model Factory checkout with private client variables `TAHUNA_MF_API_URL` and `TAHUNA_MF_API_KEY`.

```bash
python3 examples/inkling-2-mini/capacity.py --serve-id "$SERVE_ID" --prompt-tokens 253952 --output-tokens 8192 --force-length --seed 0
```

Check token counts, retrieval, overlap, waiting requests, prefix reuse and preemptions. Sample VRAM and KV usage from inside the worker. A fourth external request, including a metrics probe, receives 429 while all three slots are occupied. Confirm cleanup after the test.
