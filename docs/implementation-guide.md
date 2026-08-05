[Back to README](../README.md) · [Open the Excel workbook](../template/cpq-metrics-kpi-dictionary.xlsx) · [Open the CSV dictionary](../data/cpq-metrics.csv) · [Explore the online resource](https://configure.win/resources/cpq-metrics)

# Implementation guide

Use this guide to implement the dictionary as a governed measurement framework.

## Implementation checklist

| Step | Check |
| --- | --- |
| 1 | Define the quote population. |
| 2 | Define the start and end milestones. |
| 3 | Confirm quote revision and supersession rules. |
| 4 | Select the reporting grain. |
| 5 | Confirm numerator and denominator for every rate. |
| 6 | Map the required timestamps. |
| 7 | Map approval events and outcomes. |
| 8 | Map discount, margin and floor-price rules. |
| 9 | Define expected rebate or vendor-incentive treatment. |
| 10 | Define the quote-conversion outcome. |
| 11 | Select analysis dimensions. |
| 12 | Validate missing and duplicate data. |
| 13 | Calculate an internal baseline. |
| 14 | Review dashboard access and ownership. |
| 15 | Document metric changes and version history. |

## 1. Define the quote population

Document which quote records are included and excluded.

Include status, period, quote type, revision and data-completeness rules.

## 2. Define start and end milestones

Select observable events for turnaround metrics.

Apply the same events across comparable quotes.

## 3. Confirm revision and supersession rules

Determine whether revisions are separate observations and how superseded quotes affect denominators and outcomes.

## 4. Select the reporting grain

State whether the result is calculated per quote, approval cycle, approval step or quote line before aggregation.

## 5. Confirm numerators and denominators

For every rate, document inclusion, exclusion and missing-data treatment.

## 6. Map timestamps

Map controlled business events to source fields and confirm timezone and business-calendar treatment.

## 7. Map approval events and outcomes

Preserve cycle, step, group, rule, mode, outcome and resubmission context.

## 8. Map commercial rules

Map discount, margin and floor-price values together with the applicable thresholds and rule versions.

## 9. Define expected incentive treatment

Document whether expected rebates or vendor incentives are included and how assumptions are versioned.

## 10. Define quote conversion

Select one positive outcome, attribution window and unknown-outcome policy.

## 11. Select analysis dimensions

Choose governed dimensions that support management action without fragmenting the population excessively.

## 12. Validate source data

Test missing values, duplicates, event order, duration overlap, currency consistency and dimension mappings.

## 13. Calculate an internal baseline

Use a defined historical period before selecting targets.

Do not label fictional examples or ungoverned historical results as benchmarks.

## 14. Review dashboard access and ownership

Assign:

- metric owner;
- data owner;
- dashboard owner;
- definition approver;
- access policy;
- refresh responsibility.

## 15. Document changes and version history

Record definition, formula, population, policy and source-system changes.

Update the workbook, CSV, JSON, documentation and changelog together.

## Status suggestions

The workbook leaves `Owner`, `Status` and `Notes` available for user input.

Possible controlled status values include:

- Not started
- In review
- Data mapped
- Validation required
- Ready for baseline
- Implemented
- Blocked
- Not applicable

Use one agreed status list.

## Completion criteria

A metric is ready for publication when:

- its purpose is understood;
- population and grain are documented;
- source data is mapped;
- formula and denominator are validated;
- missing-data treatment is defined;
- policy or threshold versions are preserved;
- result ownership is assigned;
- dashboard interpretation is documented;
- changes are version-controlled.

## Machine-readable file

The checklist is available as:

[`data/implementation-checklist.csv`](../data/implementation-checklist.csv)

## Related documentation

- [Workbook guide](workbook-guide.md)
- [Methodology](methodology.md)
- [Data requirements](data-requirements.md)
- [Limitations](limitations.md)
