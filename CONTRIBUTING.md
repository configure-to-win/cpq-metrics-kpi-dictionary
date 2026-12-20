# Contributing to the CPQ Metrics KPI Dictionary

Thank you for helping improve the CPQ Metrics & KPI Dictionary for B2B Quoting and CPQ.

Contributions are welcome when they improve clarity, measurability, interoperability or practical implementation without introducing unsupported benchmark claims or vendor-specific assumptions.

## Ways to contribute

You can:

- propose a missing metric;
- clarify a definition or formula;
- improve a management question;
- identify an ambiguous numerator, denominator, event or population rule;
- improve data requirements or measurement notes;
- add a worked example;
- correct documentation, links or formatting;
- improve the JSON Schema;
- propose an additional vendor-neutral dashboard view.

## Before proposing a new metric

Confirm that the proposed metric:

1. answers a distinct management question;
2. can be defined using observable data or an explicit measurement method;
3. has a clear unit and reporting grain;
4. identifies the required source data;
5. is not merely a differently worded version of an existing metric;
6. can be explained without a vendor-specific implementation;
7. does not present an unsupported target or industry benchmark.

## Metric proposal template

Open an issue containing:

```text
Proposed metric name:
Proposed category:
Management question:
Definition:
Formula:
Unit:
Reporting grain:
Required source fields:
Typical source category:
Measurement note:
Why the existing metrics do not cover this question:
Illustrative calculation:
```

Do not include confidential customer data, personal data or proprietary benchmark data.

## Metric ID conventions

Published identifiers use a category prefix followed by a three-digit sequence:

| Prefix | Category |
| --- | --- |
| `SF` | Speed and flow |
| `AE` | Approval efficiency |
| `CC` | Commercial control |
| `QO` | Quality and outcome |

Examples:

```text
SF-001
AE-004
CC-003
QO-002
```

Do not renumber an existing published metric. New identifiers are assigned during review.

## Pull request requirements

A pull request that changes a metric should update every affected representation:

- `data/cpq-metrics.csv`
- `data/cpq-metrics.json`
- relevant files in `docs/`
- relevant worked examples
- `CHANGELOG.md`

Update `schema/cpq-metric.schema.json` only when the data structure changes.

The Excel workbook under `template/` is maintained as a release artifact. A contribution that changes controlled metric content should clearly state which workbook cells or rows require synchronisation.

## Data consistency rules

Within one release:

- CSV and JSON records must contain the same metric identifiers and content.
- `required_fields` is pipe-separated in CSV and an array in JSON.
- `category_id` and `category_name` must use the controlled category list.
- `version` and `last_updated` must be updated consistently for changed records.
- JSON must validate against `schema/cpq-metric.schema.json`.
- Examples must be labelled fictional and must not be presented as benchmarks.
- Definitions must use one stated population, event and denominator policy.

## Documentation style

Follow the existing documentation style:

- use concise headings;
- explain the management purpose before technical detail;
- use tables for controlled definitions and field mappings;
- use fenced `text` blocks for formulas;
- distinguish calculation rules from interpretation;
- state limitations close to the relevant guidance;
- use British English spelling where existing documentation does so;
- refer to **Configure to WIN** as the publisher.

## Review principles

A proposed change may be declined or revised when it:

- duplicates an existing metric;
- depends on undefined or unobservable data;
- combines unrelated questions into one metric;
- assumes a universal target, threshold or benchmark;
- confuses expected commercial values with settled financial values;
- relies on a vendor-specific feature without a vendor-neutral definition;
- weakens comparability or reproducibility.

## Versioning

Use the repository’s existing version convention.

- Corrections that do not change the meaning of a metric can remain within a minor documentation update.
- Definition, formula, population or schema changes must be recorded explicitly in `CHANGELOG.md`.
- Existing `metric_id` values remain stable even when wording is clarified.
- Breaking structural changes require a new major version.

## License and attribution

By contributing, you agree that your contribution may be distributed under the repository licence in [LICENSE.md](LICENSE.md).

Do not submit content that you do not have the right to contribute.

## Questions

Open a GitHub issue for questions about scope, terminology or contribution structure.

The primary resource page is:

https://configuretowin.com/resources/cpq-metrics
