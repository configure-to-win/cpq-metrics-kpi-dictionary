[Back to README](../README.md) · [Open the Excel workbook](../template/cpq-metrics-kpi-dictionary.xlsx) · [Open the CSV dictionary](../data/cpq-metrics.csv) · [Explore the online resource](https://configure.win/resources/cpq-metrics)

# Methodology

This document specifies how to implement the published metrics consistently. It complements [Definitions](definitions.md), which contains the controlled terminology.

## 1. Define the management question

Select a metric because its management question is relevant to a decision or improvement objective.

Do not begin with an available chart or source field and then assign a metric name retrospectively.

## 2. Define the quote population

Document:

- included quote types and statuses;
- reporting period;
- business unit, region or segment scope;
- treatment of test, duplicate and incomplete records;
- quote-revision and supersession policy;
- minimum data-completeness requirements;
- treatment of cancelled, withdrawn or expired quotes.

Use the same population rules across comparable periods.

## 3. Define the reporting grain

Most published metrics use one quote as the reporting grain.

Some inputs originate below quote level. For example, floor-price deviations may be evaluated per quote line and then aggregated to a quote-level exception flag.

Do not double-count a quote when several lines trigger the same quote-level metric.

## 4. Define controlled events

Time metrics depend on observable events.

Examples include:

- Quote request received
- Quote released
- Approval submitted
- Approval decided
- Last meaningful activity
- Outcome date

Use actual workflow events where possible. Do not substitute an internal approval timestamp for customer-ready release unless the organisation intentionally defines those events as identical.

## 5. Select the time basis

State whether elapsed-time metrics use:

- calendar minutes or hours;
- business minutes or hours;
- business days;
- another controlled service-calendar convention.

Use one time basis within a comparable result.

### Total quote turnaround time

```text
Total quote turnaround time
= Quote released timestamp
− Quote request received timestamp
```

### Approval turnaround time

```text
Approval turnaround time
= Approval decided timestamp
− Approval submitted timestamp
```

### Active processing time

```text
Active processing time
= Sum of measured hands-on work used to progress the quote
```

Active processing time requires explicit time capture, workflow activity durations or a structured measurement exercise. Do not infer it solely from status duration.

### Waiting time

```text
Waiting time
= Sum of elapsed blocked time awaiting required input, data, clarification or approval
```

Prevent overlap between active processing, waiting and rework categories.

## 6. Define rate numerators and denominators

For every rate, document:

- numerator event or condition;
- denominator population;
- exclusions;
- treatment of missing values;
- treatment of multiple events per quote;
- treatment of revisions and superseded records.

### Stale quote rate

```text
Stale quote rate
= Open quotes older than the selected inactivity threshold
÷ All open quotes
× 100
```

The inactivity threshold is an organisational policy, not an industry constant.

### First-pass approval rate

```text
First-pass approval rate
= Quotes approved on first submission
÷ Quotes submitted for approval
× 100
```

Define how withdrawn, incomplete and superseded submissions are treated.

### Auto-approval rate

```text
Auto-approval rate
= Quotes auto-approved by configured rules
÷ Quotes evaluated by approval logic
× 100
```

Interpret the result together with complexity, policy coverage and commercial risk.

### Commercial-control rates

Use a quote-level numerator unless the metric is intentionally reported at another grain.

Where rules are evaluated at quote-line level, aggregate the result into one quote-level flag before calculating the rate.

### Quote rework rate

```text
Quote rework rate
= Completed quotes with at least one defined rework loop
÷ Completed quotes
× 100
```

Distinguish correction from normal quote development and customer-requested revision.

### Quote conversion rate

```text
Quote conversion rate
= Accepted or won quotes
÷ Released quotes with a known outcome
× 100
```

Define the positive outcome, attribution window and treatment of revised, expired and superseded quotes.

## 7. Preserve commercial-rule context

For discount, margin, floor-price and rebate-dependent profitability metrics, retain:

- rule or threshold identifier;
- rule or threshold version;
- evaluation timestamp;
- currency context;
- quote-line and quote-level results where relevant;
- expected incentive assumptions;
- selected profitability definition.

Do not compare results that used materially different policies without identifying the change.

## 8. Separate expected and settled values

Rebate-dependent profitability can use expected rebates or vendor incentives.

Expected values are not settled values. The metric does not perform:

- rebate settlement;
- claim submission;
- accrual accounting;
- vendor-program administration;
- financial reconciliation.

Preserve the assumptions and incentive version used during calculation.

## 9. Select aggregation methods

Use medians, percentiles or distributions for skewed elapsed-time metrics where appropriate.

When aggregating financial ratios, calculate the intended weighted result from aggregated monetary values where necessary rather than averaging record-level percentages.

State the aggregation method with the result.

## 10. Apply analysis dimensions

Useful dimensions include:

- period;
- quote type;
- complexity;
- business unit;
- region;
- owner;
- product family;
- vendor;
- customer segment;
- approval group;
- rule;
- exception type;
- outcome.

Use governed categories where possible. Avoid uncontrolled free-text segmentation.

## 11. Validate data quality

Before publishing results, test for:

- missing identifiers;
- duplicate records;
- impossible event order;
- missing timestamps;
- negative or overlapping durations;
- unmatched approval cycles;
- inconsistent currency;
- missing thresholds or rule versions;
- unknown outcomes;
- incomplete dimension mappings;
- changes in source-system logic.

Document data-quality exclusions.

## 12. Establish an internal baseline

Calculate results on a defined historical period before selecting targets.

A baseline is valid only for the stated:

- population;
- event definitions;
- time basis;
- outcome policy;
- threshold version;
- aggregation method;
- data-completeness level.

The dictionary does not provide external benchmark or target values.

## 13. Version and govern changes

When a definition, formula, population or policy changes:

1. record the change in `CHANGELOG.md`;
2. update the affected metric version and date;
3. update CSV, JSON, documentation and workbook content;
4. preserve prior results or label the break in comparability;
5. communicate the change to dashboard users.

## Recommended implementation sequence

1. Define the quote population.
2. Define start and end milestones.
3. Confirm revision and supersession rules.
4. Select the reporting grain.
5. Confirm numerators and denominators.
6. Map required timestamps and events.
7. Map approval and commercial-rule data.
8. Define incentive and outcome treatment.
9. Select analysis dimensions.
10. Validate source data.
11. Calculate an internal baseline.
12. Build dashboard views.
13. Assign ownership.
14. Control access.
15. document changes and version history.

## Related documentation

- [Definitions](definitions.md)
- [Data requirements](data-requirements.md)
- [Dashboard guide](dashboard-guide.md)
- [Implementation guide](implementation-guide.md)
- [Limitations](limitations.md)
