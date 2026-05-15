# Project Scope

## Project Name
RAG Evaluation Framework for Technical AI Documentation

## Purpose
This project aims to build a reproducible framework for evaluating Retrieval-Augmented Generation (RAG) systems on technical AI documentation. The focus is on comparing different pipeline configurations and measuring how changes in chunking, embeddings, retrieval settings, and reranking affect both retrieval quality and final answer quality.[1][2]

## Core Problem
RAG systems are often improved through informal testing, which makes it difficult to know whether a change actually improves system quality or only seems better on a few hand-picked examples.[1][3] This project addresses that problem by creating a structured evaluation workflow with a versioned dataset, explicit experiment configurations, and comparable metrics across runs.[1][4]

## Main Question
Which combination of chunking strategy, embedding model, retrieval configuration, and reranking produces the most relevant, grounded, and useful answers for technical AI documentation?[1][2]

## Evaluation Domain
The evaluation domain is technical AI documentation. The document collection should focus on topics such as:

- Retrieval-Augmented Generation (RAG)
- Embeddings and vector search
- Reranking
- Prompt engineering
- LLM serving and inference
- Fine-tuning
- Evaluation of GenAI systems

This domain is appropriate because it contains terminology-rich technical content and realistic question-answering scenarios for AI engineering use cases.[5][4]

## Project Objectives
- Build a reusable framework for evaluating RAG systems.[1]
- Create a domain-specific evaluation dataset with structured metadata.[5][2]
- Compare multiple pipeline variants under the same evaluation conditions.[3]
- Separate retrieval evaluation from answer generation evaluation.[1][4]
- Produce reports that explain which configuration performs best and why.[3]

## Scope of the MVP
The first version of the project should remain intentionally focused. The MVP includes:

- One domain-specific corpus centered on AI engineering documentation.[5]
- One evaluation dataset with approximately 30 to 50 questions.[2][5]
- One baseline RAG configuration.[3]
- Two to four controlled experimental variants.[3]
- One final comparison report with metrics and conclusions.[1]

## In Scope
The following items are included in the project:

- Document ingestion and organization for the selected corpus.[6][7]
- Evaluation dataset design with metadata for each sample.[5][2]
- Baseline configuration definition.[8]
- Controlled comparison of chunking, embeddings, top-k retrieval, and reranking.[2][3]
- Retrieval-level and generation-level evaluation.[1][4]
- Storage of experiment outputs and metrics for later analysis.[9][8]
- Reporting of findings in markdown tables and narrative conclusions.[10]

## Out of Scope for the MVP
The following items are intentionally excluded from the first version:

- Multi-domain evaluation.[5]
- Full production deployment of a user-facing application.[6]
- Large-scale benchmarking across many LLM providers.[3]
- Fine-tuning of foundation models.[4]
- Complex dashboarding beyond simple reports and charts.[9]

## Target Question Types
The evaluation dataset should include a balanced set of question categories:

- Factual questions
- Comparative questions
- Procedural questions
- Diagnostic questions
- Multi-hop or multi-document questions

These question types help evaluate different RAG behaviors and expose whether the system fails during retrieval, reasoning over context, or grounded answer generation.[1][5]

## Evaluation Dataset Requirements
Each evaluation sample should contain structured fields so results can be analyzed consistently across question types and topics.[5][2] Each record should include:

- `question_id`
- `question`
- `question_type`
- `topic`
- `difficulty`
- `expected_answer` or reference answer
- Optional notes

The dataset should be versioned from the beginning so future iterations can be compared cleanly.[5][8]

## Baseline Definition
The baseline is the first stable reference configuration used for all comparisons. It should define:

- A default chunking strategy
- A default embedding model
- A default retrieval method and top-k
- No reranker in the initial baseline
- A simple answer generation strategy

The first experiment should compare this baseline against the same configuration with reranking enabled.[3][2]

## Experimental Variables
The framework should support controlled comparisons of:

- Chunking strategy
- Embedding model
- Top-k retrieval size
- Reranker on vs. off

Only one primary variable should change at a time in early experiments to keep comparisons interpretable.[3][8]

## Success Criteria
The project will be considered successful if it achieves the following:

- A clean and reproducible repository structure.[6][8]
- A usable evaluation dataset with representative questions.[5][2]
- At least one stable baseline and two comparison runs.[3]
- Clear metrics for retrieval quality and answer quality.[1][4]
- A final report that explains improvements, regressions, and trade-offs.[3][10]

## Deliverables
The expected deliverables for the first version are:

- `README.md`
- `docs/project_scope.md`
- `data/eval_dataset/eval_dataset_v1.jsonl`
- `configs/baseline.yaml`
- Initial experiment outputs under `runs/`
- A summary report under `reports/`

## Recommended Repository Placement
This file should be stored at:

```bash
docs/project_scope.md
```

This placement follows the common practice of keeping project-level documentation in a dedicated `docs/` directory, separate from code, data, and configuration files.[6][8]