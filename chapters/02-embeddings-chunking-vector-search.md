# Chapter 2: Embeddings, chunking and vector search

RAG (retrieval-augmented generation) rests on three ideas. Learn each well enough to explain it in one line.

| Term | One-line explanation |
|------|---------------------|
| Embedding | Text converted into a list of numbers so that similar meaning ends up close together |
| Chunking | Splitting documents into pieces small enough to search and to fit in a prompt |
| Vector search | Finding the stored chunks whose numbers are closest to the question's numbers |

## Embeddings

"Refund policy" and "How do I get my money back?" share almost no words, yet they mean the same thing. An embedding model maps both to nearby points in a high-dimensional space.

```mermaid
flowchart LR
    T1["Refund policy"] --> M[Embedding model]
    T2["How to get money back?"] --> M
    M --> V1["[0.12, -0.40, 0.88, ...]"]
    M --> V2["[0.10, -0.38, 0.90, ...]"]
    V1 -. close together .- V2
```

Practical points for engineers:

- You almost never train an embedding model. You call one from a provider such as OpenAI, Cohere or Voyage, or run an open-source model yourself.
- You store the resulting vectors in a vector database, for example Postgres with the `pgvector` extension.
- Similarity is usually measured with cosine distance or inner product.
- **If you change the embedding model, all old vectors become useless.** Vectors from different models live in different spaces. You must re-embed and re-index everything. Store the model name and version with each vector.

## Chunking

Chunking is where most RAG systems quietly fail. A great model cannot answer from a chunk that cut the key sentence in half.

Three common strategies:

| Strategy | How it works | Pros | Cons |
|----------|-------------|------|------|
| Fixed size | Split every N tokens (for example 500), often with overlap | Simple and predictable | Breaks sentences and sections |
| Semantic or structural | Split by paragraph, heading or section | Keeps ideas together | Uneven chunk sizes |
| Parent-child | Search small chunks, return the larger parent for context | Precise search with rich context | More storage and logic |

```mermaid
flowchart TB
    D[Document] --> P1[Parent chunk: whole section]
    P1 --> C1[Child: paragraph 1]
    P1 --> C2[Child: paragraph 2]
    P1 --> C3[Child: paragraph 3]
    Q[Query] -. matches .-> C2
    C2 -. return parent .-> P1
```

Parent-child is often the best production choice: the small child gives a sharp match, and the parent gives the model enough surrounding text.

A line worth remembering: **chunking often matters more than the choice of model.**

### What would you chunk in a Java organisation?

- Product requirement documents and design docs
- Runbooks and incident postmortems
- API documentation and code comments
- Support tickets and wiki pages

Each type wants a different strategy. Runbooks split well by heading. Tickets are small and may stay whole. Code is best split by class or method.

Always attach metadata to each chunk: source document, section, last updated date, access permissions. You will need it for filtering, citations and security.

## Vector search with pgvector

Create a table and index:

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE chunks (
  id          BIGSERIAL PRIMARY KEY,
  doc_id      TEXT NOT NULL,
  content     TEXT NOT NULL,
  embedding   VECTOR(1536),
  model       TEXT NOT NULL,       -- which embedding model produced it
  acl_group   TEXT,                -- who may read this chunk
  updated_at  TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX ON chunks USING hnsw (embedding vector_cosine_ops);
```

Query for the five nearest chunks:

```sql
SELECT id, content
FROM chunks
WHERE acl_group = ANY(:userGroups)
ORDER BY embedding <=> :queryEmbedding
LIMIT 5;
```

`<=>` is cosine distance in pgvector. The `WHERE` clause applies access control before anything reaches the model.

### Approximate nearest neighbour indexes

Exact search compares the query to every vector. That is too slow at scale, so databases use approximate indexes:

- **HNSW**: a graph index. Fast queries and high recall, but uses more memory and builds slowly.
- **IVF**: clusters vectors and searches only the nearest clusters. Lighter to build, usually somewhat lower recall.

You trade a little accuracy for a lot of speed. Be ready to explain that trade-off.

## Key takeaways

- Embeddings turn meaning into numbers. Changing the embedding model forces a full re-index.
- Chunking is a design decision with a big effect on answer quality. Parent-child is a strong default.
- Store metadata with every chunk. Filter by permissions at retrieval time.
- Approximate indexes such as HNSW trade a little recall for large speed gains.

## Check yourself

- Can you explain embedding, chunking and vector search in one line each?
- What breaks if you switch embedding models, and how do you migrate safely?
- Which chunking strategy would you pick for runbooks, and why?
