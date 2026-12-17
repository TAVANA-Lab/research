# TR-003 v0.1 — Granite native developer probes

Evidence E2 — bounded local execution, no independent replication. Historical report, not a new experiment.

## Methods
Original IBM Granite 4.0 H-1B revision d18cca4c121edb87d022116d281ce212c9136f57; Transformers 4.57.6, PyTorch 2.15.0+cpu, FP32, 16 threads, greedy, 128 generated-token and 120-second per-case budgets. Strict rubric fixed before inference; no live tools, no weight changes. Model and publisher file hashes verified before and after.

## Results
| Probe | Strict status | Generated tokens | Seconds | Observation |
| --- | --- | --- | --- | --- |
| Tool call | FAIL | 31 | 30.91 | Correct name and identifier; arguments encoded as string rather than object. |
| Mock observation | FAIL | 13 | 51.873 | Correct status with unwanted Markdown and label. |
| Fill in middle | FAIL | 90 | 41.688 | Correct initial expression followed by suffix and repeated function. |
| Document grounding | PASS | 6 | 25.244 | Exact identifier returned. |

## Interpretation
Four completed developer probes: one strict pass, three strict failures. Correct partial semantics are not rescored. No training or production acceptance. Larger independent tests and paired before/after evaluation are needed.

## Limitations
Four development probes, no independent or sealed holdout, no workload representative quality estimate; no CPU model or total RAM stated; RSS is process peak and not per-case allocation. Raw prompts and model outputs omitted from this release. Results do not establish training runtime qualification.

No additional reuse license granted.
