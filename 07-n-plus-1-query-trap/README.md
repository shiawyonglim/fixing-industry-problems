# 07 — The N+1 Query Trap: Death by a thousand tiny questions

**Problem:** You ask the DB for 100 orders, then inside a loop ask it 100 separate times for each customer's name. Instant with 5 orders, agonizing with 1,000.

