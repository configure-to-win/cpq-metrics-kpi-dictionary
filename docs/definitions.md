[Back to README](../README.md) · [Open the Excel workbook](../template/cpq-metrics-kpi-dictionary.xlsx) · [Open the CSV dictionary](../data/cpq-metrics.csv) · [Explore the online resource](https://configure.win/resources/cpq-metrics)

# Definitions

Use these definitions consistently across workbook implementations, dashboards, data pipelines and reporting periods.

## Metric categories

| Category ID | Category | Definition |
| --- | --- | --- |
| SPEED_FLOW | Speed and flow | Metrics that measure end-to-end elapsed time, active processing, waiting and stalled quote progression. |
| APPROVAL_EFFICIENCY | Approval efficiency | Metrics that measure approval speed, first-pass success, routing complexity and approval automation. |
| COMMERCIAL_CONTROL | Commercial control | Metrics that measure discount exceptions, margin threshold violations, floor-price deviations and rebate-dependent profitability. |
| QUALITY_OUTCOME | Quality and outcome | Metrics that measure quote rework and the selected positive customer or order outcome. |

## Published metrics

| Metric ID | Metric | Definition | Formula | Unit | Grain |
| --- | --- | --- | --- | --- | --- |
| SF-001 | Total quote turnaround time | The complete elapsed time required to move a quote from the selected start milestone to customer-ready release. | Quote released timestamp − quote request received timestamp | Minutes, hours or business days | Quote |
| SF-002 | Active processing time | The sum of active work used to prepare, calculate, validate, approve and release the quote. | Σ active work across preparation, commercial calculation, validation, approval preparation and release | Minutes or hours | Quote |
| SF-003 | Waiting time | The sum of elapsed delay while the quote cannot progress because an input, clarification, commercial data or approval decision is still required. | Σ blocked elapsed time awaiting inputs, product or pricing data, clarification or approval | Minutes or hours | Quote |
| SF-004 | Stale quote rate | The percentage of open quotes with no meaningful activity for longer than an organisation-defined threshold. | (Open quotes older than the selected inactivity threshold ÷ all open quotes) × 100 | Percentage | Quote |
| AE-001 | Approval turnaround time | The elapsed time between submitting a quote for approval and receiving the decision required for the quote to progress. | Approval decided timestamp − approval submitted timestamp | Minutes or hours | Quote |
| AE-002 | First-pass approval rate | The percentage of quotes approved on the first submission without being returned, corrected or resubmitted. | (Quotes approved on first submission ÷ quotes submitted for approval) × 100 | Percentage | Quote |
| AE-003 | Average approval steps | The mean number of approval steps created for each quote routed for approval. | Total approval steps created ÷ quotes routed for approval | Number of steps | Quote |
| AE-004 | Auto-approval rate | The percentage of quotes automatically approved by configured rules without a manual approver decision. | (Quotes auto-approved by configured rules ÷ quotes evaluated by approval logic) × 100 | Percentage | Quote |
| CC-001 | Discount exception rate | The percentage of evaluated quotes that trigger at least one discount exception. | (Quotes with one or more discount exceptions ÷ quotes evaluated for discount rules) × 100 | Percentage | Quote |
| CC-002 | Margin threshold violation rate | The percentage of evaluated quotes whose selected margin measure is below the applicable configured threshold. | (Quotes below the applicable margin threshold ÷ quotes evaluated for that threshold) × 100 | Percentage | Quote |
| CC-003 | Floor-price deviation rate | The percentage of evaluated quotes containing at least one quote line or quote total below the applicable configured floor price. | (Quotes with one or more floor-price deviations ÷ quotes evaluated for floor price) × 100 | Percentage | Quote, based on quote-line evaluation where applicable |
| CC-004 | Rebate-dependent profitability rate | The percentage of evaluated quotes that do not meet the selected profitability threshold on front-end economics but do meet it after expected back-end rebates or vendor incentives are included. | (Quotes meeting the profitability threshold only after expected incentives ÷ quotes evaluated for rebate-dependent profitability) × 100 | Percentage | Quote |
| QO-001 | Quote rework rate | The percentage of completed quotes with at least one recorded rework loop caused by missing inputs, correction, validation findings or approver feedback. | (Completed quotes with at least one rework loop ÷ completed quotes) × 100 | Percentage | Quote |
| QO-002 | Quote conversion rate | The percentage of released quotes with a known outcome that are accepted, ordered or recorded as won according to one consistent definition. | (Accepted or won quotes ÷ released quotes with a known outcome) × 100 | Percentage | Quote |

## Structure terms

| Term | Definition |
| --- | --- |
| **Metric ID** | Stable identifier assigned to a published metric. |
| **Category ID** | Stable machine-readable identifier for a metric category. |
| **Management question** | The business question that the metric is intended to answer. |
| **Definition** | The controlled statement describing what the metric measures. |
| **Formula** | Vendor-neutral calculation logic. |
| **Unit** | Recommended reporting unit, such as hours, percentage or number of steps. |
| **Grain** | Recommended level at which the metric is calculated, usually one quote. |
| **Required fields** | Minimum source-data fields needed to calculate the metric. |
| **Source category** | Typical workflow, system or measurement source. |
| **Measurement note** | Important population, implementation or interpretation caveat. |

## Population terms

| Term | Definition |
| --- | --- |
| **Quote population** | The set of quote records included in the calculation after applying status, period, revision and eligibility rules. |
| **Comparable population** | Quote records sufficiently similar for the intended comparison, considering complexity, type, business unit, region or another governed dimension. |
| **Known outcome** | A released quote for which the selected customer or order outcome has been recorded within the defined attribution window. |
| **Open quote** | A quote included in the organisation’s controlled set of active or unresolved statuses. |
| **Completed quote** | A quote that meets the selected completion policy for the metric, which may differ from customer acceptance. |

## Time terms

| Term | Definition |
| --- | --- |
| **Elapsed time** | Calendar or business time between two controlled events. |
| **Active processing time** | Hands-on work used to progress a quote. It requires explicit measurement or sufficiently granular activity data. |
| **Waiting time** | Elapsed blocked time while required information, data, clarification or a decision is unavailable. |
| **Last meaningful activity** | The most recent event that materially progressed or changed the quote. |
| **Inactivity threshold** | Organisation-defined period after which an open quote is classified as stale. |

## Approval terms

| Term | Definition |
| --- | --- |
| **Approval submission** | The event at which a quote enters the selected approval process or cycle. |
| **Approval decision** | The required approval outcome that allows the quote to proceed or determines another controlled result. |
| **First-pass approval** | Approval on the first submission without a defined return, correction or resubmission. |
| **Approval step** | One recorded approval action or routing step associated with a quote. |
| **Auto-approval** | Approval produced by configured logic without a manual approver decision. |

## Commercial-control terms

| Term | Definition |
| --- | --- |
| **Discount exception** | A result indicating that quoted discounting exceeded the applicable guidance or configured rule. |
| **Margin threshold violation** | A result indicating that the selected margin measure fell below the applicable threshold. |
| **Floor-price deviation** | A quoted value below the applicable configured floor price, evaluated at the required grain. |
| **Rebate-dependent profitability** | Profitability that meets the selected threshold only after expected back-end rebates or vendor incentives are included. |
| **Rule version** | The specific rule, threshold or commercial-policy version used during evaluation. |

## Outcome and quality terms

| Term | Definition |
| --- | --- |
| **Rework loop** | A controlled return, correction, recalculation or validation cycle defined by the organisation. |
| **Quote conversion** | The selected positive customer or order outcome for a released quote with a known outcome. |
| **Attribution window** | The period within which an outcome is associated with a released quote. |
| **Superseded quote** | A quote or revision replaced by another record according to the organisation’s revision policy. |

## Example and benchmark terms

| Term | Definition |
| --- | --- |
| **Illustrative example** | Fictional values used to demonstrate a formula or dashboard structure. |
| **Internal baseline** | A result calculated from the organisation’s own governed data before targets are selected. |
| **Industry benchmark** | A comparison value derived from an external reference population. This dictionary does not provide one. |
| **Target** | A policy or performance objective selected by the organisation. This dictionary does not prescribe one. |

## Related documentation

- [Methodology](methodology.md)
- [Data requirements](data-requirements.md)
- [Metric calculation examples](../examples/metric-calculation-examples.md)
- [Limitations](limitations.md)
