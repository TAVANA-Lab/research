# TR-006 v0.1 — CPU response performance and capability screening

Evidence E1 — bounded local execution, no independent replication. Historical report, not a new experiment.

## Methods
Historical CPU-only development runs on 25 September 2026; Ollama non-streaming API, num_gpu=0, context 2048, temperature 0. Control uses 72 canonical development cases, constrained JSON and maximum 32 generated tokens, thinking off, keep_alive 5m. Direct E1-014/E1-016 uses the same frozen 96-item development battery in both waves, 32 FA/EN/MIX each, max 48 generated tokens, thinking off, JSON decision parsing without the API schema used in control. The separate 11-item native-tool specialist uses maximum 64 tokens and mock tool definitions, not execution of external tools. The source protocol and result summaries are pinned by hashes.

## CPU response performance — 72-case control
| Artifact | Correct | Mean decode tok/s | Median wall s | Recorded p95 s | Max load s |
| --- | --- | --- | --- | --- | --- |
| qwen3:0.6b-q4_K_M | 33/72 | 59.60 | 0.354 | 0.435 | 2.060 |
| granite4:350m | 26/72 | 52.33 | 0.351 | 0.416 | 1.946 |
| qwen3.5:0.8b | 33/72 | 32.94 | 0.828 | 0.914 | 3.829 |
| hf.co/kaptaan45/QaptaanLM-0.75B-Instruct-GGUF:Q4_K_M | 25/72 | 16.58 | 1.715 | 2.130 | 2.749 |
| hf.co/mradermacher/Nova-1.1-0.8B-GGUF:Q4_K_M | 32/72 | 38.22 | 0.564 | 0.662 | 3.544 |
| hf.co/LiquidAI/LFM2.5-350M-GGUF:Q4_K_M | 30/72 | 118.77 | 0.339 | 0.446 | 0.886 |
| hf.co/LiquidAI/LFM2-350M-GGUF:Q4_K_M | 28/72 | 88.66 | 0.407 | 0.676 | 0.975 |
| hf.co/ggml-org/Qwen3.5-0.8B-GGUF:Q4_0 | 33/72 | 42.35 | 0.512 | 0.685 | 2.039 |

## Separate 96-case direct capability screening
| Artifact | Wave | Correct | FA | EN | Invalid | Mean decode tok/s |
| --- | --- | --- | --- | --- | --- | --- |
| Nova-1.1-0.8B Q4_K_M | E1-014 | 78/96 (81.25%) | 25/32 | 27/32 | 4 | 48.85 |
| Qwen3-0.6B Q4_K_M | E1-014 | 63/96 (65.62%) | 11/32 | 28/32 | 18 | 74.90 |
| Falcon-H1-0.5B Q4_K_M | E1-014 | 52/96 (54.17%) | 7/32 | 23/32 | 7 | 72.46 |
| Qwen3-0.6B-tools Q8_0 | E1-014 | 0/96 | 0/32 | 0/32 | 96 | 52.95 |
| FunctionGemma-270M | E1-014 | 0/96 | 0/32 | 0/32 | 96 | 115.24 |
| LFM2-350M Q4_K_M | E1-016 | 47/96 (48.96%) | 7/32 | 19/32 | 16 | 126.20 |
| Granite4-350M | E1-016 | 36/96 (37.50%) | 11/32 | 12/32 | 2 | 52.72 |
| LFM2.5-350M Q4_K_M | E1-016 | 34/96 (35.42%) | 7/32 | 14/32 | 26 | 131.47 |
| QaptaanLM-0.75B Q4_K_M | E1-016 | 0/96 direct-contract | 0/32 | 0/32 | 96 | 49.60 |

## Separate native-tool diagnostic
| Artifact | Correct | Tool required | No tool | Mean decode tok/s | Median wall s |
| --- | --- | --- | --- | --- | --- |
| FunctionGemma 270M | 4/11 | 0/7 | 4/4 | 108.93 | 0.610 |

## Interpretation
LFM2.5-350M Q4_K_M recorded 118.77 decode tokens/s on the 72-item control workload (median full response 0.339 s, 30/72 correct), and 131.47 tokens/s on the separate 96-item direct workload (34/96 correct). Faster decode does not imply better quality or effective response throughput. No model selected.

## Limitations and missing metrics
E1 development screening; no sealed promotion test, independent repetition or matched artifact/runtime comparison beyond the stated lanes. Historical CPU SKU, RAM, exact thread count, runtime version and immutable model digests were not established in the selected records. Decode rate is arithmetic mean of per-request eval_count/(eval_duration/1e9) where both values exist; it excludes prefill and loading. Full request latency is measured around HTTP request; control median and recorded p95 use the original evaluator's percentile convention on successful calls. Max load is recorded, not a standardized cold-start benchmark. Effective end-to-end tokens/s, TTFT and per-language throughput are not available in these aggregates; direct-lane latency not recovered from selected reports. No raw cases, weights, or private logs distributed. No cross-lane winner score. Zero direct-contract scores with 96 invalid results indicate protocol incompatibility, not zero semantic ability.

No additional reuse license granted.
