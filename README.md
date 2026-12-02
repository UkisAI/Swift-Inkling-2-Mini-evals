# Swift-Inkling-2-Mini evaluation logs

Raw artifacts for the benchmarks on the [Swift Inkling 2 Mini](https://huggingface.co/ukisai/Swift-Inkling-2-Mini) model card: Inkling 2 Mini BF16 base vs Swift Inkling 2 Mini. Every per-sample response, score, config, and run log is included as produced.

| Folder | Benchmark |
|---|---|
| 01-gpqa-diamond | GPQA-Diamond (198 x 5 seeds) |
| 02-mmlu-pro | MMLU-Pro (12,032 x 5 seeds) |
| 03-c-eval | C-Eval (1,346 x 5 seeds) |
| 04-ifbench | IFBench (k=5) |
| 05-aime-2024-2026 | AIME 2024, 2025 and 2026 (5 seeds) |
| 06-hmmt-nov-2025 | HMMT Nov 2025 (5 seeds) |
| 07-erqa | ERQA (400 x 5 seeds) |
| 08-livecodebench-v6 | LiveCodeBench release_v6 (1,055 x 5 seeds) |
| 09-terminal-bench-2.1 | Terminal-Bench 2.1 (Harbor, terminus-2, k=5) |
| 10-deepswe-v1.1 | DeepSWE v1.1 (Harbor, mini-swe-agent, k=3) |
| 11-reasoning-effort | GPQA-Diamond at "medium" and "low" reasoning effort (198 x 5 seeds); "max" is 01-gpqa-diamond |
| 12-mtp | MTP acceptance rate on GPQA-Diamond (32 questions), BF16 GGUF served with llama.cpp |
| 13-quantized-gguf | GPQA-Diamond on the Q4_K_M GGUF served with llama.cpp (198 x 5 seeds) |

Arm labels: `base` = Inkling 2 Mini BF16, `swift` = Swift Inkling 2 Mini. Evaluation settings are in [Benchmark_configs](https://github.com/UkisAI/Benchmark_configs). Four Terminal-Bench files over GitHub's size limit were omitted (`09-terminal-bench-2.1/base/tb21/train-fasttext__6kSJZjh/agent/recording.cast` 606 MB and `terminus_2.pane` 586 MB, `09-terminal-bench-2.1/swift/tb21/large-scale-text-editing__HwEDNm9/agent/recording.cast` 224 MB and `terminus_2.pane` 207 MB). Token-looking strings inside Terminal-Bench trials belong to the `sanitize-git-repo` task itself. The `swift` Terminal-Bench folder holds the run after timed-out trials were re-run (58.88%); the model card reports the first pass (57.75%), kept as `before_timeout_rerun.*`.
