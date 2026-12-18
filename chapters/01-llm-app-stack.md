# Chapter 1: The LLM app stack

A production LLM app is much more than "call ChatGPT". Think of the model as one component, like a database, surrounded by the engineering that makes it reliable.

## The six parts

| Part | Question it answers | Java analogy |
|------|--------------------|--------------|
| Prompt | What do we ask the model, and how? | A request template with validation rules |
| Retrieval (RAG) | What facts does the model need? | A repository or DAO layer |
| Tools | What actions can the model trigger? | Calling your internal service APIs |
| Guardrails | What must never go in or come out? | Input validation and security filters |
| Evals | How do we know it works? | Automated tests |
| Observability | What is happening in production? | Logs, metrics, traces |

```mermaid
flowchart LR
    U[User] --> P[Prompt]
    P --> R[Retrieval - RAG]
    R --> T[Tools]
    T --> G[Guardrails]
    G --> A[Answer]
    E[Evals] -. test .-> P
    E -. test .-> R
    O[Observability] -. watch .-> P
    O -. watch .-> G
```

Evals and observability are not steps in the request path. They wrap the whole system, the same way tests and monitoring wrap a normal service.

## Your Java service, before and after

A typical Java backend request looks like this:

```mermaid
flowchart LR
    A[API] --> B[(Database)] --> C[Response]
```

An LLM-powered version adds several stages:

```mermaid
flowchart LR
    A[API] --> B[Embed query]
    B --> C[(Vector DB)]
    C --> D[Top 5 chunks]
    D --> E[Prompt + context]
    E --> F[LLM]
    F --> G[Guardrail]
    G --> H[Response]
```

Everything you know still applies: timeouts, retries, caching, auth, rate limits, tracing. The new parts are the embedding step, the vector store and the model call.

## What breaks first

If you add AI to an existing Java backend, three things break first:

1. **Latency.** A database query takes milliseconds. A model call takes seconds. Stream responses and set a latency budget per stage.
2. **Cost.** Every request now costs tokens. A traffic spike is also a billing spike. Cache, limit and monitor spend.
3. **Hallucination.** The model can state wrong things confidently. Ground answers in retrieved documents, require citations and test with evals.

If you can say these three out loud without notes, you understand the shape of the problem.

## Key takeaways

- A production LLM app has six parts: prompt, retrieval, tools, guardrails, evals, observability.
- The model is one component. Most engineering effort goes around it.
- Your existing backend skills transfer directly. Latency, cost and hallucination are the new failure modes.

## Check yourself

- Can you draw the six parts from memory?
- Can you explain why evals and observability sit outside the request path?
- What three things break first when you add AI to a Java service?
