# Handover — pi + qwen4-uncensored benchmark (stopped 2026-12-11)

## State

- Model installed in Ollama as `qwen4-uncensored` (persists across reboot).
  Source: `hf.co/OpenUncensored/Qwen4-35B-A3B-Uncensored-GGUF:Q4_K_M` plus its
  mmproj; that raw tag is still in `ollama list` and shares blobs.
- Easy-mode run: 17 of 21 tasks done. Single 9/9, multi 3/4, feature 1/4 run.
  Per-task numbers are in RESULTS.md; raw output in
  `runs/easy/{single,multi,feature}/qwen4-uncensored/pi/`.
- The run was killed during `startup-model-hydration` (27 min in). No result
  line was written for it and its partial log was deleted.
- Nothing is committed. `runs/easy/*/qwen4-uncensored/`, RESULTS.md and this
  file are uncommitted working-tree changes.

## Modelfile used for the tag

    FROM hf.co/OpenUncensored/Qwen4-35B-A3B-Uncensored-GGUF:Q4_K_M
    TEMPLATE {{ .Prompt }}
    RENDERER qwen4
    PARSER qwen4
    PARAMETER top_p 0.95
    PARAMETER min_p 0
    PARAMETER presence_penalty 0
    PARAMETER repeat_penalty 1
    PARAMETER temperature 1
    PARAMETER top_k 20

Rebuild with `ollama create qwen4-uncensored -f <file>`.

## To finish the run

Four feature tasks remain. From `repo-tasks/`:

    export CLAUDE_OLLAMA_ALLOW_CPU=1 TASKS_FILE=tasks-feature.json BENCH_TIMEOUT=2400
    for t in startup-model-hydration plan-aware-model-gating cohere2-moe-mlx dflash-speculative-decoding; do
      ./run.sh $t pi qwen4-uncensored
    done

Each appends a line to `runs/easy/feature/qwen4-uncensored/pi/results.txt`.
Budget 1 to 2.5 hours (stock qwen4 took about 65 min on these four; the
timeout is 40 min each). `CLAUDE_OLLAMA_ALLOW_CPU=1` is required: the model is
36 GB on a 24 GB card and `local-agent` aborts otherwise. `run.sh` sets
`CLAUDE_OLLAMA_NO_UNLOAD=1`, so unload anything resident on the system Ollama
(:11434) first, or it will squeeze the model further onto CPU.

Then replace the four "not run" cells and the tier total in RESULTS.md and drop
the PARTIAL label.

## Open question to settle first: the `<think>` stop string

`ollama show qwen4-uncensored` lists stop strings inherited from the GGUF
template: `<|im_start|>`, `<|im_end|>`, `<think>`, `<|im_start|>user`. Stock
`qwen4` has none. Two feature failures (`anthropic-local-image-paths` 87s,
`speculative-draft-length` 490s) ended with pi exiting 0, an empty final
message and no source edits, which is what a turn cut off at `<think>` could
look like. Not confirmed: stock qwen4 also produced one empty-output failure
(`speculative-draft-length`, run 1), and the 13 bug-fix tasks ran normally.

Suggested order:

1. Check whether the stop strings can be dropped. A Modelfile `FROM` the raw
   blob paths (see `ollama show --modelfile qwen4-uncensored`) instead of the
   hf.co tag should not inherit them. Build that as a new tag, e.g.
   `qwen4-uncensored:nostop`, and confirm with `ollama show`.
2. Rerun the two suspect tasks on the new tag. If they now produce output, the
   existing 17 results were run under a handicap: rerun the whole feature tier
   (and ideally all tiers) on the new tag and report that instead.
3. If the stop strings make no difference, just run the four remaining tasks
   on the existing tag.

## Other differences from stock qwen4

- No MTP draft head (GGUF converted with `--no-mtp`), so no
  `draft_num_predict`. The repo ships `mtp-…-Q4_K_M.gguf` separately; wiring it
  in was not attempted. Wall times are therefore not like-for-like.
- Stock qwen4 has a second feature-tier run in `runs/easy/feature/qwen4/pi/r2/`
  (also 7/8, different task failing). RESULTS.md compares against run 1 only.
