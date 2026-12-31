# Use EXPLAIN ANALYZE Before Adding an Index

A slow query is not automatically a missing-index problem, and guessing can add write overhead without fixing the real bottleneck. Run `EXPLAIN (ANALYZE, BUFFERS)` on a realistic copy of the query and read the actual time, row estimates versus actual rows, and where rows are being filtered or sorted. If a sequential scan is scanning millions of rows to return a handful, a composite index matching the `WHERE` and `ORDER BY` columns is usually the right shape. Add it, run the same plan again, and keep the index only if the measured time and buffer reads actually improve. Remember that `ANALYZE` really executes the statement, so wrap write queries in a transaction you roll back.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, created_at, total
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 20;

-- If the plan shows a costly scan + sort, this shape fits the query:
CREATE INDEX idx_orders_customer_created
  ON orders (customer_id, created_at DESC);
```

**Why it matters:** Measured plans turn index choices from superstition into evidence, so you speed up reads without quietly taxing every write.

#Backend #PostgreSQL #Database #WebDevelopment #Performance
