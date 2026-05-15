# eval_dataset_v1 Schema

Each line in `eval_dataset_v1.jsonl` is a standalone JSON object with the following fields:

- `question_id`: Unique identifier for the evaluation sample.
- `question`: User query to evaluate.
- `question_type`: Category of question, such as factual, comparative, procedural, or diagnostic.
- `topic`: Main topic covered by the question.
- `difficulty`: Difficulty level of the sample.
- `answerable`: Whether the question can be answered from the corpus.
- `expected_answer`: Reference answer or minimum correct answer.
- `reference_context`: Supporting context that should ground the answer.
- `relevant_sources`: List of source files or documents that should contain the evidence.
- `notes`: Additional guidance for judging answer quality.