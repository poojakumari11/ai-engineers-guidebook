# Chapter 9: Putting it together

This chapter combines everything into one architecture you can draw on a whiteboard and defend in an interview.

## Your Java system and its AI version

Draw the current system on the left and the AI-enabled system on the right. The point is to show what you reuse and what you add.

```mermaid
flowchart LR
    subgraph Before[Current Java system]
        A1[API gateway] --> B1[Service] --> C1[(Database)]
    end
    subgraph After[With AI]
        A2[API gateway] --> B2[Service]
        B2 --> G1[Input guardrails]
        G1 --> Cache{Cache hit?}
        Cache -- Yes --> Resp[Response]
        Cache -- No --> Emb[Embed query]
        Emb --> VDB[(Vector DB + keyword index)]
        VDB --> RR[Re-rank]
        RR --> LLM[LLM]
        LLM --> G2[Output guardrails]
        G2 --> Resp
        B2 -. tools .-> API[Internal APIs]
        KS[Kill switch] -. controls .-> LLM
    end
```

New components: embedding step, vector and keyword index, re-ranker, LLM, guardrails, cache, kill switch, eval pipeline and AI-specific observability. Reused components: gateway, auth, service layer, database, queues, tracing, deployment.

## Offline: how data gets into the index

```mermaid
flowchart LR
    S[Sources: docs, tickets, runbooks] --> I[Ingest]
    I --> C[Clean and chunk]
    C --> M[Attach metadata and permissions]
    M --> E[Embed]
    E --> V[(Vector DB)]
    M --> K[(Keyword index)]
    CH[Change events] --> I
```

Design points to mention:

- Use change events or a nightly job to keep the index fresh.
- Make ingestion idempotent and re-runnable.
- Version chunks and embeddings so you can re-index safely.
- Delete or update chunks when source documents change.

## Worked design: an internal support assistant

**Goal.** Engineers ask questions about runbooks and past incidents and get answers with links.

**Clarify first.** Who are the users? How many questions per second? What latency is acceptable? Which documents are confidential? What is the cost of a wrong answer?

**Design.**

1. Ingest runbooks, postmortems and wiki pages. Split by heading, keep parent sections, store ACLs.
2. At query time: apply input guardrails, embed, run hybrid search filtered by the user's groups, take the top 20, re-rank to the top 5.
3. Build a prompt that tells the model to answer only from the supplied passages and to cite passage IDs, and to say it does not know otherwise.
4. Stream the answer. Check citations. Show source links.
5. Offer a tool such as `getServiceOwner(service)` for questions that need live data.

**Quality.** Golden set of real questions, nightly eval run, regression gate in CI, thumbs up and down in the UI feeding new test cases.

**Operations.** Per-stage tracing, token and cost dashboards, per-team quotas, kill switch with fallback to keyword search.

**Failure modes.**

| Failure | Mitigation |
|---------|-----------|
| Stale index | Change-event ingestion, show "last updated" |
| Model provider outage | Timeout, retry, fallback to search results only |
| Wrong or invented answer | Grounding prompt, citation check, "I don't know" path |
| Data leak across teams | ACL filter in the retrieval query |
| Cost spike | Quotas, caching, budget alerts |
| Prompt injection from a document | Treat docs as data, minimal tool power, logging |

## How to present it in an interview

1. Clarify requirements and constraints.
2. Draw the request path and the ingestion path.
3. Explain each component and why it exists.
4. Cover quality (evals), safety (guardrails), and operations (observability, cost, latency).
5. Discuss trade-offs and what you would do differently at ten times the scale.
6. Mention how you would roll out safely: shadow mode, small percentage of users, kill switch.

## Key takeaways

- You reuse most of your backend, and add retrieval, a model, guardrails, evals and AI-specific observability.
- Show both the online request path and the offline ingestion path.
- Always discuss failure modes, quality measurement and rollout.

## Check yourself

- Can you redraw both diagrams from memory in under five minutes?
- Which three components would you cut for a first version, and why?
