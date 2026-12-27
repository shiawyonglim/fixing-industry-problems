# 01 — Too Many Reads

**Problem:** Everyone reads the same hot data at the exact same time, hammering Postgres CPU and I/O.

## What You'll Test
- Uncached repeated reads against Postgres
- Cache-aside with Redis (and handling cache stampede / thundering herd)

## Typical Fix
- Cache hot keys in Redis with TTL + jitter
- Add indexes for the read path (and read replicas at scale)
