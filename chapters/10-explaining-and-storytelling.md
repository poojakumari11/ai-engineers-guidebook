# Chapter 10: Explaining and storytelling

Knowing the material is half the job. The other half is explaining it clearly and backing it with real experience. This chapter covers both.

## Explaining RAG to a non-AI colleague

Imagine a product manager who knows Java systems but not AI. A strong two-minute explanation covers a simple analogy and three points interviewers listen for.

**Analogy.** In Java, we query a database with SQL. In RAG, we query a vector database by meaning. We turn the question into numbers, find the most similar chunks of our documents, and hand them to the model as context so it answers from facts instead of guessing.

**The three points that show you have shipped, not just read:**

1. **Why RAG exists.** Models hallucinate and know nothing about your private or recent data. RAG grounds answers in your own documents and lets you cite them.
2. **Cost and latency trade-off.** Retrieval and a longer prompt add time and tokens to every request. We manage that with caching, re-ranking to send fewer chunks, streaming and smaller models for easy steps.
3. **How we know it works.** A golden dataset, retrieval and generation metrics, and regression checks in CI, not impressions.

### A reusable script

> "Large language models are fluent but they can make things up, and they do not know our private documents. RAG fixes this. When a question arrives, we convert it into a vector, search our indexed documents by meaning and by keywords, re-rank the best candidates, and give the top few passages to the model with an instruction to answer only from them and to cite sources. This costs extra latency and tokens on every request, so we cache hot queries, send only the best five chunks and stream the answer. To know it actually works, we keep a golden dataset of real questions and measure retrieval quality and answer faithfulness on every change, the same way we run tests before a release."

Practise it out loud and record yourself. Listen for filler words and long pauses. If you stumble, simplify the sentence rather than speaking faster.

## The story bank

Technical depth gets you into the room. Stories show how you work. Prepare about eight, each with real numbers.

| # | Story theme |
|---|-------------|
| 1 | Your biggest technical win |
| 2 | A failure or incident you owned |
| 3 | A disagreement and how you resolved it |
| 4 | Leading or mentoring others |
| 5 | Working through ambiguity |
| 6 | A hard performance or scale problem |
| 7 | A difficult trade-off you had to make |
| 8 | Learning something new quickly |

### Format

- **Situation** in two lines: context and stakes.
- **Task and action**: what *you* did, using "I" for your own part and "we" for the team.
- **Impact**: numbers such as requests per second, latency, cost, users, incidents avoided.
- **Learning**: what you changed or would change.

### Example: biggest win (fill in with your own facts)

> Situation: Our order service handled around 5,000 requests per second and the P99 latency of 800 ms was causing checkout timeouts.
> Action: I profiled the hot path, added a Redis cache for read-heavy lookups and moved a slow write to a Kafka consumer.
> Impact: P99 dropped from 800 ms to 200 ms, timeouts fell sharply, and infrastructure cost went down by a measurable amount.

Replace the example with your own real numbers. Never invent figures.

### Example: failure story

The failure story matters most for AI companies because they look for ownership, honesty and learning.

- **Situation:** what was happening and what was at risk.
- **What went wrong, including your part:** be specific and avoid blaming others.
- **What you did to fix it, and what you changed so it cannot repeat:** a runbook, an alert, a test, an architecture change.

A good failure story ends with a system improvement, not just an apology.

## Connecting stories to AI engineering

Where honest, link your stories to the themes in this book: reliability under load, cost control, quality measurement, safe rollout, and incident response. These map directly to running LLM systems in production.

## Key takeaways

- Lead with a simple analogy, then cover why, cost and latency, and evals.
- Prepare eight stories with real numbers, including a failure story that shows ownership.
- Practise out loud, not just in your head.

## Check yourself

- Can you explain RAG in two minutes without jargon?
- Do all eight stories have measurable impact?
- Does your failure story show what you personally changed?
