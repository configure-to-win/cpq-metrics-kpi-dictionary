[Back to README](../README.md) · [Open the Excel workbook](../template/cpq-metrics-kpi-dictionary.xlsx) · [Open the CSV dictionary](../data/cpq-metrics.csv) · [Explore the online resource](https://configure.win/resources/cpq-metrics)

# Data requirements

This guide describes the minimum source data required to calculate or segment the published metrics.

Data availability is not the same as product functionality. Some requirements need explicit workflow instrumentation, process measurement or external outcome data.

## Required fields

| Field | Data type | Source category | Required for | Requirement | Implementation note |
| --- | --- | --- | --- | --- | --- |
| Quote ID | Identifier | CPQ or quote workflow | All metrics | Required | Document how revisions, duplicates and superseded quotes retain or receive identifiers. |
| Quote request received | Timestamp | CRM, request workflow or CPQ | Total quote turnaround time | Required for turnaround | Choose one start event and apply it consistently across comparable quotes. |
| Quote released | Timestamp | CPQ, document workflow or CRM | Total quote turnaround time and quote conversion denominator | Required for turnaround and outcome | Use actual customer-ready release rather than internal approval unless those events are intentionally identical. |
| Active work durations | Duration | Process measurement or workflow instrumentation | Active processing time | Additional measurement required | Capture by activity, timer or structured measurement study. Do not infer solely from status duration. |
| Waiting-state durations | Duration | Workflow events or process measurement | Waiting time | Additional measurement required | Define the waiting-state taxonomy and prevent overlap with active work and rework. |
| Last meaningful activity | Timestamp | CPQ or workflow event log | Stale quote rate | Required for staleness | Exclude automated refreshes or technical events that do not represent meaningful progress. |
| Approval submitted | Timestamp | Approval workflow | Approval turnaround time | Required for approval timing | Preserve the submission event for each approval cycle when resubmission is possible. |
| Approval decided | Timestamp | Approval workflow | Approval turnaround time | Required for approval timing | Store the decision outcome together with the timestamp. |
| Approval steps | Integer | Approval workflow | Average approval steps | Required for routing analysis | Preserve step sequence, approval group and parallel or sequential routing where applicable. |
| Approval mode and outcome | Category | Approval workflow | First-pass approval rate and auto-approval rate | Required | Use controlled categories that distinguish automated and manual decisions. |
| Rework event | Category | CPQ, validation or approval workflow | Quote rework rate and first-pass approval rate | Required for reliable rework measurement | Define one rework loop and distinguish it from normal development or customer-requested revision. |
| Discount exception flag | Boolean | Commercial-rule evaluation | Discount exception rate | Required | Preserve the applicable rule or threshold version used during evaluation. |
| Margin value and threshold | Decimal | Calculation engine and commercial policy | Margin threshold violation rate | Required | Use the same margin basis and threshold context in both numerator and denominator. |
| Quoted price and floor price | Currency value | Quote line, price list and calculation engine | Floor-price deviation rate | Required | Retain quote-line grain and currency context before aggregating to a quote-level flag. |
| Front-end and incentive-adjusted profitability | Decimal | Calculation engine | Rebate-dependent profitability rate | Required | Preserve the assumptions, expected incentive values and threshold version used in the calculation. |
| Quote status | Category | CPQ or quote workflow | Stale quote rate and population definitions | Required | Use a controlled status dictionary and document inclusion and exclusion rules. |
| Customer or order outcome | External outcome | CRM, order management or customer acceptance | Quote conversion rate | External outcome data normally required | Define the positive outcome, attribution window and treatment of revised or superseded quotes. |
| Analysis dimensions | Dimension | CPQ, master data or CRM | All diagnostic analysis | Recommended | Use governed values where possible and avoid uncontrolled free-text categories. |

## Identifier and revision requirements

Use a stable Quote ID and document:

- whether a revision retains or receives a new identifier;
- how duplicates are detected;
- how superseded quotes are linked;
- which record is included in a denominator;
- whether a quote can appear more than once in one reporting period.

## Timestamp requirements

Store timestamps with a consistent timezone policy.

Important events include:

- quote request received;
- quote released;
- last meaningful activity;
- approval submitted;
- approval decided;
- customer or order outcome date.

Validate event order before calculating elapsed time.

## Active-work and waiting-state measurement

Active processing time and waiting time cannot be calculated reliably from a small number of status timestamps alone.

Possible methods include:

- explicit timers;
- activity-level workflow events;
- structured time capture;
- process-mining events;
- a controlled measurement study.

Define a mutually exclusive taxonomy where possible to prevent overlap.

## Approval data

Preserve:

- approval-cycle identifier;
- step sequence;
- approval group;
- rule;
- manual or automatic mode;
- decision outcome;
- submission and decision timestamps;
- return or resubmission indicators;
- parallel or sequential routing.

## Commercial-rule data

For discount, margin and floor-price metrics, preserve the applicable:

- rule identifier;
- threshold;
- rule version;
- evaluation timestamp;
- quote-line result;
- quote-level result;
- currency context.

For rebate-dependent profitability, preserve expected incentive assumptions and the profitability definition.

## Outcome data

Quote conversion normally requires CRM, order-management or customer-acceptance data.

Define:

- the positive outcome;
- known versus unknown outcome;
- attribution window;
- treatment of partial orders;
- treatment of revised, expired or superseded quotes.

## Analysis dimensions

Useful dimensions include complexity, business unit, region, quote type, product family, vendor, customer segment, owner and approval group.

Use governed values rather than uncontrolled free text where possible.

## Data-quality checks

Before calculation, test for:

- missing Quote IDs;
- duplicate records;
- missing or reversed timestamps;
- inconsistent timezone conversion;
- overlapping durations;
- incomplete approval cycles;
- missing rule or threshold versions;
- currency inconsistency;
- unknown outcomes;
- invalid dimension values;
- unexpectedly changing record counts.

## Machine-readable file

The complete table is available as:

[`data/data-requirements.csv`](../data/data-requirements.csv)

## Related documentation

- [Definitions](definitions.md)
- [Methodology](methodology.md)
- [Implementation guide](implementation-guide.md)
- [Limitations](limitations.md)
