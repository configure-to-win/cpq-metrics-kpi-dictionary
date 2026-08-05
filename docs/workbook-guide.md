[Back to README](../README.md) · [Open the Excel workbook](../template/cpq-metrics-kpi-dictionary.xlsx) · [Open the CSV dictionary](../data/cpq-metrics.csv) · [Explore the online resource](https://configure.win/resources/cpq-metrics)

# Workbook guide

This guide explains how to use the four worksheets in the **CPQ Metrics KPI Dictionary** and how they relate to the machine-readable repository files.

## Choose the appropriate worksheet

| Analysis need | Worksheet | What it contains | How to use it |
| --- | --- | --- | --- |
| Select and define metrics | **KPI dictionary** | Controlled management questions, definitions, formulas, units, grain, required fields and measurement notes | Use as the primary business reference for metric design and governance. |
| Design reporting views | **Dashboard specification** | Recommended dashboard views, widgets, visualisations, dimensions and management questions | Use as a vendor-neutral starting point for analytics and BI design. |
| Map source data | **Data requirements** | Required timestamps, events, measures, outcomes and analysis dimensions | Use with system owners and data teams to assess implementation readiness. |
| Govern implementation | **Implementation checklist** | Fifteen steps covering scope, data mapping, validation, ownership and change control | Complete before publishing KPI results or comparing teams and periods. |

## Worksheet 1: KPI dictionary

The sheet contains 14 metrics across four categories:

- Speed and flow
- Approval efficiency
- Commercial control
- Quality and outcome

For each metric, review:

1. the management question;
2. the controlled definition;
3. the formula;
4. the reporting unit;
5. the calculation grain;
6. the required source fields;
7. the typical source category;
8. the measurement note.

Do not copy a formula into production reporting before defining its population, event policy, denominator and revision treatment.

The equivalent machine-readable files are:

- [`data/cpq-metrics.csv`](../data/cpq-metrics.csv)
- [`data/cpq-metrics.json`](../data/cpq-metrics.json)

## Worksheet 2: Dashboard specification

The dashboard specification contains five recommended views:

- Executive overview
- Speed and flow
- Approval efficiency
- Commercial control
- Quality and outcomes

Each row defines:

- the view;
- its purpose;
- the widget;
- the recommended visualisation;
- the primary metric;
- suggested dimensions;
- the management question.

This specification is a vendor-neutral design reference. It is not a screenshot of built-in Configure to WIN dashboards and does not contain customer data.

The equivalent machine-readable file is:

[`data/dashboard-specification.csv`](../data/dashboard-specification.csv)

See [Dashboard guide](dashboard-guide.md).

## Worksheet 3: Data requirements

Use this sheet to determine whether the required data is available, sufficiently precise and governed.

It covers:

- quote identifiers and statuses;
- request and release timestamps;
- active-work and waiting-state measurement;
- approval events, steps, mode and outcome;
- rework events;
- discount, margin and floor-price rules;
- expected rebate or vendor-incentive values;
- customer or order outcomes;
- analysis dimensions.

Data availability is not the same as product functionality. Some metrics require explicit workflow instrumentation, measurement studies or external CRM and order data.

The equivalent machine-readable file is:

[`data/data-requirements.csv`](../data/data-requirements.csv)

See [Data requirements](data-requirements.md).

## Worksheet 4: Implementation checklist

Use the checklist to assign ownership and record implementation status.

The sheet includes editable columns for:

- Owner
- Status
- Notes

The checklist should be completed before publishing results. A technically correct formula is not sufficient when the population, events, thresholds or outcome policies remain undefined.

The equivalent machine-readable file is:

[`data/implementation-checklist.csv`](../data/implementation-checklist.csv)

See [Implementation guide](implementation-guide.md).

## Recommended operating sequence

1. Define the quote population.
2. Select the management questions.
3. Agree the relevant metric definitions.
4. Define start, end, approval and outcome events.
5. Select the reporting grain.
6. Confirm numerators and denominators.
7. Map required source data.
8. Define thresholds and rule-version treatment.
9. Validate missing, duplicate and superseded records.
10. Calculate an internal baseline.
11. Build dashboard views.
12. Assign ownership and access.
13. Record definition changes and version history.

## Machine-readable use

Use the CSV files for spreadsheet, BI and data-pipeline work.

Use the JSON file for applications, documentation generators and integration workflows.

Validate the JSON structure with:

[`schema/cpq-metric.schema.json`](../schema/cpq-metric.schema.json)

## Related documentation

- [Definitions](definitions.md)
- [Methodology](methodology.md)
- [Dashboard guide](dashboard-guide.md)
- [Data requirements](data-requirements.md)
- [Implementation guide](implementation-guide.md)
- [Limitations](limitations.md)
