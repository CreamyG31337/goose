# Ollama context: usable prompt is num_ctx/2 — PR notes (revised)

## Summary

`OllamaProvider` previously had no accurate `get_context_limit()` for local
Ollama. Using `DEFAULT_CONTEXT_LIMIT` (128k) or treating `/api/show`'s
`parameters.num_ctx` as Goose's prompt budget both overshoot.

**Measured Ollama behavior:** roughly half of `num_ctx` is reserved for the
prompt and half for generation. Example: `num_ctx=32768` → ~16384 prompt
tokens; `num_ctx=65536` → ~32768 prompt tokens. `/api/show` and `/api/ps`
report the *full* configured window, not the usable prompt budget.

This change:

1. Probes `/api/show` and uses **`num_ctx / 2`** as Goose's compaction /
   context limit (still overridable by `GOOSE_CONTEXT_LIMIT`).
2. Sends sticky **`options.num_ctx`** (full configured window) on every
   request so a smaller warm runner (e.g. trading bot at 20k) reloads.
3. Keeps `GOOSE_INPUT_LIMIT` as the preferred sticky full-window override;
   if only `GOOSE_CONTEXT_LIMIT` is set, requests `2 ×` that value as
   `num_ctx` so the prompt half matches the pin.

## Recommended heretic ops (verified on RTX 3090)

- Modelfile: `PARAMETER num_ctx 65536` (~17.4 GiB / 24 GB for this hybrid Qwen).
- Goose: `GOOSE_CONTEXT_LIMIT=28000`, `GOOSE_INPUT_LIMIT=65536`.
- Do **not** set CONTEXT == INPUT; that would send a half-sized runner.
- `OLLAMA_CONTEXT_LENGTH` env is not the primary lever when the Modelfile
  already sets `num_ctx`.

## Regression test

Needle-in-haystack with a magic token in the system/preamble, pad past the
expected prompt half, assert the needle returns. `/api/show` alone cannot
verify usable prompt size.

## What this still does not claim

Warm-runner size can still disagree until the first sticky `num_ctx` request
reloads it. Prefix-cache reuse may be weak on hybrid/SWA models (full prompt
re-eval each turn).

## Test plan

- [x] Unit tests: `num_ctx/2` parse, sticky full `num_ctx`, `2×` CONTEXT fallback
- [x] `cargo test -p goose-providers --lib ollama::`
- [x] Manual: Modelfile 65536 cold load → `/api/ps` 65536
- [x] Manual: poison 8192 then request `num_ctx=65536` → reload
- [ ] Manual: Goose long session past 20k with CONTEXT=28000 / INPUT=65536


## Config correction

- Goose: GOOSE_CONTEXT_LIMIT=28000 and GOOSE_INPUT_LIMIT=28000 (usable prompt budgets).
- Sticky options.num_ctx is the full Modelfile window from /api/show (65536) — **not** INPUT.
- Never set INPUT/CONTEXT to the raw /api/show number (that reopens silent front-truncation).
