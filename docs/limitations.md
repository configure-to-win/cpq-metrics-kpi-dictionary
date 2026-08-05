[Back to README](../README.md) · [Open the Excel workbook](../template/cpq-metrics-kpi-dictionary.xlsx) · [Open the CSV dictionary](../data/cpq-metrics.csv) · [Explore the online resource](https://configure.win/resources/cpq-metrics)

# Limitations

The CPQ Metrics KPI Dictionary is a practical measurement framework. Consider the following boundaries before implementing, comparing or reporting results.

## No industry benchmark or target

The dictionary does not provide:

- industry-average quote turnaround time;
- target approval speed;
- acceptable exception rates;
- recommended margin thresholds;
- recommended auto-approval levels;
- target conversion rates;
- a composite performance score.

Appropriate values vary by quote complexity, product mix, channel, market, workflow and commercial policy.

## Definitions require organisational decisions

The published formulas do not remove the need to define:

- quote population;
- start and end events;
- business-calendar treatment;
- revision and supersession policy;
- approval-cycle boundary;
- inactivity threshold;
- positive outcome;
- attribution window;
- applicable rules and thresholds;
- aggregation method.

Results are not comparable when these decisions differ materially.

## Active work requires measurement

Active processing time normally requires explicit instrumentation, activity-level events, time capture or a structured measurement study.

Status duration alone does not establish hands-on work.

## Waiting categories can overlap

Waiting for input, product data, pricing clarification and approval can overlap unless the workflow taxonomy prevents it.

Avoid summing overlapping durations.

## Stale thresholds are policy choices

A stale quote rate depends on an organisation-defined inactivity threshold.

The dictionary does not prescribe one universal threshold.

## Approval metrics depend on cycle definitions

Approval turnaround, first-pass approval and approval-step metrics can change materially depending on:

- whether resubmission starts a new cycle;
- whether parallel steps are counted individually;
- whether withdrawn submissions are included;
- which decision ends the cycle;
- whether manual and automatic paths share one denominator.

Document the chosen policy.

## Fewer approval steps are not automatically better

A lower number of steps can reflect efficiency, insufficient policy coverage or an inappropriate routing design.

Interpret approval metrics together with commercial risk and outcome quality.

## Commercial-control metrics depend on policy versions

Discount, margin and floor-price exception rates are meaningful only when the applicable rule and threshold versions are preserved.

A policy change can create a break in trend without a change in seller behaviour.

## Expected incentives are not settled values

Rebate-dependent profitability can include expected rebates or vendor incentives.

The framework does not perform:

- rebate settlement;
- claim submission;
- accrual accounting;
- vendor-program administration;
- financial reconciliation.

Expected profitability can differ from realised profitability.

## Currency treatment must be controlled

The dictionary identifies currency context but does not provide a currency-conversion method.

Do not aggregate monetary values across currencies without a separate governed conversion process.

## Conversion requires external outcome data

Quote conversion normally depends on CRM, order-management or acceptance data.

Missing or delayed outcomes can bias the result.

## Rework definitions vary

A rework loop must be distinguished from:

- normal quote development;
- customer-requested revision;
- commercial negotiation;
- administrative correction;
- duplicate workflow events.

The dictionary does not impose one universal event taxonomy.

## Aggregation can change interpretation

Averages can hide skew and outliers.

Simple averages of percentages can differ from value-weighted results. Select and document the appropriate aggregation method.

## Segmentation can reduce reliability

Very small segments can create unstable results and confidentiality risks.

Apply minimum population rules where necessary.

## Example values are fictional

Files under `examples/` contain fictional values.

They are not:

- customer data;
- benchmark data;
- target values;
- recommended thresholds;
- evidence of product performance;
- advice.

## The dashboard specification is illustrative

The dashboard specification describes recommended views and widgets.

It is not a statement that every metric is currently available as a built-in Configure to WIN report or dashboard.

## Data quality remains the user’s responsibility

The user remains responsible for:

- source-data accuracy;
- event mapping;
- duplicate treatment;
- timezone handling;
- currency consistency;
- rule and threshold versions;
- outcome definitions;
- access control;
- interpretation;
- suitability for the intended purpose.

## No professional advice

The dictionary does not provide legal, accounting, financial, pricing or commercial advice.

## Related documentation

- [Methodology](methodology.md)
- [Definitions](definitions.md)
- [Data requirements](data-requirements.md)
- [Implementation guide](implementation-guide.md)
