# 18 — Deadlocks: Two People Blocking the Doorway

**Problem:** Request A locks Row 1 and waits for Row 2, while Request B locks Row 2 and waits for Row 1. Both freeze forever until the DB kills one.

