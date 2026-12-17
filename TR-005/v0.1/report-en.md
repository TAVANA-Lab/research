# TR-005 v0.1 — Granite H-1B bilingual adaptation closeout

Evidence E2 — bounded local execution, no independent replication. Historical report, not a new experiment.

## Methods
Local controlled adaptation pilot of the same Granite H-1B model family, comparing Original, Cycle2, CPT, SFT and a CLO-inspired language preference arm. The closeout records 248 current CLO reviews and 744 reviews across three P03 arms. Matched chosen rows/order and initialization, not matched wall-clock compute or absolute gradient scale. CLO is inspired by language preference, not a reproduction of a published algorithm; no wrong-meaning negative pairs. Historical local training, not a CPU-only training claim.

## Diagnostic and heldout scores
| Variant | FA diagnostic | EN diagnostic | FA heldout | EN heldout |
| --- | --- | --- | --- | --- |
| Original | 43.33% | 72.50% | 25.00% | 90.62% |
| Cycle2 | 45.00% | 80.83% | 28.12% | 96.88% |
| CPT | 40.00% | 72.50% | 28.12% | 93.75% |
| SFT | 39.17% | 78.33% | 28.12% | 100.00% |
| CLO | 40.83% | 79.17% | 25.00% | 96.88% |

## Directional scores (semantic, joint, language compliance)
| Variant | Metric | FA-FA | FA-EN | EN-FA | EN-EN |
| --- | --- | --- | --- | --- | --- |
| Original | four_way_semantic | 45.83% | 70.83% | 18.75% | 97.92% |
| Original | four_way_joint | 45.83% | 58.33% | 14.58% | 97.92% |
| Original | four_way_language_compliance | 95.83% | 83.33% | 95.83% | 100.00% |
| Cycle2 | four_way_semantic | 45.83% | 58.33% | 33.33% | 89.58% |
| Cycle2 | four_way_joint | 45.83% | 27.08% | 25.00% | 89.58% |
| Cycle2 | four_way_language_compliance | 100.00% | 45.83% | 87.50% | 100.00% |
| CPT | four_way_semantic | 33.33% | 50.00% | 20.83% | 97.92% |
| CPT | four_way_joint | 33.33% | 41.67% | 16.67% | 97.92% |
| CPT | four_way_language_compliance | 95.83% | 79.17% | 95.83% | 100.00% |
| SFT | four_way_semantic | 31.25% | 58.33% | 27.08% | 97.92% |
| SFT | four_way_joint | 31.25% | 41.67% | 22.92% | 97.92% |
| SFT | four_way_language_compliance | 91.67% | 70.83% | 95.83% | 100.00% |
| CLO | four_way_semantic | 33.33% | 52.08% | 33.33% | 97.92% |
| CLO | four_way_joint | 33.33% | 43.75% | 29.17% | 97.92% |
| CLO | four_way_language_compliance | 91.67% | 83.33% | 95.83% | 100.00% |

## Decision
No candidate was admitted for release. Cycle2 had the highest Persian and English diagnostic score among the trained H-1B variants in this closeout, but did not meet bilingual mastery. CLO and SFT show language-direction trade-offs; no promotion is justified. Preserve original weights and existing runtime; keep the experimental checkpoints as evidence.

## Limitations and correction
E2 local controlled pilot, one reviewer, repeated development panels, small per-task samples, ambiguous publisher labels and subjective partial credit. Score agreement is not independent review. The fresh reserve was not run. Earlier external-source verification claims are expressly unverified per erratum; this report makes no external paper-specific claims. No raw answers, data or model weights distributed. Hardware and full runtime configuration are not established by the closeout record alone.

No additional reuse license granted.
