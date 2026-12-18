# Chapter 3: Hybrid search and re-ranking

Vector search is good at meaning. It is weak at exact strings. Real users search for both, so production systems combine two kinds of search and then sharpen the result with a re-ranker.

## Two kinds of search

| | Keyword search (BM25) | Vector search |
|---|---|---|
| Good at | Exact IDs, error codes, names: "Ticket 12345", "ERR_CONN_RESET" | Meaning: "Why is payment failing?" |
| Weak at | Synonyms and paraphrases | Rare tokens and exact identifiers |
| Typical engine | Postgres full-text, OpenSearch, Elasticsearch | pgvector, dedicated vector DB |

**Hybrid search** runs both and merges the results.

## The full pipeline

```mermaid
flowchart LR
    Q[User query] --> E[Embed]
    E --> H[Hybrid search: vector + keyword]
    H --> T20[Top 20]
    T20 --> R[Re-rank]
    R --> T5[Top 5]
    T5 --> P[Prompt + context]
    P --> L[LLM]
    L --> A[Answer + citations]
```

Read it left to right:

1. **Embed** the question.
2. **Hybrid search** returns candidates from both vector and keyword search.
3. Keep the **top 20**. This stage is tuned for recall: do not miss the right chunk.
4. **Re-rank** with a more accurate model and keep the **top 5**. This stage is tuned for precision.
5. Build the **prompt** with those five chunks.
6. The **LLM** writes an answer and cites which chunks it used.

## Merging two result lists: Reciprocal Rank Fusion

Keyword scores and vector scores are on different scales, so you cannot just add them. Reciprocal Rank Fusion (RRF) uses only the rank in each list:

`score(doc) = sum over lists of 1 / (k + rank)`, with k commonly set to 60.

```java
import java.util.*;

public final class Rrf {
    private static final int K = 60;

    public static List<String> fuse(List<List<String>> rankedLists, int limit) {
        Map<String, Double> scores = new HashMap<>();
        for (List<String> list : rankedLists) {
            for (int i = 0; i < list.size(); i++) {
                int rank = i + 1;
                scores.merge(list.get(i), 1.0 / (K + rank), Double::sum);
            }
        }
        return scores.entrySet().stream()
                .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
                .limit(limit)
                .map(Map.Entry::getKey)
                .toList();
    }
}
```

A document that ranks well in both lists rises to the top. It is simple, robust and needs no tuning of score scales.

## Re-ranking

Search compares the query and each chunk separately. A **cross-encoder re-ranker** reads the query and one chunk together and scores how well that chunk answers that question. It is more accurate but too slow to run on millions of chunks, so you run it only on the top 20.

```mermaid
flowchart LR
    S[Fast search: millions of chunks] --> C[20 candidates]
    C --> X[Slow accurate re-ranker]
    X --> F[5 best chunks]
```

Cost: a little extra latency, often 100 to 300 ms. Benefit: a large improvement in answer quality. This is one of the best returns on investment in RAG.

## Sizing your system

Always do the arithmetic in an interview. Example with stated assumptions:

- 1 million documents, about 2,000 tokens each, so 2 billion tokens in total
- Chunks of about 500 tokens, so 4 chunks per document and about 4 million chunks
- Embedding dimension 1536 stored as 4-byte floats, so about 6 KB per vector
- Vector storage: 4 million x 6 KB, roughly 24 GB, plus index overhead
- Chunk text: 2 billion tokens, roughly 8 GB of raw text
- One-time embedding cost: 2 billion tokens times your provider's price per token

Consequences: the working set may not fit in memory on a small instance, so consider smaller dimensions, quantisation or a dedicated vector database.

## A Java-side optimisation: cache hot queries

Embedding the same popular question again and again wastes money and time. Cache the query embedding, or even the final retrieval result, in Redis.

```java
public float[] embedCached(String query) {
    String key = "emb:" + modelVersion + ":" + sha256(normalise(query));
    float[] cached = redis.getVector(key);
    if (cached != null) return cached;
    float[] vector = embeddingClient.embed(query);
    redis.setVector(key, vector, Duration.ofHours(24));
    return vector;
}
```

Include the model version in the key. Otherwise, after you change models, the cache returns vectors from the wrong space.

## Why did my RAG return a wrong answer?

Work through the pipeline in order.

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| The right passage is not in the retrieved set | Bad chunking or weak retrieval | Change chunk strategy, add hybrid search, raise candidate count |
| The right passage is retrieved but ranked low | No re-ranking | Add a re-ranker |
| The right passage is in the prompt but the answer is wrong | Prompt or model issue | Tighten instructions, reduce noise, require citations |
| Answers are out of date | Stale index | Incremental re-indexing with timestamps |

The three headline reasons: **bad chunking, bad retrieval, no re-ranking.**

## Key takeaways

- Hybrid search covers both exact terms and meaning.
- Retrieve broadly (top 20), then re-rank narrowly (top 5).
- RRF merges ranked lists without score tuning.
- Do capacity maths: chunks, vector size, storage, embedding cost.
- Debug RAG stage by stage, not by guessing.

## Check yourself

- Why is keyword search still needed when you have vector search?
- Why not re-rank all documents instead of the top 20?
- Walk through a wrong answer and say which stage you would inspect first.
