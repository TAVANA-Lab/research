# CPU inference configuration: retrospective evidence from fixed-token experiments

**Retrospective evidence report | E1 | No independent reproduction**

## Abstract
Historical recovery, 13 December 2026: 11 configurations, 33 timing observations. Within wave V9, reducing generation threads from 20 to 16 (MTP disabled, other recorded configuration fixed) reduced median response time by 4.31% and increased median decode rate by 8.21%. Not independently replicated.
## Research question and design
How do guest CPU affinity, thread count, loading policy, speculative decoding and configured context affect fixed-token CPU inference? V7 is exploratory; V9 is a controlled comparison of recorded settings on Model-A. No causal cross-machine comparison. Original reference workflow: TAVANA-LLM-REF-001 v1.0.0; underlying benchmark reference v1.0.6. Source checks are in provenance.json. The selected model is the Qwen4-35B-A3B-Uncensored GGUF variant recorded by the original runner; exact artifact SHA-256 values are in configurations.json. The source repository and immutable upstream repository revision are not established by the recovered records.
## Environment
Intel Xeon Gold 6258R, 50 guest vCPU (2×25), 1 guest NUMA node, VMware VM, ~192 GiB RAM (rounded), CPU-only. Native runtime 1.1.1-dev aa16847d7; Ollama API 0.40.22. Kernel and container image reference recorded separately on 13 December; see environment.json for dates and identifiers. Physical topology and exact per-run OS/dependency inventory not established.
## Experimental method
One fixed synthetic prompt (786 tokens), 96 generated tokens, temperature 0, seed 42, prompt cache disabled, ignore EOS enabled, non-streaming raw completion. Batch 512, microbatch 256; parallelism 1, GPU layers 0, flash attention auto, lazy mode auto. A short warmup preceded measured repetitions. Validity required 96 output tokens, cache_n=0, resource checks and no competing resident inference model; original recorded validity retained. V9 used a 24 GiB available-memory guard and competing CPU usage <0.25 core. Three valid measurements/configuration; no claim that unsuccessful prior attempts are exhaustively recovered.
## Effective configurations
| Group | Model | CPU set | Decode threads | Prefill threads | Load | Draft | Ctx | Startup s |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| v7-G01 | Model-A | all | 20 | 16 | none | 0 | 8192 | 25.335 |
| v7-G02 | Model-B | all | 20 | 16 | none | 0 | 8192 | 29.435 |
| v7-G03 | Model-A | 0-24 | 20 | 16 | none | 0 | 8192 | 27.326 |
| v7-G04 | Model-A | 25-49 | 20 | 16 | none | 0 | 8192 | 25.229 |
| v7-G05 | Model-A | 0-24 | 12 | 16 | none | 0 | 8192 | 27.332 |
| v7-G06 | Model-A | all | 20 | 16 | mmap | 0 | 8192 | 14.842 |
| v9-G07 | Model-A | 25-49 | 20 | 16 | none | 0 | 8192 | 25.249 |
| v9-G08 | Model-A | 25-49 | 20 | 16 | none | 2 | 8192 | 25.238 |
| v9-G09 | Model-A | 25-49 | 20 | 16 | none | 4 | 8192 | 25.234 |
| v9-G10 | Model-A | 25-49 | 16 | 16 | none | 0 | 8192 | 25.247 |
| v9-G11 | Model-A | 25-49 | 16 | 16 | none | 0 | 16384 | 25.259 |

## Metrics
Decode = generated tokens / engine generation seconds. Prefill = evaluated input tokens / engine prompt seconds (not total input tokens with cache). Effective = generated tokens / end-to-end measured wall seconds; includes request overhead and prefill, excludes model startup when timed separately. Report medians of individual observations, not ratios of averages. SD is sample standard deviation; n=3 per measured configuration, so these are descriptive statistics only, without confidence or significance claims.
## Results
| Group | n | Decode t/s | Prefill t/s | Effective t/s | Wall s | Decode range | Decode SD |
| --- | --- | --- | --- | --- | --- | --- | --- |
| v7-G01 | 3 | 5.647 | 76.788 | 3.539 | 27.126 | 3.472–5.678 | 1.265 |
| v7-G02 | 3 | 8.570 | 84.288 | 4.688 | 20.479 | 4.323–8.630 | 2.469 |
| v7-G03 | 3 | 7.420 | 81.326 | 4.260 | 22.536 | 7.418–7.453 | 0.020 |
| v7-G04 | 3 | 7.837 | 84.354 | 4.463 | 21.509 | 7.825–7.925 | 0.055 |
| v7-G05 | 3 | 7.729 | 80.827 | 4.347 | 22.082 | 6.220–7.766 | 0.882 |
| v7-G06 | 3 | 4.622 | 74.168 | 3.075 | 31.221 | 4.572–4.624 | 0.029 |
| v9-G07 | 3 | 7.953 | 84.625 | 4.509 | 21.289 | 7.945–7.984 | 0.021 |
| v9-G08 | 3 | 7.825 | 77.888 | 4.305 | 22.299 | 3.962–8.075 | 2.306 |
| v9-G09 | 3 | 6.129 | 77.968 | 3.743 | 25.651 | 5.054–6.259 | 0.661 |
| v9-G10 | 3 | 8.606 | 84.831 | 4.712 | 20.372 | 5.711–8.621 | 1.676 |
| v9-G11 | 3 | 8.473 | 84.612 | 4.666 | 20.574 | 8.452–8.515 | 0.032 |

## Discussion and limitations
The 16-thread MTP-off profile had the lowest median wall time in V9. The 2- and 4-draft profiles did not improve it. One selected profile measurement decoded at 5.711 t/s; variation is material. Configuring 16K context did not exercise a 16K prompt; actual input remained 786 tokens. Separate functional smoke: 8/8 checks passed (isolated API only); not a semantic quality assessment of the raw throughput prompt. No external tool executed and no deployment/UI acceptance established in this study. No physical hypervisor CPU Ready/CoStop or NUMA locality measurement. Model variants and runtime differences preclude causal comparison with another compute profile.

## Evidence traceability and limitations
Retrospective E1 evidence of a fixed synthetic CPU workload; no new model run or independent reproduction. Exact individual execution timestamps, complete immutable dependency lock, physical host memory/power/storage topology and semantic quality evaluation are absent. Guest topology and dated records are not a physical-host inventory. Source records and original runners remain private; the included numerical derivatives allow offline reanalysis only. Small sample size (three measured observations per group), no confidence/significance claim or causal cross-machine comparison. No model weights, original runner or private host identity distributed.

All 33 numerical observations were verified against original recorded timing fields in the private project record. See retrospective.json for explicit evidence gaps, source-linkage.json for measurement references, analysis.json for descriptive statistics and analysis-en.md for offline verification.

## References and evidence basis
TAVANA-LLM-REF-001 v1.0.0, LLM-BENCH-REF-001 v1.0.6 (internal method references, not publicly downloadable); first-party source hashes in provenance.json. Methodological reporting reference: [NeurIPS paper checklist](https://neurips.cc/public/guides/PaperChecklist). No claim of external certification.
