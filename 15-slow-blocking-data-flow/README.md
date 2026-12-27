# 15 — Slow Data Flow: Waiting on Stuff That Doesn't Need to Block

**Problem:** Users stare at a loading spinner for 8 seconds because your checkout endpoint refuses to respond until it finishes generating a PDF and sending an email.

