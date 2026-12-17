# CPU inference cache and NUMA: retrospective paired and configuration evidence

**Retrospective evidence report | E1 | No independent reproduction**

## Abstract
Historical evidence from 6 and 13 December 2026, 33 recovered observations: three native baseline requests, six paired cache requests and 24 NUMA observations (including six warmups). The median paired wall-time reduction with cache was 68.20%; no NUMA alternative met the historical acceptance gate.
## Research question and method
How do prompt caching and guest NUMA allocation affect response time within the same recorded workload? Analyze native baseline separately from the later 64K production configuration and the isolated NUMA pilot. Do not combine cross-date baseline and cache measurements as a controlled speedup. Reference TAVANA-LLM-REF-001 v1.0.0; source digests and raw numerical records are retained.
## Hardware and software
Historical 13 December capture: Xeon E5-2650 v2, 28 vCPU (2×14), 2 guest NUMA nodes, VMware, 130596524032 bytes RAM. Native build b1-59b716523, CPU only, Q4_K_M. Model and projector hashes in configuration.json. December 6 native baseline context 8192; December 13 production/pilot configured context 65536, generation/prefill threads 20/16, interleave, batch/microbatch 512/256, parallel 1, MTP off, vision enabled, 8192 MiB default RAM cache (not optimized). Historical captures must not be retroactively substituted across dates.
## Experimental conditions
Fixed 786-token synthetic input, 96 output tokens, temperature 0, seed 42, ignore EOS enabled. Cache comparison: three paired on/off requests, alternating order and identical generated content required; historical gate at least 10% median paired reduction with all three pairs valid. NUMA: six profiles, three measured repetitions after one warmup, cache disabled; guard production idle and RAM available >=32 GiB; local memory profiles had additional node-free thresholds. Candidate required >=5% median wall improvement without decode or output regression. No permanent production settings changed by the later experiment.
## Metrics
Decode = generated tokens / engine generation seconds. Prefill = evaluated input tokens / engine prompt seconds (not total input tokens with cache). Effective = generated tokens / end-to-end measured wall seconds; includes request overhead and prefill, excludes model startup when timed separately. Report medians of individual observations, not ratios of averages. SD is sample standard deviation; n=3 per measured configuration, so these are descriptive statistics only, without confidence or significance claims.
## Results
| Group | n | Decode t/s | Prefill t/s | Effective t/s | Wall s | Decode range | Decode SD |
| --- | --- | --- | --- | --- | --- | --- | --- |
| native-06 | 3 | 8.578 | 31.955 | 2.697 | 35.596 | 8.065–8.640 | 0.316 |
| cache-off | 3 | 8.569 | 31.821 | 2.699 | 35.573 | 7.003–8.764 | 0.965 |
| cache-on | 3 | 8.554 | 8.641 | 8.265 | 11.615 | 8.499–8.700 | 0.104 |
| all20 | 3 | 7.286 | 27.541 | 2.309 | 41.581 | 7.235–7.475 | 0.126 |
| all14 | 3 | 7.174 | 28.772 | 2.275 | 42.205 | 6.181–7.185 | 0.577 |
| node0-cpu | 3 | 7.264 | 19.824 | 1.820 | 52.757 | 7.250–7.361 | 0.061 |
| node1-cpu | 3 | 7.539 | 19.927 | 1.844 | 52.049 | 7.403–7.645 | 0.121 |
| node0-local | 3 | 6.382 | 20.002 | 1.772 | 54.188 | 5.722–6.398 | 0.386 |
| node1-local | 3 | 6.226 | 19.964 | 1.755 | 54.689 | 6.078–6.312 | 0.118 |

## Cache pairs
| Pair | Cache off (s) | Cache on (s) | Reduction % |
| --- | --- | --- | --- |
| 1 | 39.425 | 11.645 | 70.463 |
| 2 | 35.573 | 11.615 | 67.349 |
| 3 | 35.544 | 11.301 | 68.205 |

Paired reduction = 100 × (off - on)/off; median across three pair reductions, not reduction of separate medians. Warm prefill rate counts only evaluated (not cached) tokens. A separate minimal chat smoke recorded 18.6723 s → 1.2540 s and 453 cached tokens on repeat; this is not a general multiuser cache benchmark.
## NUMA profiles and negative results
All20 = 20/16 threads, interleave; All14 = 14/14, interleave; node0/1-cpu = 14/14, CPU bound and memory interleaved; node0/1-local = 14/14, CPU and memory bound to corresponding guest node. Six warmups are excluded from the table. No alternative accepted; node-local and single-node CPU profiles were slower on this workload. Native baseline peak RSS 24.43 GiB, process swap zero; these observations are not full-run peak system RAM.

## Evidence traceability and limitations
Retrospective E1 evidence of a fixed synthetic CPU workload; no new model run or independent reproduction. Exact individual execution timestamps, complete immutable dependency lock, physical host memory/power/storage topology and semantic quality evaluation are absent. Guest topology and dated records are not a physical-host inventory. Source records and original runners remain private; the included numerical derivatives allow offline reanalysis only. Small sample size (three measured observations per group), no confidence/significance claim or causal cross-machine comparison. No model weights, original runner or private host identity distributed.

All 33 numerical observations were verified against original recorded timing fields in the private project record. For all three cache pairs, the recorded UTF-8 output content SHA-256 matched; this is content equality, not semantic correctness. See retrospective.json for explicit evidence gaps, source-linkage.json for measurement references, analysis.json for descriptive statistics and analysis-en.md for offline verification.

## References and evidence basis
TAVANA-LLM-REF-001 v1.0.0, LLM-BENCH-REF-001 v1.0.6 (internal method references, not publicly downloadable); first-party source hashes in provenance.json. Methodological reporting reference: [NeurIPS paper checklist](https://neurips.cc/public/guides/PaperChecklist). No claim of external certification.
