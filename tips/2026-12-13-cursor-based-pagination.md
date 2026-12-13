# Use Cursor-Based Pagination for Large, Changing Datasets

Offset pagination (`LIMIT 20 OFFSET 10000`) forces the database to scan and discard every skipped row, so deep pages get slower as your table grows. It also drifts on live data: if a row is inserted while a user pages through results, items can repeat or disappear between pages. Cursor-based pagination fixes both problems by anchoring each page to the last item the client saw, usually an indexed, unique, monotonically ordered column like `id` or `(created_at, id)`. The query then seeks directly to that point instead of counting from the start.

```sql
-- First page
SELECT * FROM posts ORDER BY id DESC LIMIT 20;

-- Next page: pass the last id from the previous page as the cursor
SELECT * FROM posts
WHERE id < :last_seen_id
ORDER BY id DESC
LIMIT 20;
```

Return the last item's cursor in your API response (for example, `next_cursor`) and accept it as a query parameter on the following request. If you sort by a non-unique column such as `created_at`, include `id` as a tie-breaker in both the `ORDER BY` and the `WHERE` clause so no rows are skipped at page boundaries.

**Why it matters:** Cursor pagination keeps every page equally fast and consistent, no matter how large or active your dataset becomes.

#Backend #WebDev #APIDesign #Database #Performance
