# 02 — Too Many Writes

**Problem:** Everyone clicks "Save" at the exact same second, saturating WAL, disk I/O, and write latency.

## What You'll Test
- Direct concurrent `INSERT`/`UPDATE` storm on Postgres
- Buffering writes (batching / queue) before flushing to Postgres

## Typical Fix
- Batch inserts or queue writes asynchronously
- Keep transactions short and avoid unnecessary indexes on write-heavy tables
