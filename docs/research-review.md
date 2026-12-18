# Research review

Initial working review, December 2026. This is a research prospectus, not a systematic literature review or claim of priority.

## Precedents: HalachaBench and HashkafaBench

[HalachaBench results](https://github.com/HalachaBench/halacha-bench-results) evaluate Hebrew closed-book responses to authentic semicha examination questions. Its November 22, 2026 README reports 34 models, a 60-question test bank, three attempts per model/question, criterion-based scoring, paired bootstrap confidence intervals, and cryptographic commitments. Its results are preliminary: the rubrics were AI-authored/reviewed, the principal AI judge was also a contestant, and rabbinic validation remained outstanding in that release. The public bundle alone did not reproduce scores because underlying data/code and salts were withheld.

[HashkafaBench](https://github.com/HalachaBench/hashkafa-bench-results) investigates relative stringency across model answers, including exploratory Ashkenazi/Sephardi prompt comparisons. It illustrates how context and interpretive viewpoint can affect answers, and how a study can distinguish position from correctness. Its sample was selected largely for disagreement; findings should not be generalized to all questions.

Lessons for KabbalahBench:

- Separate correct evidence attribution from interpretive preference.
- Establish expert-validated scoring before publishing rankings.
- Record model versions, execution settings, repeated attempts, exclusions and uncertainty.
- Maintain an auditable, contamination-controlled evaluation set.
- Do not mistake agreement between AI graders for agreement with qualified readers.

## Related research directions

1. **Jewish textual computing.** Brown University's NEH-funded project (RZ-306639-26) studies citation networks and knowledge transfer in historical Hebrew and Aramaic texts. It offers a particularly close precedent for computational Jewish studies.
2. **Textual interpretation and knowledge graphs.** An emerging research direction is representing interpretive relationships, commentary, and provenance in structured graphs. KabbalahBench should evaluate whether relationships inferred by AI are actually supported by a passage and distinguish shared terminology from agreement.
3. **AI and religious thought.** Work on Jewish thought, personhood, and the Golem provides intellectual context but does not demonstrate model competence in reading Kabbalistic texts. See [bibliography](bibliography.md).
4. **Digital humanities and low-resource NLP.** Projects on Yiddish NLP, historical knowledge graphs, and Aramaic dictionaries demonstrate the usefulness of domain-specific linguistic tools.
5. **AI evaluation.** Sefaria's evaluation work, open-source trustworthiness frameworks, and funded hallucination-mitigation studies motivate combining deterministic citation checks, expert annotations, and calibrated automated scoring.

## Research gap and hypotheses

We have not established that no dedicated benchmark exists. An expanded literature review should search scholarly indexes, arXiv, ACL Anthology, Jewish studies databases, and open-source repositories using alternate spellings of Kabbalah, Zohar, historical Hebrew and Aramaic.

Proposed hypotheses:

- H1: Providing verified source passages reduces unsupported claims relative to closed-book answers.
- H2: Models may retain correct citations while wrongly attributing a commentator's view to a primary source or presenting a disputed interpretation as universal.
- H3: Prompt language and corpus language influence performance.
- H4: Explicitly representing author, time, source span, and interpretive relationship improves attribution over ordinary RAG; this remains an untested research direction, not an established novel algorithm.

Future work should test transfer to a nonreligious domain using comparable attribution and evidence tasks.

See [methodology](methodology.md), [bibliography](bibliography.md), and [funding landscape](funding-landscape.md).
