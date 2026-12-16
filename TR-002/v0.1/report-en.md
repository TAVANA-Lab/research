# TR-002 v0.1 — Bounded CPU training runtime qualification

Observation date: 15 December 2026 (UTC). Evidence E1: actual execution of tiny randomly initialized synthetic fixtures. This is a technical note, not peer-reviewed, independently replicated, or a model-quality benchmark.

## Purpose and method
TAVANA evaluated two CPU training-runtime paths as a qualification step. PyTorch 2.15.0+cpu used four threads, a custom causal-loss optimizer loop and full FP32, LoRA and NF4 LoRA fixtures. QVAC revision e89ce354fa05f9452221c77c4175eb7bf6997e34 used a randomly initialized Llama fixture with 512 vocabulary entries and byte fallback. The fixtures and protocols differed: this is not a matched comparison of throughput or quality. CPU make/model, total RAM and QVAC thread count are not present in the retained observation. No candidate weights, actual project corpus, protected evaluation or production promotion were involved.

## PyTorch results
| Method | Status | Trainable parameters | Loss 1 | Loss 2 / resumed loss | Checkpoint bytes | Recorded seconds |
|---|---|---:|---:|---:|---:|---:|
| Full | PASS | 53440 | 4.861051082611084 | 4.367008686065674 | 661576 | 0.123 |
| LoRA | PASS | 896 | 4.861051082611084 | 4.856090068817139 | 22440 | 0.163 |
| NF4 LoRA | PASS | 896 | 4.863333702087402 | 4.858353614807129 | 22417 | 0.158 |

The source record reports that the resumed loss equaled the second loss for each method and the frozen-parameter check passed. Peak RSS for the PyTorch run was 427960 KiB. Recorded seconds are fixture observations, not model throughput.

## QVAC results
The first attempt aborted because the tokenizer lacked byte fallback. After correcting the synthetic fixture, training and resumption both exited with code 0; the checkpoint contained model.gguf, optimizer.gguf and metadata.txt. Four adapter tensors were nonzero and finite, tensor keys matched, the base remained unchanged, and the resume log confirmed resumption. However, the maximum absolute difference after resumption was 0.0036748629063367844 against a tolerance of 0.00001. Resume equivalence therefore failed; qualification was PARTIAL, not PASS.

## Decision and limitations
The narrow PyTorch fixture qualification passed; actual Trainer/TRL CPT/SFT recipes on a selected architecture and admitted dataset remain separate work. QVAC was not qualified for primary training under this test. This does not establish that PyTorch is universally better or QVAC cannot be qualified. The evidence is limited to tiny random fixtures and the retained recorded observations, not an independent test of model learning or generalization. Raw remote logs were not copied into this release; their source record and qualification-receipt hashes are recorded in protocol.json. No third-party code, weights or real training data are included. No additional reuse license is granted. Findings include both successes and failures; no new experiment is claimed.
