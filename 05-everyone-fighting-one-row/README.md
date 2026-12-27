# 05 — Everyone Fighting One Row

**Problem:** 1,000 concurrent users update the exact same counter row, causing lock contention and serialized throughput.

## What You'll Test
- Row-level lock pileup from `UPDATE counters SET count = count + 1 WHERE id = 1`
- Reducing contention with sharded counters, append-only inserts, or Redis `INCR`

## Typical Fix
- Increment in Redis (`INCR`) and flush periodically to Postgres
- Or shard the counter across `N` rows and `SUM()` on read
