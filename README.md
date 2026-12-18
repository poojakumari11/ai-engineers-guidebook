# The Guidebook for AI Engineers

*A practical guide for backend and Java engineers moving into AI engineering.*

A practical handbook for backend engineers with a strong Java background who want to move into AI engineering roles at AI-native and big-tech companies.

You already know how to build reliable services: APIs, databases, caches, queues, monitoring. This book shows how those skills carry over to LLM applications, and which new ideas you must add: embeddings, retrieval, tool calling, guardrails, evals.

## Who this is for

- Java and backend engineers moving toward AI engineering roles
- Engineers preparing for interviews that mix system design with LLM knowledge
- Anyone who wants one place to revise the core ideas quickly

## How to read this book

1. Read the chapters in order. Each one builds on the previous one.
2. Every chapter ends with **Key takeaways** and a short **Check yourself** list.
3. When you finish, go to [Chapter 11: Self-assessment](chapters/11-self-assessment.md). It has open questions, and you answer them in your own words.
4. Compare your answers with the [Answer guide](ANSWER-GUIDE.md) and score yourself.

Diagrams are written in Mermaid, so GitHub renders them directly in the browser.

## Table of contents

| # | Chapter | You will be able to |
|---|---------|---------------------|
| 1 | [The LLM app stack](chapters/01-llm-app-stack.md) | Draw a production LLM app and name its six parts |
| 2 | [Embeddings, chunking and vector search](chapters/02-embeddings-chunking-vector-search.md) | Explain the three building blocks of RAG in one line each |
| 3 | [Hybrid search and re-ranking](chapters/03-hybrid-search-and-reranking.md) | Design a retrieval pipeline and debug wrong answers |
| 4 | [RAG vs fine-tuning](chapters/04-rag-vs-fine-tuning.md) | Choose the right approach and justify it with cost |
| 5 | [Tools and agents](chapters/05-tools-and-agents.md) | Let an LLM safely call your Java APIs |
| 6 | [Guardrails](chapters/06-guardrails.md) | Protect inputs, retrieval and outputs |
| 7 | [Evals](chapters/07-evals.md) | Prove the system works with data, not vibes |
| 8 | [Observability, cost and latency](chapters/08-observability-cost-latency.md) | Keep an AI feature fast, cheap and debuggable |
| 9 | [Putting it together](chapters/09-putting-it-together.md) | Present a full Java-to-AI architecture |
| 10 | [Explaining and storytelling](chapters/10-explaining-and-storytelling.md) | Explain RAG clearly and tell strong stories |
| 11 | [Self-assessment](chapters/11-self-assessment.md) | Test what you learnt with open questions |
| A | [Glossary](chapters/appendix-glossary.md) | Look up any term quickly |

## Suggested pace

The book is designed to be read over about two weeks, an hour or two a session. Always do the "draw it yourself" and "say it out loud" exercises. Reading alone is not enough for interviews.

## Contributing and sharing

Feel free to share this with friends making the same switch. Suggestions and corrections are welcome as issues or pull requests.

> The latency and cost numbers in this book are illustrative. Always measure your own system and check current provider pricing.
