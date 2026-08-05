[Back to README](../README.md) · [Open the Excel workbook](../template/cpq-metrics-kpi-dictionary.xlsx) · [Open the CSV dictionary](../data/cpq-metrics.csv) · [Explore the online resource](https://configure.win/resources/cpq-metrics)

# Dashboard guide

This guide explains the vendor-neutral dashboard specification included with the dictionary.

The specification is not a screenshot of built-in Configure to WIN dashboards. It provides a structured starting point for BI, analytics and reporting design.

## General design principles

- Show the metric definition and population close to the result.
- Display the reporting period and last refresh date.
- Make filters and segmentation dimensions visible.
- Distinguish elapsed time, active work and waiting time.
- Use distributions and percentiles where averages hide variation.
- Show numerator and denominator counts for rate metrics.
- Identify the rule or threshold version used for commercial-control metrics.
- Separate expected incentive values from settled financial values.
- Preserve drill-through to quote or workflow records where access policy permits.
- Do not present fictional example values as customer performance or benchmarks.

## Executive overview

**Purpose**

Show whether quote speed, approval efficiency and commercial risk are moving in the desired direction.

**Management question**

Are quote speed, approval efficiency, commercial risk and outcomes improving?

| Widget | Visualisation | Primary metric | Metric ID | Suggested dimensions |
| --- | --- | --- | --- | --- |
| Total quote turnaround time | KPI tiles, time trends and exception summaries | Total quote turnaround time | SF-001 | Period; Quote type; Complexity; Region; Business unit |
| Approval turnaround time | KPI tiles, time trends and exception summaries | Approval turnaround time | AE-001 | Period; Quote type; Complexity; Region; Business unit |
| Quote rework rate | KPI tiles, time trends and exception summaries | Quote rework rate | QO-001 | Period; Quote type; Complexity; Region; Business unit |
| Discount exception rate | KPI tiles, time trends and exception summaries | Discount exception rate | CC-001 | Period; Quote type; Complexity; Region; Business unit |
| Margin threshold violation rate | KPI tiles, time trends and exception summaries | Margin threshold violation rate | CC-002 | Period; Quote type; Complexity; Region; Business unit |
| Quote conversion rate | KPI tiles, time trends and exception summaries | Quote conversion rate | QO-002 | Period; Quote type; Complexity; Region; Business unit |

## Speed and flow

**Purpose**

Explain where quote elapsed time is composed and where open quotes stop progressing.

**Management question**

Where does elapsed time accumulate and why do quotes become stale?

| Widget | Visualisation | Primary metric | Metric ID | Suggested dimensions |
| --- | --- | --- | --- | --- |
| Active processing versus waiting time | Stacked bars, stage bars, ageing bands and trend lines | Active processing versus waiting time | — | Quote complexity; Owner; Product family; Customer segment |
| Stage elapsed time | Stacked bars, stage bars, ageing bands and trend lines | Stage elapsed time | — | Quote complexity; Owner; Product family; Customer segment |
| Stale quote rate | Stacked bars, stage bars, ageing bands and trend lines | Stale quote rate | SF-004 | Quote complexity; Owner; Product family; Customer segment |
| Delay-reason distribution | Stacked bars, stage bars, ageing bands and trend lines | Delay-reason distribution | — | Quote complexity; Owner; Product family; Customer segment |

## Approval efficiency

**Purpose**

Show where approval routing creates delay, correction or unnecessary manual review.

**Management question**

Which approval routes create delay, correction or unnecessary manual review?

| Widget | Visualisation | Primary metric | Metric ID | Suggested dimensions |
| --- | --- | --- | --- | --- |
| Approval turnaround time | KPI tiles, approval-stage breakdown and approval-group comparison | Approval turnaround time | AE-001 | Approval group; Rule; Exception type; Decision outcome |
| First-pass approval rate | KPI tiles, approval-stage breakdown and approval-group comparison | First-pass approval rate | AE-002 | Approval group; Rule; Exception type; Decision outcome |
| Average approval steps | KPI tiles, approval-stage breakdown and approval-group comparison | Average approval steps | AE-003 | Approval group; Rule; Exception type; Decision outcome |
| Auto-approval rate | KPI tiles, approval-stage breakdown and approval-group comparison | Auto-approval rate | AE-004 | Approval group; Rule; Exception type; Decision outcome |

## Commercial control

**Purpose**

Show where quotes leave configured pricing, margin or profitability boundaries.

**Management question**

Where do quotes leave configured pricing, margin or profitability boundaries?

| Widget | Visualisation | Primary metric | Metric ID | Suggested dimensions |
| --- | --- | --- | --- | --- |
| Discount exception rate | Exception trend, threshold distribution and segmented comparison | Discount exception rate | CC-001 | Customer segment; Product family; Vendor; Currency; Region |
| Margin threshold violation rate | Exception trend, threshold distribution and segmented comparison | Margin threshold violation rate | CC-002 | Customer segment; Product family; Vendor; Currency; Region |
| Floor-price deviation rate | Exception trend, threshold distribution and segmented comparison | Floor-price deviation rate | CC-003 | Customer segment; Product family; Vendor; Currency; Region |
| Rebate-dependent profitability rate | Exception trend, threshold distribution and segmented comparison | Rebate-dependent profitability rate | CC-004 | Customer segment; Product family; Vendor; Currency; Region |

## Quality and outcomes

**Purpose**

Connect quote-process quality to the final customer or order outcome.

**Management question**

How do rework and commercial exceptions relate to customer outcomes?

| Widget | Visualisation | Primary metric | Metric ID | Suggested dimensions |
| --- | --- | --- | --- | --- |
| Quote rework rate | Trend lines, cohort comparison and outcome breakdown | Quote rework rate | QO-001 | Quote type; Complexity; Owner; Customer segment; Outcome period |
| Quote conversion rate | Trend lines, cohort comparison and outcome breakdown | Quote conversion rate | QO-002 | Quote type; Complexity; Owner; Customer segment; Outcome period |
| Rework reason | Trend lines, cohort comparison and outcome breakdown | Rework reason | — | Quote type; Complexity; Owner; Customer segment; Outcome period |
| Conversion by complexity or exception status | Trend lines, cohort comparison and outcome breakdown | Conversion by complexity or exception status | — | Quote type; Complexity; Owner; Customer segment; Outcome period |


## Executive overview guidance

The executive overview should remain compact.

Recommended elements include:

- current value;
- previous-period comparison;
- numerator and denominator where relevant;
- trend;
- exception count;
- segmentation or drill-through link;
- definition and population note.

Do not combine unrelated metrics into one composite score unless the weighting method is explicitly defined and governed.

## Speed and flow guidance

Elapsed time should be decomposed where possible.

Useful views include:

- active processing versus waiting;
- stage elapsed time;
- ageing bands;
- stale open quotes;
- delay-reason distribution;
- trends by complexity, owner or product family.

Do not infer active work from elapsed status duration without supporting measurement.

## Approval efficiency guidance

Approval reporting should distinguish:

- submission cycle;
- approval step;
- manual versus automatic mode;
- decision outcome;
- return or resubmission;
- parallel versus sequential routing;
- approval group and rule.

A lower step count is not automatically better when higher commercial risk requires broader review.

## Commercial-control guidance

Display the denominator and applicable policy context for:

- discount exceptions;
- margin threshold violations;
- floor-price deviations;
- rebate-dependent profitability.

Where line-level exceptions are aggregated to quote level, count each quote once.

## Quality and outcome guidance

Connect rework and exception patterns with customer or order outcomes only after defining:

- completed quote population;
- positive outcome;
- attribution window;
- revision treatment;
- unknown outcome handling.

Correlation does not establish causation.

## Example data

Use [`examples/quote-performance-dashboard-example.csv`](../examples/quote-performance-dashboard-example.csv) to test visualisations and data models.

The file contains fictional values for two periods. It is not customer data, benchmark data or a recommended target.

## Related documentation

- [Methodology](methodology.md)
- [Data requirements](data-requirements.md)
- [Metric calculation examples](../examples/metric-calculation-examples.md)
- [Limitations](limitations.md)
