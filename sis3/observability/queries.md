# Saved CloudWatch Logs Insights queries

Both are saved in the account under the `cad-sis4` folder and are reproduced here
so the text is in the repository, which is what Practice 8 step 7 asks for.

Scope both of them deliberately: a query is billed at **$0.005 per GB scanned**,
regardless of how many rows come back, and the scan covers every log group and
the whole time range selected. Pick the one or two groups involved and the last
hour, never "last 4 weeks, all groups".

## 1. Order outcomes by type

Answers "is anything failing, and is the deduplication actually firing?" in one
table. `Outcome` is the EMF dimension, so the same field drives both the metric
and this query.

```
fields @timestamp, event, dedupKey, Outcome
| filter ispresent(event)
| stats count(*) as events by event
| sort events desc
```

Log group: `/ecs/cad-sis3-dev-worker`

## 2. p95 latency per outcome

The week-13 slide on alarms is explicit that an average hides the tail: "an
average latency of 180 ms can hide 3 % of users waiting 8 seconds". This query
reports p50, p95 and p99 side by side so the gap between them is visible.

```
fields @timestamp, Outcome, latencyMs
| filter ispresent(latencyMs)
| stats count(*) as n,
        pct(latencyMs, 50) as p50,
        pct(latencyMs, 95) as p95,
        pct(latencyMs, 99) as p99
      by Outcome
| sort n desc
```

Log groups: `/ecs/cad-sis3-dev-worker` and `/aws/lambda/cad-sis4-dev-order-api`

## 3. Errors by type (the one the assignment names)

```
fields @timestamp, event, error, cancellationReasons, messageId
| filter event in ["order.failed", "record.unparseable", "delete.failed"]
| stats count(*) as occurrences by event, error
| sort occurrences desc
```

Log group: `/ecs/cad-sis3-dev-worker`
