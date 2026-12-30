# Catalog generator

WHAT: `model_adapters.json` is generated locally from models.dev plus the hand-written `overrides.json` and pushed.
HOW: `scripts/generate.py` (stdlib) maps models.dev model facts to schema version 1, applies the overrides, validates with `scripts/validate.py`, and raises `revision` only when the providers change.

## Scope

Generation from models.dev, the hand-written overrides layer, and the local update procedure. The catalog schema is specified in [schema](schema.md); consumer behavior in BlazeAI and FluxAI is external.

## Requirements

### [X] Generation from models.dev

- Inputs: `https://models.dev/api.json` (or a local copy given with `--models-dev FILE`), `overrides.json`, and the current `model_adapters.json`.
- `overrides.json` lists the catalog providers in output order. A provider with `models_dev: {provider, only?, exclude?}` takes all models of that models.dev provider, or only the ids listed in `only`; ids listed in `exclude` never enter the catalog, even when models.dev lists them. A provider without that block is written entirely by hand.
- Per models.dev model: `tools` from `tool_call`; `reasoning` from `reasoning`; `reasoning_levels` from the values of the first `effort` reasoning option, only when `reasoning` is true (other option kinds give no levels); `context_tokens` from `limit.context` when it is a positive integer; protocol from the model's SDK package (`provider.npm` of the model, else of the models.dev provider): `@ai-sdk/anthropic` → `anthropic-messages`, `@ai-sdk/openai` → `openai-responses-api`, `@ai-sdk/google` → `google-generate-content`, any other → `openai-chat`. `protocol` is written only when it differs from the provider's `default_protocol`; `anthropic.max_tokens` comes from `limit.output` for `anthropic-messages` models.
- Models models.dev marks deprecated are kept. A model models.dev drops leaves the catalog. An `only` id missing from models.dev is skipped with a note on stderr, so a retired model never breaks a run. An `exclude` id missing from models.dev is ignored.
- An unknown models.dev provider name is an error.

Sources: `scripts/generate.py` (`generated_model`, `sdk_protocol`, `effort_levels`, `generated_models`), `scripts/validate.py` (`validate`)

### [X] Hand-written providers and override models

- A provider without a `models_dev` block is fully hand-written in `overrides.json`: `openai-chatgpt-oauth` (Codex OAuth) and `kie`.
- Provider fields other than `models_dev` and `models` are copied as written, including `title`, `endpoints`, and the optional `session_header` and `client_version`.
- Each override model is merged field by field over the generated entry with the same id (the override wins); an override model absent from models.dev is added as written.
- Output models are sorted by id per provider, written as 2-space JSON.

Sources: `overrides.json`, `scripts/generate.py` (`build_provider`, `build_providers`)

### [X] Generated file, revision rule, and failure behavior

- `model_adapters.json` is never edited by hand; it is written only by the generator.
- When the generated providers equal the current ones, the file is left untouched and the run exits 0. Otherwise `revision` is the current revision plus 1.
- The new document is validated before it is written. Any fetch, parse, unknown-provider, or validation error exits 1 and leaves the file unchanged.

Sources: `scripts/generate.py` (`main`)

## Constraints

- models.dev is untrusted input: the generated document must pass the strict validator before it is written.
- Providers may limit the models.dev set with `only`; models outside the list do not enter the catalog. Providers may drop individual models.dev models with `exclude` when the provider no longer offers them although models.dev still lists them.
- A model dropped by models.dev disappears from the catalog at the next pushed regeneration; a consumer source that still names it no longer resolves.
- Correction of earlier documentation: providers without a `models_dev` block are not only Codex OAuth — `kie` is also fully hand-written.
- CI (`.github/workflows/ci.yml`) runs the unit tests and the validator on pushes and pull requests to `main` and never writes the catalog. A separate scheduled workflow (`.github/workflows/update-catalog.yml`) refreshes the catalog from models.dev daily (and on manual dispatch): it runs the tests, validates through the generator, and commits `model_adapters.json` only when it changed.
- Update procedure: `git pull`, edit `overrides.json` if needed, run the tests and `scripts/generate.py`, commit, push.
