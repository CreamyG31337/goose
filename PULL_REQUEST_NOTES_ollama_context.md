# Ollama context limit from `/api/show` — PR notes

## Summary

`OllamaProvider` previously had no `get_context_limit()` override, so Goose
always used `DEFAULT_CONTEXT_LIMIT` (128_000) for Ollama. That made compaction
fire far too late when the server was actually running a 16k–32k window, causing
silent front-truncation (system/tool preamble dropped) and empty/broken turns.

This change probes Ollama `POST /api/show` and prefers Modelfile
`parameters.num_ctx`, falling back to GGUF `model_info.*.context_length`, then
to the default only if the probe fails.

## What this does **not** claim (important for review)

`/api/show` reports the **configured / requested** context target (e.g.
`PARAMETER num_ctx 32768`). It does **not** reliably expose:

- the warm `llama-server` `-c` / `n_ctx_slot` already loaded for that model name
- `OLLAMA_CONTEXT_LENGTH` env clamps when they disagree with the Modelfile
- VRAM-estimator choices that can vary across loads on a shared GPU

On a shared host, another client can load the model at e.g. 20k; Goose may still
read 32k from `/api/show` and overshoot until that runner is unloaded. Operators
who need a hard ceiling should set `GOOSE_CONTEXT_LIMIT`, keep a sticky
`num_ctx` across clients, and/or unload before resizing.

## Why still ship it

Beating the 128k default with the Modelfile/`num_ctx` target is the correct
compaction baseline for the common single-client case and matches what a *fresh*
load of that model would request. Explicit config overrides still take
precedence and skip the probe.

## Test plan

- [x] Unit tests for `parameters.num_ctx` parse + preference over `model_info`
- [x] `cargo test` / clippy / fmt on the providers crate
- [ ] Manual: Ollama with Modelfile `num_ctx 32768` → Goose compaction threshold ~0.8×32768
- [ ] Manual: `GOOSE_CONTEXT_LIMIT` set → probe skipped
- [ ] Manual (optional): warm smaller runner → document that `/api/show` can still report Modelfile size
