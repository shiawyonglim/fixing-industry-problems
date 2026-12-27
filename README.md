# DB Panic Room

Hands-on scenarios for the most common production database and backend meltdowns—what breaks, how to reproduce it, and the minimal fix.

## Quick Start

```bash
docker compose up -d
```

Stop and clean up:

```bash
docker compose down -v
```

## Scenarios

| # | Folder | Scenario |
|---|---|---|
| 01 | [`01-too-many-reads/`](01-too-many-reads/) | Too many reads to handle |
| 02 | [`02-too-many-writes/`](02-too-many-writes/) | Too many writes at once |
| 03 | [`03-messy-database/`](03-messy-database/) | Messy database |
| 04 | [`04-out-of-connections/`](04-out-of-connections/) | Ran out of database connections |
| 05 | [`05-everyone-fighting-one-row/`](05-everyone-fighting-one-row/) | Everyone fighting over one row |
| 06 | [`06-double-click-double-charge/`](06-double-click-double-charge/) | The "Double Click" Disaster: Charging someone twice |
| 07 | [`07-n-plus-1-query-trap/`](07-n-plus-1-query-trap/) | The N+1 Query Trap: Death by a thousand tiny questions |
| 08 | [`08-retry-storm/`](08-retry-storm/) | Hammering a Dying Service: The Retry Storm |
| 09 | [`09-worked-on-my-100-rows-migration/`](09-worked-on-my-100-rows-migration/) | The "Worked on My 100 Rows" Migration |
| 10 | [`10-lost-background-jobs/`](10-lost-background-jobs/) | Lost Background Jobs: The Silent Disappearance |
| 11 | [`11-returning-too-much-data/`](11-returning-too-much-data/) | Returning Way Too Much Data |
| 12 | [`12-no-rate-limits/`](12-no-rate-limits/) | No Rate Limits: The One Greed Monster |
| 13 | [`13-wrong-user-idor-leak/`](13-wrong-user-idor-leak/) | The "Whoops, Wrong User" Leak |
| 14 | [`14-flying-blind-no-logs-tracing/`](14-flying-blind-no-logs-tracing/) | Flying Blind: No Logs or Tracing |
| 15 | [`15-slow-blocking-data-flow/`](15-slow-blocking-data-flow/) | Slow Data Flow: Waiting on Stuff That Doesn't Need to Block |
| 16 | [`16-ghost-cache-stale-price/`](16-ghost-cache-stale-price/) | Ghost Cache: Showing Yesterday's Price |
| 17 | [`17-clock-drift/`](17-clock-drift/) | Clock Drift: Time Travel Bugs |
| 18 | [`18-deadlocks/`](18-deadlocks/) | Deadlocks: Two People Blocking the Doorway |
| 19 | [`19-poison-pill-messages/`](19-poison-pill-messages/) | Poison Pill Messages: The Jammed Conveyor Belt |
| 20 | [`20-silent-duplicate-events/`](20-silent-duplicate-events/) | Silent Duplicate Events: Sending the Same Email Twice |
| 21 | [`21-deep-pagination-offset/`](21-deep-pagination-offset/) | Deep Pagination Crawl: `OFFSET 100000` |
| 22 | [`22-unbounded-file-uploads/`](22-unbounded-file-uploads/) | Unbounded File Uploads: Filling the Disk |
| 23 | [`23-long-transactions/`](23-long-transactions/) | Long Transactions Holding the Mic |
| 24 | [`24-missing-fk-indexes/`](24-missing-fk-indexes/) | Missing Indexes on Foreign Keys |
| 25 | [`25-memory-leaks/`](25-memory-leaks/) | Memory Leaks: The Slow Death |
| 26 | [`26-hardcoded-timezones/`](26-hardcoded-timezones/) | Hardcoded Timezones: The "Tomorrow Is Yesterday" Bug |
| 27 | [`27-no-backpressure/`](27-no-backpressure/) | No Backpressure: The Flooded Sink |
| 28 | [`28-blind-deployments/`](28-blind-deployments/) | Blind Deployments: Breaking Everything at Once |
| 29 | [`29-stale-read-replicas/`](29-stale-read-replicas/) | Stale Read Replicas: I Just Saved It, Where Is It? |
| 30 | [`30-no-timeouts/`](30-no-timeouts/) | No Timeouts: Waiting Forever |

## Shared Tooling

- [`shared/`](shared/) — Fake data generators and stress-test scripts.
