# Chapter 11: Self-assessment

These are open questions. There are no multiple-choice options. Answer each one in your own words, out loud or on paper, without looking at the book. Then compare with the [Answer guide](../ANSWER-GUIDE.md).

## How to use this chapter

1. Set a timer of two to three minutes per question for explanation questions, and five to ten minutes for design questions.
2. Answer without notes. If you get stuck, note the topic and move on.
3. Check the answer guide and score each answer: **2** = covered all key points, **1** = covered some, **0** = missed or unsure.
4. Add your scores at the end and read the interpretation below.

## Part A: Foundations (Chapter 1)

1. Name the six parts of a production LLM app and say what each one does.
2. Draw your current Java service and the AI-enabled version side by side. What did you add?
3. If you add AI to an existing Java backend, what breaks first, and what would you do about each issue?

## Part B: Retrieval (Chapters 2 and 3)

4. Explain embedding, chunking and vector search in one line each.
5. What happens if you change the embedding model, and how would you migrate without downtime?
6. Compare fixed-size, semantic and parent-child chunking. Which would you use for runbooks and why?
7. Why do we need both keyword and vector search?
8. Explain Reciprocal Rank Fusion and why it is useful.
9. Why retrieve 20 candidates and re-rank to 5, instead of retrieving 5 directly?
10. A RAG system returns a wrong answer. Describe how you would find out which stage failed.
11. You have 1 million documents of about 2,000 tokens each, chunked at 500 tokens. Estimate the number of chunks and vector storage. State your assumptions.
12. How would you cache embeddings safely in Redis?

## Part C: Choosing approaches (Chapter 4)

13. When would you choose RAG, and when fine-tuning? Include cost in your answer.
14. A stakeholder says "just fine-tune the model on our docs so it knows them". How do you respond?

## Part D: Tools, guardrails and safety (Chapters 5 and 6)

15. Explain how tool calling works. Who actually executes the tool?
16. List five safety rules for giving an LLM access to your internal APIs.
17. What is prompt injection? Give an example involving retrieved documents and describe layered defences.
18. Where and how do you enforce per-user access control in a RAG system?
19. Design a kill switch and fallback for an AI feature.
20. How would you stop an agent from looping or running up a large bill?

## Part E: Quality and operations (Chapters 7 and 8)

21. How do you build a golden dataset from scratch?
22. Which metrics tell you retrieval is the problem? Which tell you generation is the problem?
23. What are the strengths and risks of using an LLM as a judge, and how do you mitigate the risks?
24. Describe how evals fit into CI and into production monitoring.
25. What would you trace and chart on a dashboard for an AI feature?
26. Propose three ways to reduce latency and three ways to reduce cost, and say how you would verify quality did not drop.

## Part F: System design (Chapter 9)

27. Design an internal support assistant that answers from runbooks and postmortems. Cover ingestion, query path, quality, safety and operations.
28. List five failure modes of your design and a mitigation for each.
29. How would you roll this out safely to 100,000 users?
30. What would change if the system had to scale ten times?

## Part G: Communication (Chapter 10)

31. Explain RAG to a product manager in two minutes. Make sure you cover why, cost and latency, and how you know it works.
32. Tell your biggest technical win using situation, action and impact with numbers.
33. Tell a failure story that shows ownership and a lasting system improvement.

## Scoring

- Maximum score: 66 (33 questions, 2 points each).
- **53 to 66**: Strong. Move on to mock interviews and system design practice.
- **40 to 52**: Solid base. Revisit the chapters for any part where you scored mostly 0 or 1.
- **26 to 39**: Re-read the chapters you struggled with, redraw the diagrams from memory, then retake the questions after a few days.
- **Below 26**: Work through the book again slowly, doing every "Check yourself" exercise out loud.

## Track your progress

| Part | Questions | My score | Date |
|------|-----------|----------|------|
| A Foundations | 1 to 3 | | |
| B Retrieval | 4 to 12 | | |
| C Approaches | 13 to 14 | | |
| D Tools and guardrails | 15 to 20 | | |
| E Quality and operations | 21 to 26 | | |
| F System design | 27 to 30 | | |
| G Communication | 31 to 33 | | |

Retake the assessment after a week and compare. The goal is progress, not perfection.
