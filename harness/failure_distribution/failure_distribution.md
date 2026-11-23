# Failure distribution (F1-F6)

Counts and percentage of failed trials. Uses final_code where set, otherwise the provisional proposal.
Extra/duplicate records are the dominant provisional mode; the current F1-F6 codebook has no explicit category for them.

| Model | Failed | F1 | F2 | F3 | F4 | F5 | F6 | Reviewed |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| DeepSeek chat | 28 | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 25 (89.3%) | 3 (10.7%) | 0 (0.0%) | 0/28 |
| GPT-OSS 20B | 28 | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 21 (75.0%) | 3 (10.7%) | 4 (14.3%) | 0/28 |
| Qwen 3.5 4B | 21 | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 14 (66.7%) | 7 (33.3%) | 0 (0.0%) | 0/21 |
| Qwen 3.5 9B | 15 | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 8 (53.3%) | 7 (46.7%) | 0 (0.0%) | 0/15 |
| **All models** | **92** | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 68 (73.9%) | 20 (21.7%) | 4 (4.3%) | 0/92 |

Worksheet: `failure_distribution/failures_to_code.csv`. Set `final_code` to F1-F6 and rerun with `--review-csv`.
