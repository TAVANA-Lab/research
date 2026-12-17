# TR-001 — Targeted knowledge and skill adaptation of small Persian–English language models on CPU-only systems

**TAVANA AI Research | Technical research note v0.1 | Exploratory pilot, not peer-reviewed | 2026-12-16 (Iran time)**

## Abstract
We investigated small-model capability and targeted adaptation without GPUs. Four model revisions were evaluated on 20 bilingual diagnostic questions. Three models underwent skill adaptation on small selected sets, and a separate factual retrieval protocol admitted only Granite. On four selected facts, Granite's direct and paraphrased exact-answer score changed from 0/8 to 8/8 after 36 LoRA steps (138.74 s of recorded training-loop time). One previously correct control became incorrect. These are bounded pilot observations, not evidence of generalized learning or a causal comparison of architectures.

## Research questions and related work
Can small CPU-hosted language models improve observed failures through limited parameter-efficient adaptation? How do direct recovery, rephrased-query performance, retention, and inference cost change? LoRA freezes base weights and adds trainable low-rank components [1]. Knowledge editing research distinguishes effectiveness, generalization and locality [2,3]. This work is a practical exploratory application, not a claim of a new editing algorithm.

## Experimental design
Native BF16 model weights were loaded for FP32 computation. The baseline diagnostic used ten Persian and ten English questions; native/model-specific generation settings, a 16,384-token context budget, a 1,800-second per-item limit and warm-loaded inference. Compute-A was CPU-only (50 vCPU Xeon Gold 6258R, 192 GiB RAM). Adaptation ran on a separate CPU-only VM (32 vCPU Xeon E5-2690 v3, 96 GiB RAM) with PyTorch 2.15.0+cpu, 16 threads, rank 8, alpha 16, all-linear LoRA, zero dropout, learning rate 2e-4, seed 42. Skill pilot LFM/MiniCPM: 24 examples, 2 epochs, accumulation 2, 24 steps. Granite skill pilot: 12 examples, 2 epochs, 12 steps, answer-only. Granite factual pilot: 12 answer-only examples, 3 epochs, 36 steps, greedy short-answer diagnostic (128 generated-token cap; 180 s per probe); two failed phrasings and at least two of three controls passing required admission. Exact answer normalization was used in the factual pilot; other scores include non-independent semantic assessment.

## Baseline diagnostic
| Model (native revision) | Persian | English | Total |
|---|---:|---:|---:|
| Qwen3.5-0.8B | 7/10 | 10/10 | 17/20 |
| Granite 4.0 H-1B | 5/10 | 8/10 | 13/20 |
| LFM2.5-1.2B-Thinking | 2/10 | 9/10 | 11/20 |
| MiniCPM5-1B | 0/10 | 8/10 | 8/20 |

Qwen produced 67,560 tokens in 10,031.58 s across the 20 attempts; 19 ended normally and one Persian time calculation remained incomplete at the time limit. The incomplete attempt counts against success. Its Persian vocabulary and tense correction also failed. Baseline scores are provisional content-based judgments; format compliance and independent review may change them. Qwen was not adapted in these learning pilots.

## Skill adaptation
| Model | Direct before→after | Rephrased/new before→after | Retention before→after | Total |
|---|---|---|---|---|
| LFM | 0/8→3/8 | 3/8→2/8 | 4/4→4/4 | 7/20→9/20 |
| MiniCPM | 0/8→1/8 | 0/8→1/8 | 4/4→4/4 | 4/20→6/20 |
| Granite | 0/4→2/4 | 0/4→1/4 | 8/8→7/8 | 8/16→10/16 |

LFM generation token count fell from 23,458 to 766 and elapsed generation time from 1,723.99 to 65.49 s; MiniCPM from 31,479 to 1,086 and 2,886.69 to 110.33 s. Shorter responses are not equivalent to improved cognition or higher token throughput. Granite used a different dose, target and test set; a matched trainability ranking is invalid.

## Factual adaptation
Nine facts covered Persian literary knowledge and networking/encoding standards. Granite met admission with four double-misses, five uncertain concepts and 2/3 controls. MiniCPM (1/3 controls) and LFM (0/3) were not admitted in this short-answer profile, which does not prove incapacity to learn. Granite learned Hafez's given name and sobriquet and RFC 8484 and RFC 8949. All eight selected prompts passed after adaptation. The Tehran control changed to an incorrect name; the DNS control changed from format-ambiguous to exact pass, and 7+5 remained correct. The control total stayed at 2/3, but concealed an interference event. There were 8,869,376 trainable parameters in the Granite all-linear LoRA configuration; base parameters 1,461,538,368. Factual adapter SHA-256: 29e961b9def84443af108265d8f6faadace03823c57f9263e45dff1b838272da.

## Threats to validity and next steps
The target facts were selected using both baseline phrasings; the post-adaptation paraphrases are not independent unseen evaluation. The data are tiny, one seed, selected weaknesses, no matched comparison or independent judge, no independent rerun, and only three factual controls. A short-answer template may penalize verbose but correct responses (notably LFM). Factual retrieval failure does not prove absent parametric knowledge. No full model or adapter is released in this dataset. Next: prespecified untouched probes, larger retention sets, multiple seeds, matched prompt/template and compute budgets, independent adjudication, and replay/regularization comparisons. No superiority or deployment claim is made.

## Evidence and reproducibility
The accompanying dataset contains actual Granite factual baseline/post records and admitted training examples plus pinned protocol and local raw-record hashes. Full skill and baseline case-level archives, dependency lockfiles and independently portable runners are not included in this version. Thus this is an E2 exploratory execution note, not a fully reproducible final report.

## References
1. Hu et al., LoRA: Low-Rank Adaptation of Large Language Models (2021), https://arxiv.org/abs/2106.09685
2. De Cao et al., Editing Factual Knowledge in Language Models (2021), https://aclanthology.org/2021.emnlp-main.522/
3. Editing Across Languages: A Survey of Multilingual Knowledge Editing (2025), https://aclanthology.org/2025.emnlp-main.803/
4. Encyclopaedia Iranica, Hafez I and II: https://www.iranicaonline.org/articles/hafez-i/ and https://www.iranicaonline.org/articles/hafez-ii/
5. RFC Editor: https://www.rfc-editor.org/rfc/rfc8484.html and https://www.rfc-editor.org/rfc/rfc8949.html


## Privacy correction v0.1.1 / اصلاح محرمانگی نسخه ۰٫۱٫۱

Only the internal host alias was replaced by a pseudonymous compute identifier. Observations, scoring, experimental conclusions and license status are unchanged. This is not a new experiment or a reproducibility qualification. The original v0.1 is withdrawn from active public distribution.

فقط نام داخلی میزبان با شناسه مستعار جایگزین شد. مشاهدات، امتیازها، نتایج پژوهش و وضعیت مجوز تغییر نکرده‌اند. این اصلاح به معنی آزمایش جدید یا احراز بازتولیدپذیری نیست. نسخه اولیه از مسیر فعال انتشار عمومی خارج شده است.
