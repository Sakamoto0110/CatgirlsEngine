# CatgirlsEngine validation runs

**Document ID:** CGE-DOCS-VALIDATIONS
**Lifecycle:** current
**Authority role:** evidence
**Indexing:** include

The [SDK packaging procedure](../packaging/README.md) includes a relocated consumer check. A score comparison should also identify the [request contract](weighted-selection.md) and the exact alternatives.

Record each attempt against its [requirements](VALIDATION_REQUIREMENTS.md), including the tested revision and any untested cases. Keep failed attempts when adding a retry.

<!-- vaw-tracking:1 -->

<!-- vaw:block id="CGE-DOCS-RUN-001" -->
## Documentation route check

**Record ID:** CGE-DOCS-RUN-001

**Scope:** catgirls-engine

**Date:** 29/12/2026 00:37 -03:00

**Requirement:** [Verify the documentation routes](VALIDATION_REQUIREMENTS.md#verify-the-documentation-routes)

**Environment:** Windows, PowerShell 7.6.9, VAW 8b9a9b6.

**Revision:** 0ec8c606d2a2a0fb92b4391e6f780957f1ac299b with the documentation additions under review.

**Tree state:** dirty

**Seed:** none

**Replay:** From VAW run `scripts/checkdocs.ps1` with the project root as `-RepositoryPath` and the [tracking file](tracking.json) as `-ConfigPath`, with and without `-TrackingOnly`. Include untracked files before commit. Follow the guide links, compare existing file prefixes with the base revision, and preview `scripts/documentation-pack.ps1` with `-IncludeHistory` on the same root.

**Expected:** The ABI header, catalog packaging instructions and weighted request bounds each have their own working route. The weighted compatibility roadmap and task list retain their original content.

**Actual:** The public header, bounded-domain section and separate catalog packaging instructions were present. The earlier weighted-compatibility plan and task entries retained their original bytes.

**Evidence:** All eight routes opened. The project and tracking checks returned zero errors and skipped no scopes. All nine documents were preserved on repeat preview.

**Result:** passed

**Gaps:** none

<!-- vaw:end -->
