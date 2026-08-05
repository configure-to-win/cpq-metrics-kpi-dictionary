[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21812527.svg)](https://doi.org/10.5281/zenodo.21812527)
# CPQ Metrics & KPI Dictionary for B2B Quoting and CPQ

Standardise how quote speed, approval efficiency, commercial control, quality and commercial outcomes are defined and measured.

This repository accompanies the [CPQ Metrics KPI Dictionary by Configure to WIN](https://configure.win/resources/cpq-metrics). The website is the primary resource page; this repository provides the downloadable workbook, machine-readable data, validation schema, worked examples and contribution workflow.

## Get the dictionary

- [Download the latest release](../../releases/latest)
- [Open the Excel workbook](template/cpq-metrics-kpi-dictionary.xlsx)
- [Open the CSV dictionary](data/cpq-metrics.csv)
- [Open the JSON dictionary](data/cpq-metrics.json)
- [View the JSON Schema](schema/cpq-metric.schema.json)
- [Explore the Kaggle dataset](https://www.kaggle.com/datasets/configuretowin/cpq-metrics-and-kpi-dictionary-for-b2b-quoting)
- [Open the CPQ Metrics resource](https://configure.win/resources/cpq-metrics)
- [Read the methodology](docs/methodology.md)

## What the dictionary contains

Version 1.0 contains **14 vendor-neutral metrics** organised into four controlled categories.

| Category | Metrics | Included KPIs |
| --- | --- | --- |
| Speed and flow | 4 | Total quote turnaround time, Active processing time, Waiting time, Stale quote rate |
| Approval efficiency | 4 | Approval turnaround time, First-pass approval rate, Average approval steps, Auto-approval rate |
| Commercial control | 4 | Discount exception rate, Margin threshold violation rate, Floor-price deviation rate, Rebate-dependent profitability rate |
| Quality and outcome | 2 | Quote rework rate, Quote conversion rate |

The dictionary does not provide industry benchmarks, target values or recommended thresholds. It provides controlled definitions, formulas, data requirements and measurement guidance that organisations can adapt to their own governed reporting process.

## Repository contents

| Path | Purpose |
| --- | --- |
| `template/cpq-metrics-kpi-dictionary.xlsx` | Formatted Excel workbook for business users. |
| `data/cpq-metrics.csv` | Primary tabular metric dictionary with one record per KPI. |
| `data/cpq-metrics.json` | JSON representation of the same metric dictionary. |
| `data/metric-categories.csv` | Controlled category identifiers, descriptions and display order. |
| `data/dashboard-specification.csv` | Recommended views, widgets, visualisations, dimensions and management questions. |
| `data/data-requirements.csv` | Minimum timestamps, events, measures, outcomes and dimensions required for implementation. |
| `data/implementation-checklist.csv` | Practical implementation and governance checklist. |
| `schema/cpq-metric.schema.json` | JSON Schema for validating the machine-readable metric dictionary. |
| `examples/metric-calculation-examples.csv` | Worked, fictional calculations for all 14 metrics. |
| `examples/metric-calculation-examples.md` | Human-readable explanation of the same worked examples. |
| `examples/quote-performance-dashboard-example.csv` | Fictional two-period dataset for testing charts and dashboard layouts. |
| `docs/` | Methodology, definitions, workbook guidance, data requirements, dashboard guidance and limitations. |

## Workbook contents

| Sheet | Purpose |
| --- | --- |
| **KPI dictionary** | Contains the 14 controlled metric definitions, formulas, units, reporting grain, required fields, source categories and measurement notes. |
| **Dashboard specification** | Translates the dictionary into recommended dashboard views, widgets, visualisations, dimensions and management questions. |
| **Data requirements** | Describes the minimum timestamps, workflow events, commercial measures, outcomes and analysis dimensions required for implementation. |
| **Implementation checklist** | Provides a practical sequence for defining scope, mapping source data, validating calculations and governing metric changes. |

See the [Workbook guide](docs/workbook-guide.md) for detailed guidance.

## Machine-readable metric structure

Each record in `data/cpq-metrics.csv` and `data/cpq-metrics.json` contains:

| Field | Meaning |
| --- | --- |
| `metric_id` | Stable identifier assigned to the metric. |
| `category_id` | Stable identifier for the metric category. |
| `category_name` | Human-readable category name. |
| `metric_name` | Published metric name. |
| `management_question` | Business question the metric is designed to answer. |
| `definition` | Controlled definition of what the metric measures. |
| `formula` | Vendor-neutral calculation logic. |
| `unit` | Recommended reporting unit. |
| `grain` | Recommended level of observation or calculation. |
| `required_fields` | Source-data fields required to calculate the metric. |
| `source_category` | Typical source-system or measurement category. |
| `measurement_note` | Important implementation or interpretation caveat. |
| `version` | Version of the published definition. |
| `last_updated` | Last content update in ISO 8601 format. |

In the CSV, multiple required fields are separated with `|`. In the JSON file, `required_fields` is an array.

## How to use the dictionary

### Business and commercial teams

1. Select the management questions that matter for the quote process.
2. Review the controlled definitions and measurement notes.
3. Define one comparable quote population.
4. Agree the start events, end events, thresholds, outcome rules and reporting grain.
5. Map the required source data.
6. Calculate an internal baseline before introducing targets.
7. Document changes to definitions and policies.

### Data and analytics teams

1. Use `data/cpq-metrics.csv` as the metric catalogue.
2. Use `data/data-requirements.csv` to map source fields and events.
3. Use `data/dashboard-specification.csv` to design initial reporting views.
4. Validate JSON implementations against `schema/cpq-metric.schema.json`.
5. Use the fictional examples to test transformations and visualisations.
6. Preserve definition, population and rule versions with reported results.

### Developers and integration teams

The JSON representation can be used in applications, documentation generators, analytics pipelines and validation workflows. The JSON Schema validates the published structure, not organisation-specific source data or calculated KPI results.

For the Configure to WIN API and developer documentation, see [configure.win/developers](https://configure.win/developers).

## Measurement principles

For comparable and reproducible results:

- **Define the population.** State which quotes, revisions, statuses and periods are included.
- **Use stable events.** Apply the same start, end, approval and outcome events across comparable records.
- **Separate elapsed, active and waiting time.** Do not infer hands-on work from status duration alone.
- **Define every denominator.** Exclude or include withdrawn, superseded, incomplete and unknown-outcome records consistently.
- **Preserve rule context.** Store the threshold, rule and policy version used for commercial-control metrics.
- **Aggregate monetary values before percentages where required.** Avoid averaging percentages when the intended result is value-weighted.
- **Document external outcomes.** Define the positive customer or order outcome and its attribution window.
- **Treat illustrative examples as examples.** They are not customer data, benchmarks or recommended targets.

See [Methodology](docs/methodology.md) and [Limitations](docs/limitations.md).

## Versioning and releases

The repository uses versioned definitions.

- Material definition or schema changes should be recorded in [CHANGELOG.md](CHANGELOG.md).
- The workbook, CSV and JSON representations must remain aligned within a release.
- `metric_id` values should remain stable once published.
- The `version` and `last_updated` fields must be updated consistently across changed records.
- Release assets should include the Excel workbook and, where useful, machine-readable files.

## Contributing

Suggestions for missing metrics, clearer definitions, better examples and implementation guidance are welcome.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request. Contributions should remain vendor-neutral, measurable and free from unsupported benchmark claims.

## Citation

Citation metadata is available in [CITATION.cff](CITATION.cff).

Preferred citation:

> Configure to WIN. (2026). *CPQ Metrics & KPI Dictionary for B2B Quoting and CPQ* (Version 1.0) [Data set]. https://configure.win/resources/cpq-metrics

## License

This repository is licensed under the terms described in [LICENSE.md](LICENSE.md).

When reusing or adapting the workbook, data or documentation, follow the attribution and modification requirements stated in that file.

## About Configure to WIN

Configure to WIN develops tools and software for B2B quote control, pricing governance, commercial calculation, approval management and decision traceability.

Learn more at [Configure to WIN](https://configure.win/).
