# D08 — Testing, QA & Evaluation

**Priority:** P0 (preserved from the workbook)  
**Scope:** Core  
**Status:** Phase 5 pilot complete; five original-worded drafts await review.

## Workbook topics

Unit/integration/API/end-to-end tests; test doubles; fixtures; test data; coverage; regression; acceptance criteria; retrieval precision/recall/MRR; faithfulness; answer relevance; robustness; evaluation datasets.

## Pilot documents

| Document | Coverage | Sources |
|---|---|---|
| [D08-PILOT-01 — pytest fixtures and parametrization](D08-PILOT-01_PYTEST_FIXTURES_AND_PARAMETRIZATION.md) | pytest 9.2.0 baseline, fixtures, scopes, parametrized tests | S16 |
| [D08-PILOT-02 — Ragas metric groups](D08-PILOT-02_RAGAS_METRIC_GROUPS.md) | Ragas 0.4.4; retrieval and generated-answer metric groups | S17 |
| [D08-PILOT-03 — BEIR retrieval benchmarks](D08-PILOT-03_BEIR_RETRIEVAL_BENCHMARKS.md) | BEIR v4, retrieval measures, limits and dataset licensing | S24 |
| [D08-PILOT-04 — MTEB embedding evaluation](D08-PILOT-04_MTEB_EMBEDDING_EVALUATION.md) | Task-specific embedding evaluation and benchmark limits | S27 |
| [D08-PILOT-05 — Evaluation layers and open decisions](D08-PILOT-05_EVALUATION_LAYERS_AND_OPEN_DECISIONS.md) | Evidence/version traceability and ArchAI-specific evaluation decisions | S16, S17, S24, S27 |

Every draft has the required metadata, citations, and a **Common mistakes** list with a source citation on each bullet. Ragas metric labels match the versioned 0.4.4 docs. Its metric groups here are separated by what they assess, as a reporting aid. BEIR section anchors were checked against the paper's table of contents; other web citations use direct source pages without fragment anchors.

## Needs verification

ArchAI's evaluation dataset, thresholds, metric subset, and CI integration remain unconfirmed. The planned 30 evaluation questions are not in the repository, so the pilot makes no question-coverage claim. No evaluations, questions, benchmarks, or application code were generated.

## Collection status

Phase 5 D08 pilot: complete as draft, awaiting review. D04 remains approved and D02–D07 retain their prior draft/approval states. D01, D06, and D09 have no curated technical documents; no work on those domains was started in this pilot.
