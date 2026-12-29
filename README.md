# CatgirlsEngine

**Document ID:** CGE-DOCS-README
**Lifecycle:** current
**Authority role:** non-normative
**Indexing:** include

CatgirlsEngine provides a C ABI for loading a graph, validating scene drafts and selecting compatible configurations. Consumers link against the CatgirlEngine SDK. Start with the [public header](include/CatgirlEngine/CatgirlEngine.h) for the call surface or the [packaging guide](packaging/README.md) for the SDK and data distributions.

## Which contract applies?

| Question | Reference |
| --- | --- |
| What can a ranking or sampling request change? | [Weighted scene selection](docs/weighted-selection.md#bounded-domain) |
| How do clients preview and apply a preference? | [Calibrated connections](docs/calibrated-connections.md) |
| Which work is experimental? | [Catalog-wide calibration](docs/catalog-weight-calibration.md) |
| How do I identify a packaged dataset separately from the library? | [Catalog 2.5.2](packaging/README.md#catalog-252) |

## Investigation and validation

The SDK has its own version, ABI and data compatibility rules. A consumer failure that spans more than one repository also needs a workspace record naming the tested combination.

| To find | Open |
| --- | --- |
| Intended behavior and accepted work | [Roadmap](ROADMAP.md) and [tasks](TODO.md) |
| An observation or a confirmed defect | [Findings](docs/FINDINGS.md) and [issues](docs/ISSUES.md) |
| Acceptance criteria and actual results | [Requirements](docs/VALIDATION_REQUIREMENTS.md) and [runs](docs/VALIDATIONS.md) |
| What changed and why | [Changelog](docs/CHANGELOG.md) and [technical history](docs/HISTORY.md) |

Use the [tracking selection](docs/tracking.json) with the VAW documentation checker. Keep the original observation when opening an issue. Record a dependency on another repository in the workspace and link back to the local evidence.
