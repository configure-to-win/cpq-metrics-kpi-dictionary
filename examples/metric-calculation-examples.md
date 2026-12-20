[Back to README](../README.md) · [Open the Excel workbook](../template/cpq-metrics-kpi-dictionary.xlsx) · [Open the CSV dictionary](../data/cpq-metrics.csv) · [Explore the online CPQ metrics resource](https://configuretowin.com/resources/cpq-metrics)

# Metric calculation examples

This document contains one fictional calculation example for each published metric.

The examples demonstrate the formulas in the dictionary. They are not customer data, industry benchmarks, target values or recommended policies.

## SF-001 — Total quote turnaround time

**Scenario**

A quote request is received on 4 August 2026 at 09:00 and the customer-ready quote is released on 5 August 2026 at 15:30.

**Input values**

- `quote_request_received=2026-08-04 09:00`
- `quote_released=2026-08-05 15:30`

**Calculation**

```text
2026-08-05 15:30 − 2026-08-04 09:00
```

**Result**

```text
30.5 hours
```

**Interpretation**

The complete elapsed quote turnaround time is 30.5 hours.

## SF-002 — Active processing time

**Scenario**

The quote requires active work for preparation, calculation, validation, approval preparation and release.

**Input values**

- `preparation=45 minutes`
- `commercial_calculation=30 minutes`
- `validation=20 minutes`
- `approval_preparation=15 minutes`
- `release=10 minutes`

**Calculation**

```text
45 + 30 + 20 + 15 + 10
```

**Result**

```text
120 minutes
```

**Interpretation**

The quote requires 2.0 hours of active processing time.

## SF-003 — Waiting time

**Scenario**

The quote is blocked while awaiting product data, pricing clarification and approval.

**Input values**

- `product_data_wait=180 minutes`
- `pricing_clarification_wait=240 minutes`
- `approval_wait=60 minutes`

**Calculation**

```text
180 + 240 + 60
```

**Result**

```text
480 minutes
```

**Interpretation**

The quote accumulates 8.0 hours of waiting time.

## SF-004 — Stale quote rate

**Scenario**

Eighteen of 120 open quotes exceed the organisation-defined inactivity threshold.

**Input values**

- `stale_open_quotes=18`
- `all_open_quotes=120`

**Calculation**

```text
(18 ÷ 120) × 100
```

**Result**

```text
15.0%
```

**Interpretation**

Fifteen percent of the open quote population is classified as stale.

## AE-001 — Approval turnaround time

**Scenario**

A quote is submitted for approval at 10:15 and the required decision is recorded at 14:45 on the same day.

**Input values**

- `approval_submitted=2026-08-05 10:15`
- `approval_decided=2026-08-05 14:45`

**Calculation**

```text
14:45 − 10:15
```

**Result**

```text
4.5 hours
```

**Interpretation**

The approval turnaround time is 4.5 hours.

## AE-002 — First-pass approval rate

**Scenario**

Seventy-two of 90 submitted quotes are approved on the first submission.

**Input values**

- `first_pass_approved_quotes=72`
- `quotes_submitted_for_approval=90`

**Calculation**

```text
(72 ÷ 90) × 100
```

**Result**

```text
80.0%
```

**Interpretation**

Eighty percent of submitted quotes are approved without correction or resubmission.

## AE-003 — Average approval steps

**Scenario**

Ninety reviewed quotes generate 180 approval-step records.

**Input values**

- `approval_steps_created=180`
- `quotes_routed_for_approval=90`

**Calculation**

```text
180 ÷ 90
```

**Result**

```text
2.0 steps
```

**Interpretation**

Reviewed quotes require an average of two approval steps.

## AE-004 — Auto-approval rate

**Scenario**

Configured approval logic automatically approves 140 of 200 evaluated quotes.

**Input values**

- `auto_approved_quotes=140`
- `quotes_evaluated_by_approval_logic=200`

**Calculation**

```text
(140 ÷ 200) × 100
```

**Result**

```text
70.0%
```

**Interpretation**

Seventy percent of evaluated quotes can proceed without manual review.

## CC-001 — Discount exception rate

**Scenario**

Thirty-six of 240 quotes evaluated for discount rules trigger at least one exception.

**Input values**

- `quotes_with_discount_exception=36`
- `quotes_evaluated_for_discount_rules=240`

**Calculation**

```text
(36 ÷ 240) × 100
```

**Result**

```text
15.0%
```

**Interpretation**

Fifteen percent of evaluated quotes exceed configured discount guidance or rules.

## CC-002 — Margin threshold violation rate

**Scenario**

Twenty-eight of 200 evaluated quotes fall below the applicable margin threshold.

**Input values**

- `quotes_below_margin_threshold=28`
- `quotes_evaluated_for_margin_threshold=200`

**Calculation**

```text
(28 ÷ 200) × 100
```

**Result**

```text
14.0%
```

**Interpretation**

Fourteen percent of evaluated quotes violate the applicable margin threshold.

## CC-003 — Floor-price deviation rate

**Scenario**

Twenty-two of 180 evaluated quotes contain at least one price below an applicable floor price.

**Input values**

- `quotes_with_floor_price_deviation=22`
- `quotes_evaluated_for_floor_price=180`

**Calculation**

```text
(22 ÷ 180) × 100
```

**Result**

```text
12.2%
```

**Interpretation**

Approximately 12.2 percent of evaluated quotes contain a floor-price deviation.

## CC-004 — Rebate-dependent profitability rate

**Scenario**

Eighteen of 150 evaluated quotes meet the profitability threshold only after expected incentives are included.

**Input values**

- `rebate_dependent_profitable_quotes=18`
- `quotes_evaluated_for_rebate_dependent_profitability=150`

**Calculation**

```text
(18 ÷ 150) × 100
```

**Result**

```text
12.0%
```

**Interpretation**

Twelve percent of evaluated quotes depend on expected incentives to meet the selected profitability threshold.

## QO-001 — Quote rework rate

**Scenario**

Twenty-four of 160 completed quotes contain at least one recorded rework loop.

**Input values**

- `completed_quotes_with_rework=24`
- `completed_quotes=160`

**Calculation**

```text
(24 ÷ 160) × 100
```

**Result**

```text
15.0%
```

**Interpretation**

Fifteen percent of completed quotes require repeated work after validation or review.

## QO-002 — Quote conversion rate

**Scenario**

Sixty-two of 155 released quotes with a known outcome are accepted, ordered or recorded as won.

**Input values**

- `accepted_or_won_quotes=62`
- `released_quotes_with_known_outcome=155`

**Calculation**

```text
(62 ÷ 155) × 100
```

**Result**

```text
40.0%
```

**Interpretation**

Forty percent of released quotes with a known outcome produce the selected positive outcome.


## Related documentation

- [Definitions](../docs/definitions.md)
- [Methodology](../docs/methodology.md)
- [Data requirements](../docs/data-requirements.md)
- [Limitations](../docs/limitations.md)
