# Dataset Notes

## Purpose
This dataset is the first evaluation set for the RAG Evaluation Framework project. It is designed to test retrieval quality, grounded answer generation, and basic failure modes in a RAG system focused on technical AI documentation.

## Scope
The dataset covers topics such as chunking, embeddings, retrieval, reranking, prompt engineering, fine-tuning, grounding, and RAG system design.

## Composition
The first version contains 18 questions distributed across multiple categories:

- Factual
- Comparative
- Procedural
- Diagnostic

It also includes one intentionally non-universal question marked as `answerable: false` to test whether the system avoids overconfident or overly absolute responses.

## Usage
This dataset should be used as the first evaluation benchmark for baseline and variant comparisons. Future versions can add more difficult, more domain-specific, or more multi-hop questions.