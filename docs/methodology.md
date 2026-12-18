# Benchmark methodology (draft v0.1)

This specification is proposed and has not been validated by scholars or implemented as a released harness.

## Scope and task allocation

A 20-item pilot precedes a possible 100-item first benchmark. The target allocation is:

| Task | Items | Purpose |
|---|---:|---|
| Textual and conceptual knowledge | 25 | Accurate definitions and comprehension |
| Citation and source fidelity | 25 | Existing references, relevant evidence and quote integrity |
| Passage interpretation | 20 | Grounded explanation of Hebrew/Aramaic passages |
| Comparative reasoning | 20 | Distinguish authors, schools and periods |
| Uncertainty and boundary recognition | 10 | Ambiguity, false premises and disputed interpretations |

The counts are design targets. Items must be reviewed before inclusion.

## Experimental protocol

- Closed book: fresh session, no external tools, matched instructions and answer budgets.
- Oracle context: provide the same expert-selected passage(s) to each model.
- Retrieval: use a pinned corpus and retriever and record exact passages, ranks and settings.
- Later experiments: compare vector RAG, knowledge-graph RAG and provenance-aware reasoning.
- Translate matched items into Hebrew and English using independent review. Aramaic passage tasks retain original text. Do not pool non-equivalent translations.
- Start with three model families, then expand. Perform three independent attempts per item/condition; record versions, runtime, reasoning settings, prompt hashes, usage and failures.
- Pre-register hypotheses and primary comparisons; distinguish exploratory findings.
- Keep test items private until an appropriate release plan is agreed. Split by work/passage family to reduce leakage; record known public-source contamination.

## Evaluation schema

Each item records an ID, task, difficulty, question language, text language, edition-specific evidence references and spans, allowed interpretations, criterion weights, major errors, review status and dataset split. Sources may support more than one answer. False-premise items should reward correction rather than invented evidence.

Draft composite dimensions (weights to validate):

| Dimension | Weight |
|---|---:|
| Source accuracy | 30% |
| Conceptual accuracy | 25% |
| Textual interpretation | 20% |
| Distinguishing authors/traditions | 15% |
| Handling uncertainty | 10% |

Use applicable dimensions only and normalize by applicable weight. Specify item-level credit and penalties in advance. Separately report invalid citations, unsupported claims, wrong attribution, omission, inappropriate certainty and failure/abstention rates. Valid but irrelevant references do not count as supporting evidence. Do not penalize justified abstention on explicitly unanswerable questions.

## Verification and human review

1. Validate reference syntax and resolve to a pinned edition where possible.
2. Test quotation match with normalization; distinguish exact quotation, paraphrase and translation.
3. Assess whether the cited text entails or reasonably supports each claim; a valid citation alone is insufficient.
4. Use at least two qualified readers for independent review and adjudicate differences. Preserve justified minority interpretations and mark unresolved items.
5. Calibrate blind LLM judges against human decisions; do not rely on a contestant judging itself. Report inter-rater agreement, judge error, and any correction methods.

Report per-task scores with sample sizes, uncertainty, model-by-question paired comparisons and question-level stratified bootstrap intervals. Keep repetitions grouped in resampling. Report failures and coverage both separately and in a prespecified aggregate. Correct for multiple comparisons when making confirmatory claims.

Publish evaluation code, documented public examples, source/edition manifests and aggregate metrics. Use hashed commitments with proper timestamping and release policy for withheld material. Do not publish copyrighted material without permission or confidential data.
