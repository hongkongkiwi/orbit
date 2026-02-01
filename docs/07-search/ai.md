# AI and Embeddings

**Status:** Partially Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies AI-related capabilities including embedding generation,
model inference, and SDK APIs.

## Goals

- Provide first-class embedding generation and vector search.
- Allow server-side model inference for actions.
- Support managed model providers and self-hosted models.

## Embeddings (Specified)
### API

```text
embedding = await ai.embed({
  model: "text-embedding-3",
  input: "hello world"
})
```

Embedding response shape (planned):

```text
{ vector: [f32...], model: "text-embedding-3", usage: { input_tokens } }
```

### Provider Config (Specified)
Providers are defined in deployment config:

```text
ai_providers:
  openai:
    base_url: "https://api.openai.com"
    secret_id: "openai_key"
models:
  text-embedding-3:
    provider: "openai"
    type: "embedding"
```

Provider fields (planned):

- `base_url`: optional override for proxy/self-hosted
- `secret_id`: reference to secrets manager
- `timeout_ms`: per-request timeout
- `headers`: additional static headers

Model fields (planned):

- `provider`: provider name
- `type`: `embedding` | `completion` | `moderation`
- `dimensions`: required for embeddings
- `max_tokens`: optional cap

### Storage

- Embeddings are stored as vectors in tables.
- Vector indexes reference embedding fields.

### Determinism

- Embedding generation is only allowed in actions.
- Queries and mutations remain deterministic.

## Inference (Specified)
### API

```text
response = await ai.complete({
  model: "gpt-4o-mini",
  messages: [...],
  temperature: 0.2
})
```

### Hosting Modes

- Managed provider APIs (default).
- Self-hosted model endpoints (optional).

Managed AI service (planned):

- Optional managed proxy for cloud deployments.
- Provides centralized rate limiting and caching.
- Provider keys are stored only in the control plane.

Inference options (planned):

- `max_tokens`, `temperature`, `top_p`
- `stop`: array of stop sequences
- `presence_penalty`, `frequency_penalty` (provider permitting)

## Streaming Inference (Specified)
Actions can request streaming responses for large outputs:

```text
stream = await ai.complete_stream({
  model: "gpt-4o-mini",
  messages: [...],
  temperature: 0.2
})
for await (event of stream) {
  // handle delta events
}
```

Event model (conceptual):

```text
{ type: "delta", delta: "partial text" }
{ type: "done", output_text: "...", finish_reason: "stop", usage: {...} }
{ type: "error", code: "timeout", message: "..." }
```

- Streaming is actions-only; queries/mutations remain deterministic.
- Usage is reported on the final `done` event when available.
- If the stream is interrupted, partial usage is still counted.

## Pipelines (Specified)
- Background jobs can generate embeddings for new records.
- Ingestion pipelines can auto-embed on insert.
- Batching is supported for throughput.

Example trigger (planned):

```text
embeddings:
  table: "docs"
  field: "content"
  model: "text-embedding-3"
```

Pipeline rules (planned):

- Pipelines run in actions/scheduler context.
- Backfills are chunked with batch size limits.
- Embedding failures are retried with backoff.

## Limits and Billing

- AI usage counts toward plan quotas.
- Per-model rate limits and token caps apply.
- Errors may include `rate_limit`, `quota_exceeded`, and `timeout`.

## Usage Metering (Specified)
Each AI request emits a usage record for billing and quotas.

Usage record (conceptual):

```text
{
  request_id: "uuid",
  deployment_id: "dep_123",
  model: "gpt-4o-mini",
  provider: "openai",
  kind: "completion" | "embedding" | "moderation",
  input_tokens: 123,
  output_tokens: 456,
  total_tokens: 579,
  batch_size: 1,
  duration_ms: 842,
  status: "ok" | "error",
  error_code: optional string
}
```

Counters are aggregated per minute, hour, and day and exported to the
usage/billing system. Providers that do not return token counts must be
estimated using model metadata or accounted as bytes.

## Inference Request/Response (Specified)
```text
request: { model, messages, temperature, max_tokens }
response: { output_text, usage: { input_tokens, output_tokens } }
```

Expanded response shape (planned):

```text
{
  output_text: "...",
  finish_reason: "stop" | "length" | "error",
  usage: { input_tokens, output_tokens, total_tokens },
  provider: "openai",
  model: "gpt-4o-mini"
}
```

## SDK Surface (Specified)
```text
ai.embed(...)
ai.complete(...)
ai.complete_stream(...)
ai.moderate(...)
```

Moderation response (planned):

```text
{ flagged: bool, categories: { ... }, scores: { ... } }
```

## Security

- Provider keys stored as secrets.
- Requests are audited and logged.
