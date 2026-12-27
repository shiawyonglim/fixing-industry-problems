# 27 — No Backpressure: The Flooded Sink

**Problem:** Producers shove jobs into a queue at 5,000/sec while workers can only chew through 500/sec, until RAM fills up and the broker falls over.

