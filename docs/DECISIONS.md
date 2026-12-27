# Decisions

## 001: Deterministic S3 keys for idempotent ingestion
Each GH Archive hour maps to exactly one S3 key, so re-running overwrites
or skips it and never creates duplicates.