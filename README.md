# KabbalahBench

An open-source research benchmark for evaluating AI understanding, reasoning, citation accuracy, and interpretation of Kabbalistic texts in Hebrew, Aramaic, and English.

**Status:** Research design and pilot preparation. No validated benchmark scores or released test set yet.

## Research question

Can a language model read complex Jewish mystical literature, distinguish primary texts from later interpretations, and substantiate its claims with reliable textual evidence?

A fluent explanation is not necessarily an accurate explanation. KabbalahBench aims to measure:

- Knowledge of concepts and technical vocabulary.
- Understanding of Hebrew and Aramaic passages.
- Accuracy and relevance of citations.
- Faithful attribution of claims to authors and traditions.
- Reasoning across competing interpretations without inventing consensus.
- Appropriate expression of uncertainty.

The core corpus is Jewish Kabbalah; historical-critical scholarship and other esoteric traditions are separately identified, with no assumption that they are interchangeable. The benchmark measures textual competence, not spiritual attainment, metaphysical truth, or religious authority.

## Research design

Compare closed-book model responses, models given verified passages, retrieval-augmented generation (RAG), and eventually provenance-aware approaches. Evaluate against expert-reviewed rubrics and report both accuracy and error rates. Investigate transfer to other complex textual domains, such as legal and historical documents.

Inspired by [HalachaBench](https://github.com/HalachaBench) and [HashkafaBench](https://github.com/HalachaBench/hashkafa-bench-results), but independently developed.

## Documentation

- [Research review](docs/research-review.md) — related work and research gap.
- [Benchmark methodology](docs/methodology.md) — tasks, experimental controls, metrics and validation.
- [Corpus and scholarly guidelines](docs/corpus-guidelines.md) — primary sources, provenance and review.
- [Federal funding landscape](docs/funding-landscape.md) — public grant precedents and opportunities.
- [Development roadmap](docs/roadmap.md) — pilot milestones and contribution opportunities.
- [Bibliography](docs/bibliography.md) — research and primary-source resources.

## Contributing

We welcome collaboration from Kabbalah scholars, researchers in Jewish studies and historical languages, NLP and AI evaluation researchers, and software engineers. Open a GitHub issue to discuss a source, methodology, rubric, or experimental design. Please do not post confidential material, restricted texts, or private evaluation questions.

## License

Code is licensed under [Apache 2.0](LICENSE). Source texts, translations, and annotations may be subject to separate rights and license terms. Only material with appropriate permissions will be distributed.
