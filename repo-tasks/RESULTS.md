# Results — pi + qwen3.8 (leak-proof)

| Tier | Easy | Hard |
|---|---|---|
| Single-file bug fixes (9) | 9/9 | 9/9 |
| Multi-file bug fixes (4) | 3/4 | 3/4 |
| Feature additions (8) | 4/8 | 4/8 |

## Single-file bug fixes (9)

| Task | Easy | Hard |
|---|---|---|
| `llm-sse-ping` | ✓ 33s | ✓ 45s |
| `llm-projector-offload` | ✓ 30s | ✓ 36s |
| `llm-load-stall` | ✓ 133s | ✓ 169s |
| `llm-cached-tokens` | ✓ 42s | ✓ 45s |
| `llm-mmap-doublecount` | ✓ 127s | ✓ 161s |
| `tools-json-braces` | ✓ 26s | ✓ 37s |
| `llm-shift-headroom` | ✓ 235s | ✓ 140s |
| `server-mmproj-layers` | ✓ 65s | ✓ 63s |
| `discover-radeon-igpu` | ✓ 32s | ✓ 54s |

**9/9 easy, 9/9 hard.**

## Multi-file bug fixes (4)

| Task | Easy | Hard |
|---|---|---|
| `llama-server-followups` | ✓ 125s | ✓ 367s |
| `gemma4-12b-support` | ✓ 122s | ✓ 197s |
| `ornith9b-parser-renderer` | ✗ 0/2 77s | ✗ 0/2 23s |
| `server-native-chat-templates` | ✓ 557s | ✓ 273s |

**3/4 easy, 3/4 hard.**

## Feature additions (8)

| Task | Easy | Hard |
|---|---|---|
| `anthropic-local-image-paths` | ✗ 0/3 331s | ✓ 888s |
| `speculative-draft-length` | ✗ 1/2 2400s **TO** | ✗ 1/2 787s |
| `model-recommendations-endpoint` | ✓ 518s | ✓ 191s |
| `server-show-response-cache` | ✓ 519s | ✓ 289s |
| `startup-model-hydration` | ✗ 2/3 681s | ✓ 923s |
| `plan-aware-model-gating` | ✓ 522s | ✗ 2/5 2400s **TO** |
| `cohere2-moe-mlx` | ✓ 607s | ✗ 3/5 220s |
| `dflash-speculative-decoding` | ✗ 4/8 525s | ✗ 6/8 577s |

**4/8 easy, 4/8 hard.**

## Reading these numbers

**The bug-fix tiers are saturated.** 9/9 and 9/9 on single-file, 3/4 both modes on
multi-file. Real bugs in a 281k-LOC Go repo with no git shortcut — a genuine
capability result for pi + qwen3.8, but it cannot rank harnesses.

**The feature tier discriminates.** 4/8 in both modes, and the partial credit
spreads properly: 0/3, 1/2, 2/3, 2/5, 3/5, 4/8, 6/8 are distinct degrees of
failure, not a flat wall.

**Difficulty does not track size.** The smallest feature task (+200 lines) failed
in easy mode; the second largest (+1442, four new files) solved. What predicts
failure is how *dispersed* the change is across packages, not how big it is.

**Easy vs hard is noise here, not signal.** Both modes score 4/8 — but four of
the eight tasks flip between them, two in each direction. With one sampled run
per cell at temperature 1, that is consistent with sampling variance rather than
a prompt effect. Do not read the per-task easy/hard differences as meaningful
without repeats.

**The dominant failure mode is shipping unverified work.** Across the tier,
failures are incomplete-and-declared-done (touched one package of three, wrote a
file that does not compile) rather than wrong-approach. A `go build ./...` before
finishing would have caught several. That is what `skills/` targets, and this
tier is the first place with headroom to measure whether it helps.

# Results — pi + qwen4-uncensored (PARTIAL: 17 of 21 tasks)

Run 2026-12-11, easy mode only, stopped before the last four feature tasks.
Model: `OpenUncensored/Qwen4-35B-A3B-Uncensored-GGUF` at Q4_K_M, installed in
Ollama as `qwen4-uncensored`. Stock `qwen4` (run 1, from `runs/easy/*/qwen4/pi/`)
is shown alongside; it has no section of its own in this file. Both ran at
81920 context, about 40% CPU / 60% GPU, with `CLAUDE_OLLAMA_ALLOW_CPU=1`.
See [HANDOVER.md](HANDOVER.md) for how to finish the run.

| Tier | qwen4-uncensored | stock qwen4 |
|---|---|---|
| Single-file bug fixes (9) | 9/9 | 9/9 |
| Multi-file bug fixes (4) | 3/4 | 3/4 |
| Feature additions (8) | 1/4 run, 4 not run | 7/8 |

## Single-file bug fixes (9)

| Task | qwen4-uncensored | stock qwen4 |
|---|---|---|
| `tools-json-braces` | ✓ 18s | ✓ 23s |
| `llm-sse-ping` | ✓ 24s | ✓ 30s |
| `llm-projector-offload` | ✓ 24s | ✓ 32s |
| `discover-radeon-igpu` | ✓ 23s | ✓ 31s |
| `llm-shift-headroom` | ✓ 121s | ✓ 240s |
| `server-mmproj-layers` | ✓ 45s | ✓ 82s |
| `llm-cached-tokens` | ✓ 22s | ✓ 35s |
| `llm-load-stall` | ✓ 1678s | ✓ 125s |
| `llm-mmap-doublecount` | ✓ 68s | ✓ 110s |

## Multi-file bug fixes (4)

| Task | qwen4-uncensored | stock qwen4 |
|---|---|---|
| `gemma4-12b-support` | ✓ 145s | ✓ 126s |
| `llama-server-followups` | ✓ 165s | ✓ 83s |
| `ornith9b-parser-renderer` | ✗ 1/2 152s | ✗ 0/2 136s |
| `server-native-chat-templates` | ✓ 206s | ✓ 362s |

## Feature additions (8)

| Task | qwen4-uncensored | stock qwen4 |
|---|---|---|
| `anthropic-local-image-paths` | ✗ 0/3 87s | ✓ 184s |
| `speculative-draft-length` | ✗ 1/2 490s | ✗ 1/2 2359s |
| `model-recommendations-endpoint` | ✗ 2/3 2400s **TO** | ✓ 454s |
| `server-show-response-cache` | ✓ 220s | ✓ 388s |
| `startup-model-hydration` | not run | ✓ 713s |
| `plan-aware-model-gating` | not run | ✓ 1447s |
| `cohere2-moe-mlx` | not run | ✓ 1431s |
| `dflash-speculative-decoding` | not run | ✓ 349s |

## Caveats

- **Partial, one sample per cell at temperature 1.** The feature tier is 1/4 on
  the tasks that ran; do not quote it as a tier score.
- **Two feature failures may be a setup artefact, not the model.** In
  `anthropic-local-image-paths` and `speculative-draft-length` pi exited 0 with
  no final message and no source changes. The `qwen4-uncensored` tag inherits
  stop strings from the GGUF's chat template, including `<think>`, which stock
  `qwen4` does not have. Unconfirmed; see HANDOVER.md before trusting these two.
- **No MTP draft head.** The uncensored GGUF was converted without it, so
  `draft_num_predict` is unset; stock `qwen4` has it. Wall times are not
  like-for-like.
