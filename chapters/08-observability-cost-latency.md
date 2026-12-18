# Chapter 8: Observability, cost and latency

Once the system is live, you need to see inside it. Every stage of the pipeline can be slow, expensive or wrong, so trace them separately.

## What to trace

```mermaid
flowchart LR
    A[Request] --> B[Embed]
    B --> C[Search]
    C --> D[Re-rank]
    D --> E[Prompt build]
    E --> F[LLM call]
    F --> G[Guardrails]
    G --> H[Response]
```

Create a trace span for each box, using the same tooling you already use for microservices, for example OpenTelemetry.

Record for each request:

- Latency per stage, and time to first token for streaming
- Input and output token counts, and estimated cost
- Retrieved chunk IDs and scores
- Model name and version, prompt version, embedding model version
- Guardrail outcomes and tool calls
- User feedback, and an anonymised request ID for debugging

Be careful with privacy. Redact or hash sensitive content in logs, and set retention limits.

## A latency budget

Set a target for the whole request, then divide it. The numbers below are illustrative only.

| Stage | Typical range |
|-------|---------------|
| Embed query | 20 to 50 ms |
| Hybrid search | 30 to 100 ms |
| Re-rank | 100 to 300 ms |
| LLM time to first token | 500 ms to 2 s |
| LLM full generation | 2 to 10 s |

Tactics:

- **Stream** the answer so users see text immediately. Perceived latency matters most.
- **Run in parallel** where possible, for example vector and keyword search together.
- **Cache** embeddings, retrieval results and, for repeated questions, whole answers.
- **Use a smaller model** for easy tasks such as classification or query rewriting.
- **Set timeouts and fallbacks** at every network call.

## Controlling cost

Cost per request is roughly: `(input tokens x input price) + (output tokens x output price) + embedding and search costs`.

| Lever | How it helps |
|-------|-------------|
| Fewer, better chunks | Shorter prompts. Re-ranking helps here. |
| Prompt caching and response caching | Avoid paying for repeated content |
| Model routing | Cheap model for simple requests, strong model for hard ones |
| Output limits | Cap `max_tokens` and ask for concise answers |
| Per-user quotas | Prevent runaway usage and abuse |
| Budgets and alerts | Catch cost spikes before the invoice does |

## Reliability patterns you already know

- Timeouts, retries with backoff and jitter, circuit breakers
- Rate limiting and load shedding
- Graceful degradation: fall back to plain search or a cached answer
- Versioning and gradual rollout of prompts and models, with the ability to roll back

## Key takeaways

- Trace each pipeline stage, and log tokens, cost and versions.
- Stream, cache, parallelise and route models to meet latency and cost goals.
- Apply familiar reliability patterns, and always keep a fallback.

## Check yourself

- What would you put on a dashboard for an AI feature?
- How would you cut cost by 50 percent without hurting quality, and how would you prove it?
- What happens to your user experience when the model provider returns errors?
