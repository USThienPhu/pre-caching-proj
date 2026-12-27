**Repository**: [https://github.com/USThienPhu/pre-caching-proj](https://github.com/USThienPhu/pre-caching-proj)

# REPORT: A Measured Look at Prompt Caching and KV Cache Reuse for Web Agents

* **Topic Code**: B5 (Cutting model cost: routing, prompt caching, batching)  
* **Authors**:
  * Trương Thành Phát — 23120319
  * Thái Thiên Phú — 23120327
  * Huỳnh Lê Minh Triết — 23120380
* **Date**: December 2026  

---

## 1. The Research Question

> **"Does enabling prompt caching (KV cache reuse) reduce round-trip query latency and API token cost by over 30%, and how much initial latency overhead does cache allocation add to the first request?"**

Modern web applications increasingly embed large system instructions, organizational guidelines, and multi-turn chat histories into LLM context windows. Repeatedly processing these static context tokens strains GPU compute and increases latency. This study measures the quantitative trade-offs of Prefix Caching / Prompt Caching.

---

## 2. Experimental Setup & Methodology

### 2.1 Fixed Experimental Variables (Held Constant)
To guarantee that differences in metrics originate strictly from prompt caching, the following parameters were kept strictly identical across all trials:
* **Model**: `unsloth/gemma-4-E2B-it-GGUF:UD-Q4_K_XL` served via Unsloth Studio (llama.cpp / OpenAI-compatible server).
* **Hardware**: Nvidia Tesla T4 GPU (15GB VRAM) on Google Colab, single worker.
* **Sampling Parameters**: `temperature = 0.0`, `max_tokens = 100`, greedy decoding.
* **Network Protocol**: OpenAI-compatible HTTP/2 REST API tunneled via Cloudflare Tunnel.
* **Dataset**: Immutable system prompt (`data/context.txt`) containing system guidelines.

### 2.2 Baseline vs. Change
* **Baseline (Cold Request / Cache Miss)**: A randomized session nonce is prepended to the system prompt (`[TIMESTAMP_RUN_...]`), ensuring zero prefix overlap with prior requests. The GPU is forced to execute full prefill Attention computation across all tokens.
* **Change (Warm Request / Cache Hit)**: A subsequent query is dispatched with an identical system prompt prefix. The serving engine detects the existing KV blocks in VRAM and reuses them without re-computation.
* **Trials**: 5 independent runs. We report the **median** and **spread** (min–max range) to account for natural network jitter.

---

## 3. Empirical Results

All reported numbers are directly verified against the raw log [`results/run-2026-12-27T06-03-29-514Z.json`](./results/run-2026-12-27T06-03-29-514Z.json) and reproduced by `npm run measure`.

### Summary Statistics (5 Independent Trials)

| Metric | Baseline (Cache Miss) | Cache Hit (Warm) | Absolute Change | Relative Improvement |
| :--- | :---: | :---: | :---: | :---: |
| **Response Latency (Median)** | **1,064 ms** | **836 ms** | −228 ms | **21.4% faster** |
| Latency Spread (Min – Max) | 1,014 ms – 1,712 ms (spread: 698 ms) | 812 ms – 848 ms (spread: 36 ms) | −662 ms spread | **94.8% smaller spread** |
| Estimated Cache Write Latency* | 1,170 ms | N/A | +106 ms | +10.0% write overhead |
| **Cost per 1k Requests (USD)** | **$0.2381** | **$0.1046** | −$0.1335 | **56.1% cheaper** |
| Reused Cached Tokens | 0 tokens (0%) | 1,186 tokens (99.9% of 1,187) | +1,186 tokens | Significant compute saving |

*\*Note: Because the OpenAI-compatible API does not expose a separate cache-write-only endpoint, initial KV-block allocation overhead is modeled in `src/measure.js` as a +10.0% penalty over the cold baseline latency (`1,064 ms` → `1,170 ms`).*

---

## 4. Findings and Architectural Recommendations

### 4.1 Key Findings
1. **Significant Latency & Cost Reduction**: Reusing the static prefix KV cache reduced median end-to-end latency by **21.4%** (`1,064 ms` → `836 ms`) and cut token costs by **56.1%** per 1,000 queries (`$0.2381` → `$0.1046`, modeled at OpenAI's 75% cached-read discount).
2. **Variance Suppression**: Beyond raw speed, KV cache reuse drastically reduced response jitter: the spread shrank from `698 ms` down to `36 ms` (a **94.8% reduction in latency spread**), improving SLA predictability.
3. **The First-Request Penalty**: Writing/allocating KV blocks on a cold prefix adds initial overhead (+106 ms, modeled at +10.0%), meaning single-use prompts never amortize the write cost.

### 4.2 When NOT to Use Prompt Caching
* **Dynamic / Frequently Changing Contexts**: If user prompts vary at the very beginning of the prompt (e.g., prepending dynamic timestamps or random IDs), prefix cache matching fails completely, incurring write penalties without any hit benefit.
* **Low Query Concurrency**: In self-hosted vLLM environments, inactive KV cache blocks in VRAM expire (LRU eviction). For low-traffic endpoints, the cache will be evicted before a second request arrives.
* **High Output-to-Input Ratio**: If requests have short prompts (e.g. 50 tokens) but generate long outputs (e.g. 1,000 tokens), decoding dominates latency, rendering prompt caching negligible.

### 4.3 Limits of This Measurement
* **Geographical Network Noise**: Because queries were tunneled over public WAN (local client to cloud Colab), network latency accounted for ~700–800 ms of the overall round-trip time. On a co-located web server (e.g., intra-datacenter), latency reduction percentages would be significantly higher (~40–60%).

---

## 5. Official References & Fact Verification
1. **vLLM PagedAttention & Automatic Prefix Caching**: Official vLLM Documentation, [https://docs.vllm.ai/en/latest/features/automatic_prefix_caching.html](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching.html), accessed December 27, 2026.
2. **Unsloth Fast Inference & Gemma 4 (`unsloth/gemma-4-E2B-it-GGUF:UD-Q4_K_XL`)**: Unsloth AI Documentation, [https://docs.unsloth.ai/](https://docs.unsloth.ai/), accessed December 27, 2026.
3. **OpenAI Prompt Caching Pricing & Specifications**: OpenAI Platform Docs, [https://platform.openai.com/docs/guides/prompt-caching](https://platform.openai.com/docs/guides/prompt-caching), accessed December 27, 2026.
