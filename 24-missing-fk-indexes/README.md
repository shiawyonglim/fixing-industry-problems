# 24 — Missing Indexes on Foreign Keys

**Problem:** Deleting one parent row makes the database scan millions of child rows one by one just to make sure nothing breaks.

