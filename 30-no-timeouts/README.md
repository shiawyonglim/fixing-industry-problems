# 30 — No Timeouts: Waiting Forever

**Problem:** Your app calls a hung service with no timeout set, tying up a worker thread permanently until every thread is stuck waiting on nothing.

