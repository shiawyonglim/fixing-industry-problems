# 03 — Messy Database

**Problem:** Everything is jammed into one giant denormalized table—slow queries, duplicate data, and painful updates.

## What You'll Test
- Full table scans and update anomalies on a single god-table
- Refactoring into normalized tables with foreign keys and targeted indexes

## Typical Fix
- Split entities into proper tables with clear relationships
- Add indexes that match actual `WHERE` / `JOIN` / `ORDER BY` patterns
