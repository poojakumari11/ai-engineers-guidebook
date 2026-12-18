# Chapter 7: Evals

Evals are to LLM apps what automated tests are to Java services. Without them you are shipping on vibes. Model outputs vary, so you need a repeatable way to measure quality and catch regressions.

## The golden dataset

A golden dataset is a curated set of realistic questions with the expected outcome.

| Field | Example |
|-------|---------|
| Question | "What is the refund window for annual plans?" |
| Expected source | `policy-refunds.md`, section 2 |
| Reference answer or key facts | "30 days from purchase" |
| Tags | refunds, policy, easy |

How to build it:

1. Start with 50 to 100 real user questions from logs, tickets or interviews with users.
2. Add hard cases: ambiguous questions, questions with no answer, exact-ID lookups, multi-step questions.
3. Include "should refuse" cases.
4. Have a subject expert verify the expected answers.
5. Grow it every time production finds a failure.

## Evaluate retrieval and generation separately

If the final answer is wrong, you need to know which half failed.

```mermaid
flowchart LR
    Q[Question] --> R[Retrieval]
    R --> G[Generation]
    G --> A[Answer]
    R -. retrieval metrics .-> M1[recall at k, MRR, nDCG]
    G -. generation metrics .-> M2[faithfulness, relevance, correctness]
```

### Retrieval metrics

- **Recall@k**: was the correct chunk in the top k results?
- **MRR (mean reciprocal rank)**: how high did the first correct chunk rank?
- **nDCG**: ranking quality when several chunks are relevant.

### Generation metrics

- **Faithfulness (groundedness)**: does the answer stay within the retrieved context?
- **Answer relevance**: does it actually address the question?
- **Correctness**: does it match the reference facts?
- **Citation accuracy**: do the citations support the claims?

## Scoring methods

| Method | Good for | Watch out for |
|--------|----------|---------------|
| Exact or rule-based checks | IDs, formats, required phrases | Too rigid for free text |
| LLM as judge | Scale across free-text answers | Judge bias and variance; calibrate against human labels |
| Human review | Final truth and calibration | Slow and expensive; sample strategically |

Tip: when using an LLM judge, give it a clear rubric, ask for reasoning, and spot-check it against human grades regularly.

## Evals in your workflow

```mermaid
flowchart LR
    C[Change: prompt, chunking, model] --> E[Run eval suite]
    E --> D{Better than baseline?}
    D -- Yes --> S[Ship]
    D -- No --> F[Fix or revert]
    S --> P[Monitor production]
    P --> N[Add new failures to dataset]
    N --> E
```

- Run the suite in CI for every change to prompts, chunking, embeddings, models or retrieval settings.
- Track scores over time and set pass thresholds.
- Compare against a baseline, and look at slices, not only averages.
- Add online signals: thumbs up or down, edits, escalations to a human.

## Key takeaways

- A golden dataset is the foundation. Build it from real questions and keep growing it.
- Measure retrieval and generation separately.
- LLM judges scale well but must be calibrated.
- Evals belong in CI and in production monitoring.

## Check yourself

- If answer quality drops after a prompt tweak, how would you prove it?
- Which metric tells you retrieval is the problem, not the model?
- How would you handle questions that have no answer in the corpus?
