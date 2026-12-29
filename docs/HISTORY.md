# CatgirlsEngine technical history

**Document ID:** CGE-DOCS-HISTORY
**Lifecycle:** current
**Authority role:** evidence
**Indexing:** include

[Catalog-wide calibration](catalog-weight-calibration.md) records an experimental pass. Preserve its acceptance boundary when reporting a change to [connection authoring](calibrated-connections.md).

Connect each [change](CHANGELOG.md) to the decision, [criteria](VALIDATION_REQUIREMENTS.md), [results](VALIDATIONS.md) and limitations that explain it. Append corrections without replacing earlier conclusions.

<!-- vaw-tracking:1 -->

<!-- vaw:block id="CGE-DOCS-HISTORY-001" -->
## Connect project evidence

**Record ID:** CGE-DOCS-HISTORY-001

**Scope:** catgirls-engine

**Entry kind:** closure

**Change ID:** CGE-DOCS-EVENT-001

**Date:** 29/12/2026 00:38 -03:00

**Work:** [Trace a scoring report to its contract](../ROADMAP.md#trace-a-scoring-report-to-its-contract)

**Summary:** The engine guide now separates ABI calls, weighted request rules and the data package used to reproduce a scoring result.

**Reason:** A preference can change how valid alternatives are ordered. To investigate a query, first separate contract eligibility, scoring and package selection.

**Planning baseline:** CGE-DOCS-R001. The ABI header, catalog packaging instructions and weighted request bounds each have their own working route. The weighted compatibility roadmap and task list retain their original content.

**Outcome:** completed

**Acceptance:** The public header, bounded-domain section and separate catalog packaging instructions were present. The earlier weighted-compatibility plan and task entries retained their original bytes.

**Evidence:** [Documentation route check](VALIDATIONS.md#documentation-route-check)

**Limitations:** This check covers documentation and traceability. It did not exercise a product build, run the product tests or publish a release.

<!-- vaw:end -->
