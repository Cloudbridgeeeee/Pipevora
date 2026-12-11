# Pipevora — proposed AWS architecture

Pipevora is designed on AWS so scattered operational records are joined in one place, models run as new readings arrive, and each utility's network data stays private.

## Request flow

1. Loggers + records
2. AWS IoT Core
3. Amazon S3
4. Timestream
5. SageMaker AI
6. DynamoDB
7. Crew inspection
8. Bedrock summary

## Services

### Amazon SageMaker AI

**Role:** Train and host loss models

Trains zone water-balance and change-detection models on flows, pressure, billing and repair history, evaluating them against confirmed leak findings.

### AWS IoT Core

**Role:** Connect loggers and meters

Securely connects pressure loggers and bulk meters where they exist, authenticating each device and routing readings into the pipeline.

### Amazon Timestream

**Role:** Store recent readings

Keeps recent pressure and flow readings in a time-series store for night-flow analysis and fast charting.

### Amazon S3

**Role:** Store records and history

Holds billing extracts, repair logs and historical readings encrypted at rest, partitioned per utility.

### AWS Lambda

**Role:** Score zones

Recomputes zone balances and rankings whenever new data arrives and pushes changes to the inspection list.

### Amazon DynamoDB

**Role:** Keep rankings and outcomes

Stores zone rankings, evidence, inspection results and repair outcomes for the workspace and reports.

### Amazon Bedrock

**Role:** Draft programme summaries

Drafts plain-language NRW progress summaries for managers and funders from confirmed data, always edited by a person.

## Principles

- **Start with what exists** — No new sensors are needed for a pilot.
- **Confidence is visible** — Data gaps reduce confidence, and the map shows it.
- **Outcomes close the loop** — Every repair result improves the next ranking.

## Safeguards

- **Engineers decide** — Pipevora ranks zones. Engineers decide where crews go and what is repaired.
- **Honest confidence** — Rankings show where sparse data makes them less certain.
- **Customers not accused** — Billing anomalies are leads for review, not evidence of illegal connections.
- **Critical data protected** — Network data is encrypted, access-controlled and isolated per utility.

## MVP scope

We start with a handful of district metered areas or supply zones. Pipevora joins your existing records, ranks zones for inspection, and tracks what changes after your crews investigate.

- Flow, pressure, billing and repair import
- Zone water balance estimates
- Ranked inspection list with confidence
- Inspection and repair logging
- Before / after loss comparison
