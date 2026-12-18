# Chapter 4: RAG vs fine-tuning

A common interview question: "Would you use RAG or fine-tuning?" The honest answer is "it depends", and the skill is explaining what it depends on.

## The core difference

- **RAG** gives the model fresh information at question time by putting retrieved text in the prompt.
- **Fine-tuning** changes the model's behaviour by training it further on examples.

A useful rule: **RAG changes what the model knows right now. Fine-tuning changes how the model behaves.**

## When to use which

| Need | Better fit |
|------|-----------|
| Knowledge changes often (docs, policies, tickets) | RAG |
| Answers must include citations | RAG |
| Different users may see different data (access control) | RAG |
| A consistent style, tone or output format | Fine-tuning |
| A narrow task where a small, fast model must be reliable | Fine-tuning |
| Lower latency by using a shorter prompt | Fine-tuning |
| Not sure yet | Start with prompting, then add RAG |

```mermaid
flowchart TD
    S[Start: model gives wrong or weak results] --> Q1{Is it missing facts or private data?}
    Q1 -- Yes --> RAG[Add RAG]
    Q1 -- No --> Q2{Is style, format or behaviour inconsistent?}
    Q2 -- Yes --> PR[Improve prompt and examples first]
    PR --> Q3{Still inconsistent at scale?}
    Q3 -- Yes --> FT[Consider fine-tuning]
    Q3 -- No --> Done[Ship it]
    Q2 -- No --> Done
    RAG --> Q2
```

Most production systems use **RAG plus good prompting**. Fine-tune only when you can show prompting and RAG are not enough.

## Cost shape

| | Upfront cost | Per-request cost |
|---|---|---|
| RAG | Build ingestion and index | Retrieval plus longer prompts on every call |
| Fine-tuning | Data preparation, training runs, evaluation | Often lower, with shorter prompts |

Say this in an interview: "Fine-tuning has an upfront cost, RAG has a per-query cost. I would model both at expected traffic."

Fine-tuning also needs retraining when knowledge changes, and it cannot show you where an answer came from.

## Quick recap

> **RAG** is required when information keeps changing, when I need citations, and when I need access control. The LLM doesn't need to memorise anything. It retrieves at query time.
>
> **Fine-tuning** is for when I need output in a specific style or format, stable behaviour, and low latency. But fine-tuning doesn't reliably teach facts, it teaches behaviour. If I fine-tune on today's docs, they will be stale tomorrow and the model can still hallucinate.
>
> **Trade-off:** RAG costs me per query, in latency and tokens. Fine-tuning costs me upfront, to train and evaluate. In production, most systems start with RAG plus prompting, and fine-tune only when they need a consistent style or a shorter prompt. I never use fine-tuning as a replacement for retrieval.

## Key takeaways

- RAG supplies knowledge. Fine-tuning shapes behaviour.
- Prompting first, RAG next, fine-tuning last and only with evidence.
- Compare cost as upfront versus per-query, at your real traffic.

## Check yourself

- Give one case where fine-tuning is clearly the wrong choice.
- How would you decide, with data, that fine-tuning is worth it?
