# Answer guide

Use this after you have answered the questions in [Chapter 11](chapters/11-self-assessment.md) on your own. These are the key points a strong answer covers, not word-for-word answers. Score 2 for all or nearly all points, 1 for some, 0 for few.

## Part A: Foundations

1. Prompt, retrieval (RAG), tools, guardrails, evals, observability. Prompt shapes the request; retrieval supplies facts; tools let the model act; guardrails enforce safety; evals measure quality; observability shows production behaviour.
2. Left: API, service, database. Right: adds embedding step, vector and keyword index, re-ranker, LLM, guardrails, cache, kill switch, evals, AI observability.
3. Latency (stream, cache, budgets per stage), cost (cache, route models, quotas, budgets), hallucination (grounding, citations, evals).

## Part B: Retrieval

4. Embedding: meaning as numbers. Chunking: splitting documents into searchable pieces. Vector search: finding the nearest vectors to the query.
5. Old vectors are incompatible, so re-embed everything. Migrate by building a new index in parallel with a model version tag, dual-read or shadow test, then switch over and delete the old index.
6. Fixed size is simple but cuts sentences. Semantic keeps ideas together. Parent-child searches small and returns larger context. Runbooks: split by heading, parent-child works well.
7. Keyword search is best for exact IDs and rare terms. Vector search is best for meaning and paraphrase. Together they cover both.
8. Merge ranked lists using the sum of 1 / (k + rank), usually k = 60. It avoids comparing different score scales and rewards documents that rank well in several lists.
9. First stage is cheap and tuned for recall. The re-ranker is accurate but slow, so it runs only on a small candidate set. This raises precision and sends fewer, better chunks to the LLM.
10. Check in order: was the right chunk retrieved? Was it ranked high? Was it in the prompt? Did the model use it correctly? Look at chunking, retrieval, re-ranking, then prompt and model.
11. About 4 million chunks (2 billion tokens / 500). Vector size about 1536 x 4 bytes = 6 KB, so roughly 24 GB plus index overhead. Assumptions must be stated. Mention one-time embedding cost and memory implications.
12. Key by hash of normalised query plus embedding model version. Set a time to live. Never reuse across model changes.

## Part C: Choosing approaches

13. RAG for changing knowledge, citations and access control. Fine-tuning for style, format, or a small fast model on a stable task. Cost: fine-tuning is upfront, RAG is per query. Start with prompting and RAG.
14. Fine-tuning is poor at storing facts reliably, cannot cite, is hard to update, and cannot enforce per-user access. Use RAG for knowledge and consider fine-tuning only for behaviour.

## Part D: Tools, guardrails and safety

15. The model returns a structured request. Your service validates, authorises and executes it, then returns the result to the model. The model never runs the code.
16. Least privilege, run with the user's permissions, validate arguments, confirm risky actions, idempotent writes, loop limits, audit logging.
17. Injected instructions in text, such as a document saying to email data out. Defences: treat documents as data, minimal tool power, confirmation, monitoring, no single control relied on.
18. In the retrieval query, filtering by the user's groups before anything reaches the model. Not by asking the model to hide content.
19. Feature flag around the model call, fallback to plain search or cached answers, switchable without deployment, plus alerts that trigger it.
20. Maximum steps, time limit and token budget, per-user quotas, repeated-call detection, cost alerts.

## Part E: Quality and operations

21. Start from real questions, add hard and unanswerable cases, expert-verified answers or sources, tag them, and grow the set from production failures.
22. Retrieval: recall@k, MRR, nDCG. Generation: faithfulness, answer relevance, correctness, citation accuracy.
23. Strength: scales to free-text answers. Risks: bias, inconsistency, drift. Mitigate with clear rubrics, reasoning, calibration against human labels, and spot checks.
24. Run the suite on every change, compare to baseline with thresholds, then monitor production with user feedback and sampled review, and feed failures back into the dataset.
25. Per-stage latency, time to first token, tokens and cost, error and fallback rates, guardrail triggers, retrieval scores, feedback, versions.
26. Latency: streaming, parallel search, caching, smaller models, timeouts. Cost: fewer chunks, caching, model routing, output limits, quotas. Verify with the eval suite and compare to baseline.

## Part F: System design

27. Cover requirements, ingestion with chunking and ACLs, query path with hybrid search and re-ranking, grounded prompt with citations, streaming, guardrails, evals, observability, cost controls, kill switch.
28. Stale index, provider outage, hallucination, data leakage, cost spike, prompt injection, each with a mitigation.
29. Shadow mode, internal users, small percentage rollout, monitoring and eval gates at each step, kill switch, clear rollback.
30. Shard or scale the index, caching layers, async ingestion, model routing, rate limiting, capacity planning, cost forecasting.

## Part G: Communication

31. Simple analogy plus three points: why RAG (hallucination and private data), cost and latency trade-offs with mitigations, and evals for knowing it works. No jargon, under two minutes.
32. Clear situation, your personal actions, quantified impact, a learning.
33. Honest account of what went wrong including your part, the fix, and the system change that prevents repeats. No blaming others.
