# Catalog schema

WHAT: The `schema_version` 1 contract of `model_adapters.json`, shared by BlazeAI and FluxAI.
HOW: `scripts/validate.py` enforces the schema strictly at generation and validation time; consumers validate the fields they use and ignore the rest.

## Scope

The catalog document structure, protocol values, and validation rules. How the catalog is produced is specified in [generator](generator.md).

## Requirements

### [X] Schema version 1 structure and protocols

- Root: `schema_version` (must be 1), `revision` (positive integer, raised by the generator on every content change), and `providers` (non-empty object).
- Provider: `auth_type` (`api_key` or `oauth`), `default_protocol`, `title`, `endpoints`, and `models` are required; `client_version` is required for `oauth`, optional otherwise; `session_header`, `openai_chat`, `responses`, and `anthropic` are optional.
- Model: `tools` and `reasoning` (booleans) are required; `reasoning_levels`, `protocol`, `openai_chat`, `responses`, `anthropic`, and `context_tokens` are optional. A model `protocol` overrides the provider `default_protocol`. `context_tokens` is a positive integer: the model's total context window (input + output) in tokens.
- Protocols: `openai-chat`, `openai-responses` (the Codex OAuth dialect), `openai-responses-api` (the standard API-key dialect), `anthropic-messages`, and `google-generate-content` (the native Gemini `generateContent` API).
- `openai_chat` holds booleans `include_stream_usage` and `include_reasoning_content`; `responses` holds boolean `lite`; `anthropic` holds positive integer `max_tokens`.
- `endpoints` maps a protocol to its https base URL; an endpoint is required for the provider's `default_protocol` and for every per-model `protocol` in use.
- `anthropic-messages` models require an effective `anthropic.max_tokens` (from the model block, else the provider block) and `auth_type: api_key`. An `anthropic` block is valid only on `anthropic-messages` models.

Sources: `scripts/validate.py` (`validate`, `check_model`, `PROTOCOLS`), `model_adapters.json`

### [X] Strict validation, no credentials

- Unknown fields are rejected at the root, provider, model, and option-block levels: the publisher is strict, while consumers ignore fields they do not use.
- No credential field exists in the schema; any credential-shaped field is rejected as an unknown field.
- `title` is a required non-empty string. `session_header`, when present, is a non-empty HTTP token (RFC 7230 tchar). `client_version` is an HTTP token too: the Codex CLI version consumers report to the ChatGPT backend; raise it to the latest Codex release when adding ChatGPT models.
- Each endpoint is an absolute https URL with a host, no userinfo, query, or fragment, and no placeholder other than `{model}`, which consumers replace with the model id.
- `reasoning_levels` requires `reasoning: true` and is a non-empty list of at most 16 unique entries matching `^[a-z0-9_-]+$`.
- Model ids are non-empty and contain no wildcards.

Sources: `scripts/validate.py` (`check_url`, `check_levels`, `check_block`, `check_provider_fields`), `scripts/test_generate.py`

## Constraints

- Consumers are external: BlazeAI and FluxAI fetch the raw catalog from `main` over HTTPS (ETag), validate the fields they use, and cache the last valid copy.
- A new protocol value needs support in the consumers first; both reject an unknown protocol.
- Breaking schema changes bump `schema_version` and are coordinated with both consumers.
- Provider `title`, `endpoints`, `session_header`, and `client_version` are hand-written in `overrides.json`; see [generator](generator.md).
