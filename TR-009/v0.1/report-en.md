# Retrospective CPU workflow qualification of Granite.Build

**Retrospective workflow evidence report | E1 | No independent reproduction**

## Abstract and research question
Can the vendor Granite.Build workflow execute LoRA fine-tuning and adapter-bound inference on a CPU-only synthetic fixture without altering the vendor step Python code? Historical records dated 15–16 December 2026 establish limited workflow execution and artifact binding. Both generated responses in the successful two-target build were empty. This is not a learning-quality or production-readiness pass.

## Design and environment
Compute-C. Separate infrastructure baseline dated 14 December: Xeon E5-2690 v3 @ 2.60 GHz, 32 guest vCPUs, two virtual sockets of 16 logical CPUs, two guest NUMA nodes, 94.38 GiB visible RAM after upgrade, VMware. This dated baseline is not a contemporaneous per-run resource capture. Preflight Python 3.12.3. See environment.json for Granite.Build version and pinned revision. The orchestration service and training runtime are distinct; the service pip freeze does not establish a complete trainer dependency lock. Exact effective trainer versions per step remain incompletely established.

## Method
Random FP32 granitemoehybrid fixture: two layers, hidden size 64, intermediate size 128, four attention heads, two KV heads, context 256, seed 42, eight fixture threads. Two synthetic examples; LoRA rank 4, alpha 8, dropout 0, batch 1, gradient accumulation 1, learning rate 1e-4, two steps, router auxiliary loss 0. The two-target workflow used OMP and MKL threads 8, disabled GPU, offline mode, and inference input bound to the fine-tune adapter output. Output limit 8 tokens. The receipts state original vendor step Python remained unchanged; a local bootstrap and protobuf overlay were used. This is not representative of actual model training.

## Results
The direct vendor-step invocation recorded loss 11.536603927612305 and elapsed 0.5 s. This single fixture timing is not end-to-end workflow time or a throughput benchmark; effective training token count was not recorded. The two-target workflow returned SUCCESS, reported adapter use, and its adapter SHA-256 matched the direct invocation. Both generated text responses were empty. Neither accuracy nor retention was established. An earlier two-target attempt remained pending after an observer failure involving an uninitialized steps table. The separate fm-tune dependency resolution found 106 packages and no blocked GPU packages; installation and training were not established. See observations.jsonl for positive and negative outcomes.

## Interpretation and limitations
Workflow success, learning success and product acceptance are distinct. Tiny random fixtures cannot establish trainer speed comparisons, Persian quality, checkpoint equivalence or real-model performance. Peak training RAM, effective training tokens, end-to-end duration, independent repetitions and confidence intervals were not available. No new model execution was performed. Original records, internal host aliases and paths are private. Hashes establish linkage to preserved evidence, not public access to the full archive.

## References
- [Granite.Build](https://github.com/ibm-granite/granite.build)
- [Pinned Granite H-1B model reference](https://huggingface.co/ibm-granite/granite-4.0-h-1b/tree/d18cca4c121edb87d022116d281ce212c9136f57)
- First-party historical receipts and hashes in provenance.json.
- No IBM endorsement or certification claimed.

## Offline reanalysis
analyze.py checks the recorded outcome consistency only. It does not execute a model or original runner.

| Record | Recorded result |
|---|---|
| GRN-BUILD-001 | FAIL stage=quickstart exit=1 |
| GRN-BUILD-002 | FAIL exit=1 |
| GRN-BUILD-002-v2 | PASS_VENDOR_DIRECT_SYNTHETIC_STEP |
| GRN-BUILD-003 | OBSERVATION_COMPLETE_REVIEW_BUILD_STATUS |
| GRN-BUILD-004 | PASS_OFFICIAL_TWO_TARGET_BINDING |
| direct-vendor-synthetic | PASS_VENDOR_DIRECT_SYNTHETIC_STEP |
| two-target-first-attempt | PENDING_AFTER_OBSERVER_FAILURE |
| two-target-recovery | SUCCESS |
| fm-tune-dependency-resolution | PASS_RESOLUTION_ONLY_INSTALL_NOT_STARTED |
