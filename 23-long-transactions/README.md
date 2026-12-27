# 23 — Long Transactions Holding the Mic

**Problem:** Your code opens a database transaction, makes a slow HTTP call to a third-party API inside it, and keeps database locks hostage while waiting on the internet.

