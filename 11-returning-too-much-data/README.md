# 11 — Returning Way Too Much Data

**Problem:** An endpoint runs SELECT * with no limit and tries to shove millions of rows into RAM until one big customer crashes the server.

