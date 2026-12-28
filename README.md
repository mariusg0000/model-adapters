<div align="center">

<img src=".github/banner.svg" alt="model-adapters — shared model and protocol catalog for BlazeAI and FluxAI" width="100%">

[![CI](https://github.com/mariusg0000/model-adapters/actions/workflows/ci.yml/badge.svg)](https://github.com/mariusg0000/model-adapters/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![Schema](https://img.shields.io/badge/schema_version-1-blue)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

</div>

Public catalog of model adapters shared by BlazeAI and FluxAI (FluxHub relay): per provider and
model, the wire protocol, capabilities, and protocol options.

Raw URL (default for both applications):
`https://raw.githubusercontent.com/mariusg0000/model-adapters/main/model_adapters.json`

Query it with `jq`, for example:

```
curl -s https://raw.githubusercontent.com/mariusg0000/model-adapters/main/model_adapters.json | jq '.providers.google'
```

## Schema (`schema_version` 1)

```
{ "schema_version": 1, "revision": <int>, "providers": { "<provider>": {
    "auth_type": "api_key" | "oauth",
    "default_protocol": "openai-chat" | "openai-responses" | "openai-responses-api" | "anthropic-messages"
                        | "google-generate-content",
    "title": "<display name>",
    "endpoints": { "<protocol>": "<https base URL, optional {model}>" },   // one per protocol the provider uses
    "session_header": "<HTTP header name>",                              // optional
    "client_version": "<Codex CLI version>",                             // required for oauth
    "openai_chat": {"include_stream_usage": bool, "include_reasoning_content": bool},   // optional
    "responses":   {"lite": bool},                                                     // optional
    "anthropic":   {"max_tokens": <positive int>},                                     // optional
    "models": { "<exact model id>": {
        "tools": bool, "reasoning": bool,
        "reasoning_levels": ["low", ...],        // optional, needs reasoning=true
        "context_tokens": <positive int>,        // optional, total context window (input + output)
        "protocol": "<one of the five>",         // optional override
        "openai_chat" / "responses" / "anthropic": { ... }   // optional overrides
    } } } } }
```

- `anthropic-messages` needs `anthropic.max_tokens` (model or provider) and `auth_type: api_key`.
- `openai-responses` is the Codex OAuth dialect; `openai-responses-api` is the standard API-key one.
- `google-generate-content` is the native Gemini `generateContent` API.
- No credential field exists on purpose. Endpoints are published so consumers need no provider-specific URLs; a `{model}` in an endpoint is replaced by the model id.
- `revision` increases on every content change (the generator does it). A breaking schema change bumps
  `schema_version`.

## Consumers

Model data is added or changed only here; consumers keep no model facts of their own.

- BlazeAI: all fields (does not support `google-generate-content` yet); accepts and ignores `title`, `endpoints`, `session_header`.
- FluxAI hub: `default_protocol`, model `protocol`, `anthropic.max_tokens`, `tools`, `reasoning`,
  `reasoning_levels`, `responses.lite`, `title`, `endpoints`, `session_header`; a hub source names only a catalog model and a level, the
  relay resolves the rest from here. Maps `openai-chat`→`chat`, `openai-responses-api`→`responses`,
  `anthropic-messages`→`anthropic`, `openai-responses`→`responses` (Codex OAuth),
  `google-generate-content`→`google`. Unknown fields are ignored; a model with an unknown protocol
  is skipped.

## Generation

`model_adapters.json` is generated; never edit it by hand.

- `scripts/generate.py` (Python 3, standard library only — no dependencies) takes the models of each provider from [models.dev](https://models.dev)
  (`tool_call`, `reasoning`, the `effort` reasoning levels, the protocol from the model's SDK package,
  `max_tokens` from `limit.output`, `context_tokens` from `limit.context`), applies `overrides.json`, validates, and raises `revision` only
  when the content changes. A model models.dev drops leaves the catalog.
- `overrides.json` lists the providers and their order. A provider with a `models_dev` block takes all
  models of that models.dev provider, or only the ids in `only`; one without it (Codex OAuth and
  Kie.ai, both fully hand-written) is written by hand. Provider fields are copied as written; an override model is merged field by field
  over the generated one (override wins) or added as written when models.dev lacks it.
- CI (`.github/workflows/ci.yml`) runs the tests and the validator on pushes and pull requests to
  `main`. Separately, a scheduled workflow (`.github/workflows/update-catalog.yml`) regenerates the
  catalog from models.dev daily and commits `model_adapters.json` only when it changed. Changes to
  `overrides.json` are made locally and pushed, as described below.

## Changing models

Corrections, live-tested levels, consumer options, and models models.dev lacks go in `overrides.json`.
A plain refresh from models.dev skips the edit:

```
git pull
# edit overrides.json
python3 -m unittest discover -s scripts -p 'test_*.py'
python3 scripts/generate.py                   # regenerates and validates model_adapters.json
git commit -am "..." && git push
```

## License

MIT — see [`LICENSE`](LICENSE). Model facts are fetched from [models.dev](https://models.dev) at
generation time; the catalog itself contains no credentials, only public provider endpoints and
model ids.
