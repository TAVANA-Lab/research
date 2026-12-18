# Retrospective tokenizer algorithm and vocabulary-size study

**Retrospective tokenizer evidence report | E1 | No independent reproduction**

## Question and scope
On 28 September 2026 the historical Tavana Native Foundation research compared three tokenizer algorithms at a target vocabulary of 48,000, then three SentencePiece BPE vocabulary sizes. The question was representation efficiency with exact Persian, English and structured-text preservation. This is not a decision to replace Granite's tokenizer or alter IBM's training framework.

## Data and method
The frozen historical corpus contained 20,000,000 characters, 64,957 records and 66,393 training units (4096-character chunk limit). Character composition: formal Persian 30%, technical Persian 20%, natural English 17%, mixed 10%, structured 10%, technical English 3%, PowerShell/CLI 10%. The source receipt reports zero exact overlap with the diagnostic; the original corpus is absent at its recorded location, so overlap was not independently rechecked. The archived diagnostic (85 records, 7,535 characters, ten categories) matched its recorded SHA-256. A separate 68-string transport test per algorithm was recorded. The text of those probes is not distributed.

SentencePiece BPE and Unigram used identity normalization, byte fallback, character coverage 1, preserved whitespace, no dummy prefix, four special tokens and one training thread. HF ByteLevel-BPE used no normalizer, ByteLevel pre-tokenization/decoding and min_frequency=2. ByteLevel thread count was not established. Times and peak process RSS are historical observations, not controlled hardware comparisons. SentencePiece version 0.2.2 is recorded. Exact CPU SKU, RAM, Python and tokenizers versions for these runs are unknown. Original tokenizer binaries were not found at recorded locations.

## Algorithm comparison at 48K
| Recipe | Total tokens | Tokens/character | Recorded training s | Peak process RSS bytes |
|---|---:|---:|---:|---:|
| SP-BPE | 2350 | 0.311878 | 10.91 | 228278272 |
| SP-Unigram | 2449 | 0.325017 | 337.73 | 504684544 |
| ByteLevel-BPE | 2488 | 0.330192 | 16.90 | 191758336 |

Each recorded 100% exact round-trip, zero UNK on the 85 records, and 68/68 transport passes. BPE used 4.04% fewer tokens than Unigram and 5.55% fewer than ByteLevel-BPE. Unigram was slightly better on JSON and YAML/XML, and ByteLevel-BPE had a shorter p95.

## Vocabulary size
| Vocabulary | Total tokens | Tokens/character | Embedding parameters at width 832 |
|---|---:|---:|---:|
| 32000 | 2402 | 0.318779 | 26624000 |
| 48000 | 2350 | 0.311878 | 39936000 |
| 64000 | 2330 | 0.309224 | 53248000 |

32K to 48K saved 52 tokens (2.16% relative to 32K); 48K to 64K saved 20 (0.85% relative to 48K). Each increment adds 13,312,000 embedding-matrix parameters at width 832, not total parameters or measured RAM. The 48K artifact was reused exactly: six aggregate rows, five distinct artifacts, not six independent runs. The historical 48K preference is conditional on embedding cost, not universal optimality.

## Limitations and reanalysis
The aggregate counts are checked against reported means, record counts and actual diagnostic character lengths, not recomputed by running the tokenizers. Original binary hashes establish recorded identity, not availability. This is no measure of understanding, generation, trainability, downstream performance or Granite capability retention. No new training/evaluation, no model or corpus distribution, and no change to the current Tavana training path. The historical corpus-derived tokenizer licensing review remained open, so only aggregate derivatives are distributed. No additional reuse license is granted.

Run analyze.py offline to check the arithmetic. Source file hashes are in provenance.json; category-level results in observations.jsonl. Private originals are retained where available. Method references: https://github.com/google/sentencepiece and https://github.com/huggingface/tokenizers .
