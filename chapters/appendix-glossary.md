# Appendix: Glossary

| Term | Meaning |
|------|---------|
| Agent | A loop in which a model chooses actions, calls tools, reads results and repeats until a goal is met |
| ANN (approximate nearest neighbour) | Fast search that returns very close, but not guaranteed exact, nearest vectors |
| BM25 | A classic keyword ranking function based on term frequency and rarity |
| Chunk | A piece of a document stored and retrieved as one unit |
| Context window | The maximum amount of text (in tokens) a model can read in one request |
| Cosine similarity | A measure of how closely two vectors point in the same direction |
| Cross-encoder | A model that reads the query and a passage together to score relevance, used for re-ranking |
| Embedding | A vector of numbers representing the meaning of text |
| Eval | A repeatable test that measures the quality of an AI system |
| Faithfulness | Whether an answer is supported by the provided context |
| Fine-tuning | Further training a model on examples to change its behaviour |
| Golden dataset | A curated set of questions with expected answers or sources, used for evals |
| Guardrail | A check on inputs, retrieval or outputs that enforces safety and policy |
| Hallucination | A confident but incorrect or invented model output |
| HNSW | A graph-based index for fast approximate vector search |
| Hybrid search | Combining keyword and vector search |
| IVF | An index that clusters vectors and searches only the nearest clusters |
| LLM | Large language model |
| LLM as judge | Using a model to grade another model's output against a rubric |
| MRR | Mean reciprocal rank, a metric for how high the first correct result appears |
| nDCG | A ranking metric that rewards placing relevant results higher |
| pgvector | A Postgres extension that stores and searches vectors |
| Prompt injection | Malicious text that tries to override a model's instructions |
| RAG | Retrieval-augmented generation: retrieve relevant text and supply it to the model |
| Recall@k | The fraction of questions for which the correct item appears in the top k results |
| Re-ranking | Reordering a candidate list with a more accurate model |
| RRF | Reciprocal Rank Fusion, a way to merge ranked lists using ranks only |
| Token | A unit of text a model processes, roughly a word fragment |
| Tool calling | A model requesting that your code run a defined function |
| Vector database | A store optimised for similarity search over vectors |
