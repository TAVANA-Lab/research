# TR-004 v0.1 — MiniCPM and LFM bilingual development diagnostic

Evidence E2 — bounded local execution, no independent replication. Historical report, not a new experiment.

## Methods
Single-seed development diagnostic on CPU (seed 42, 16 threads, PyTorch 2.15.0+cpu, Transformers 4.57.6, native BF16 weights with FP32 computation, context budget 16384, time ceiling 1800 s per item). Each model used the same recorded 20-item suite (10 Persian and 10 English) but its own sampling configuration. MiniCPM: temperature 0.9, top_p 0.95; LFM: temperature 0.05, top_k 50, repetition penalty 1.05.

## Results
| Model | FA content | EN content | All content | Median seconds | Median effective tokens/s |
| --- | --- | --- | --- | --- | --- |
| openbmb/MiniCPM5-1B | 0/10 | 8/10 | 8/20 | 119.50 | 8.01 |
| LiquidAI/LFM2.5-1.2B-Thinking | 2/10 | 9/10 | 11/20 | 95.91 | 7.51 |

## Interpretation
MiniCPM5-1B passed 0/10 Persian and 8/10 English content checks; LFM2.5-1.2B-Thinking passed 2/10 and 9/10 respectively. These are exploratory development observations, not a model selection or a matched inference benchmark. No candidate selection was established.

## Limitations
Small development suite, one seed, model-specific sampling, no independent adjudication, no representative workload; language fidelity noted separately in source; no learning experiment. CPU model and total RAM not specified in these profiles. Aggregate effective token rates and latency are recorded observations, not matched throughput claims. No prompts, weights or raw responses are redistributed.

No additional reuse license granted.
