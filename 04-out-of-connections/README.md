# 04 — Out of Connections

**Problem:** The app opened hundreds of DB connections and never closed/pooled them, hitting `FATAL: sorry, too many clients already`.

## What You'll Test
- Exhausting Postgres `max_connections` with leaked/unpooled clients
- Putting a connection pooler in front of Postgres and enforcing timeouts

## Typical Fix
- Use a small app connection pool and close connections in `finally` blocks
- Add PgBouncer in transaction pooling mode when scaling app instances
