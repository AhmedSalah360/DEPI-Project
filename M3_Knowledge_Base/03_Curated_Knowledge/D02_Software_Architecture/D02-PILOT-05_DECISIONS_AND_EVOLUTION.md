---
doc_id: D02-PILOT-05
domain: D02
source_ids: [S03, S04, S05]
source_versions:
  S03: AWS Well-Architected Framework; updated 2026-11-16
  S04: Microsoft Azure Architecture Center; living documentation
  S05: SEI Software Architecture resources; ATAM report CMU/SEI-98-TR-008 (1998-07-01)
access_date: 2026-12-05 (curation; catalog access dates listed in references)
license_note: Original wording; cite/link only. AWS and Microsoft documentation terms apply; blanket reuse licenses were not verified. SEI terms vary by report. No passages copied.
review_status: draft
---

# Architecture decisions and evolution

## Keep decisions understandable over time

AWS recommends recording architecture decisions in a lightweight, consistent format so teams can understand the context behind past choices. It also recommends treating architecture as a living artifact and updating decision records as the architecture evolves. [S03, governance and evolution](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html)

AWS further recommends making decisions reversible where possible and using workload data and incremental experiments to validate assumptions. Microsoft's style guidance also describes architecture selection as ongoing measurement, validation, and refinement. [S03, Evolutionary architecture](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html) · [S04, Architecture styles](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/#architecture-styles-as-constraints)

SEI emphasizes documenting architecture elements and their relationships in terms of key qualities, then evaluating whether the architecture remains fit for organizational goals. [S05, Software Architecture](https://www.sei.cmu.edu/software-architecture/)

## Minimal decision-note prompts

A short decision note can capture the problem/driver, selected option, alternatives considered, expected quality trade-offs, assumptions, and evidence that would prompt review. This is a synthesis of AWS guidance on consistent decision records and SEI guidance on structure, relationships, and quality goals; it is not a required industry template. [S03, architecture decisions](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html) · [S05, Software Architecture](https://www.sei.cmu.edu/software-architecture/)

**Needs verification:** The project has not selected a formal ADR format, reviewers, approval process, or record location. This pilot establishes none of those project rules.

## Common mistakes

- Leaving the reasons for a decision implicit, which can make teams repeat the same debate. [S03, architecture decisions](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html)
- Recording a decision once and never revisiting it after requirements or operating evidence change. [S03, Evolutionary architecture](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html) · [S04, Architecture styles](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/#architecture-styles-as-constraints)
- Treating a decision record as a substitute for checking architecture fitness or conformance to intended qualities. [S05, Software Architecture](https://www.sei.cmu.edu/software-architecture/)
- Treating an AWS format suggestion as a project mandate; AWS is a vendor source and the project has not approved an ADR convention. [S03, Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html)

## References and provenance

| ID | Edition / access date | License note | Source |
|---|---|---|---|
| S03 | AWS Well-Architected Framework updated 2026-11-16; accessed 2026-12-03 | AWS docs terms; blanket reuse license unverified | [Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html) |
| S04 | Living Azure Architecture Center; accessed 2026-12-03 | Microsoft Learn terms/page notices; cite/link only | [Architecture styles](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/) |
| S05 | Living SEI index; ATAM report CMU/SEI-98-TR-008 (1998-07-01); accessed 2026-12-03 | Rights vary by report; no blanket reuse license | [Software Architecture](https://www.sei.cmu.edu/software-architecture/) |

**Needs verification:** ADR workflow, decision owners, review triggers, and approved storage location remain project decisions.
