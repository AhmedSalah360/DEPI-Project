# Missing Knowledge Report

**As of:** 2026-12-05
This report identifies source-coverage gaps after collection and quality review. It does not create curated technical guidance.

## Confirmed priority gaps

### D04 — AI/ML Product Integration & RAG (P0)

S21–S29 improve the RAG architecture, risk-management, retrieval-evaluation, chunking, embedding, and hybrid-retrieval baseline. Important topics remain thin or lack current, project-neutral evidence:

- Document ingestion, extraction, and handling of mixed-structure files.
- Chunking methods and evaluation, including metadata preservation and citation/provenance links.
- Embedding selection and task-specific evaluation, including model/version/license and privacy choices.
- Hybrid lexical/vector retrieval, fusion, filters, and reranking.
- Provider-neutral integration and operational considerations for the planned PostgreSQL/pgvector stack.

The approved five candidates (P01–P05) are now cataloged as S25–S29 and collected as web-only research notes. Their eight-criteria reviews appear in SOURCE_QUALITY_REVIEW.md. Haystack D04-4 remains held due to an unpinned documentation page version and unverified docs license.

## Other comparatively sparse domains

- **D01 (2 sources):** No additional candidate was recommended during the source review; revisit if the team identifies an uncovered requirements or project-discovery learning objective.
- **D03 (2 sources):** Confirm ArchAI's PostgreSQL server major and update S06 to the matching manual if needed before version-specific guidance is curated.
- **D08 (6 sources):** BEIR adds retrieval benchmarking, but it does not replace project-specific labeled tests or end-to-end answer-quality evaluation. The D08 drafts describe retrieval metrics and framework testing, but Arabic and multilingual retrieval/generation evaluation remains an evidence gap.
- **D08 (Arabic/multilingual evaluation):** Existing approved benchmark and evaluation references do not establish whether ArchAI's target Arabic varieties, English-Arabic code-switching, scripts/normalization, or generated answers are adequately represented. Define the target language coverage and project evaluation questions/judgments in a later approved step; do not infer coverage from English-centric benchmark results.

## Boundary

No additional sources beyond the nine explicitly approved S21–S29 supplements have been collected. Curated documents now exist in D01–D09. D06 and D09 each have three short drafts; wider domain coverage remains limited. No embeddings or RAG implementation has been created. Arabic/multilingual evaluation is a recorded gap, not a source proposal or a claim of coverage.



## Phase 6 evaluation gaps (2026-12-05)

Original questions Q02, Q03, Q04, Q06, Q09, Q10, Q11, Q12, Q14, Q15, Q17, Q18, Q22, Q25, Q29, Q30 are marked **needs human review** where their prompt or scoring asks for more than curated support. The report `04_Evaluation/PHASE_6_EVALUATION_PREPARATION_REPORT.md` lists the per-question missing domain and evidence. Q23 is supported by the D06 pilot; Q22 is partially supported pending ArchAI-specific UI-state and retry/permission decisions. Q30 is partially supported by D09 workflow/security drafts; the team must confirm gates and branch policy. Other gaps include D01 performance/example detail; D02 ADR fields; D03 normalization, index/constraint nuance and pgvector project state; D04 chunk trade-offs, metadata and abstention policy; and D07 project-file isolation. No sources were added.


## D06/D09 residual gaps (2026-12-06)

- **D06 (P1):** Three drafts cover labels/forms, validation/status and Fetch failures. Project interaction states, keyboard/focus behavior in templates, responsive behavior and assistive-technology verification remain open.
- **D09 (P1):** Three drafts cover Compose and GitHub Actions basics. Deployment, observability, backup/rollback, and required CI gates remain open for team confirmation.
- No sources were added.
