# Optimistic Locking: Stop Lost Updates Without Locking Rows

When two users edit the same record at the same time, the last save silently overwrites the first — a classic lost update. Optimistic locking prevents this without holding database locks: every row carries a version number, and an update only succeeds if the version you read is still current.

```sql
UPDATE products
SET price = 19.99, version = version + 1
WHERE id = 42 AND version = 3;
-- If 0 rows affected, someone else changed it first: re-read and retry.
```

Most ORMs support this natively (e.g. a `@Version` field in JPA, a `version` column in Prisma or Django), and the retry logic belongs in your service layer, not in the UI. The pattern shines for low-contention data — profiles, settings, carts — where conflicts are rare but costly when they happen. For high-contention counters, prefer atomic increments or a queue instead.

**Why it matters:** A silent overwrite is a data-loss bug your users discover weeks later — a version check turns it into a visible, recoverable conflict.

#Backend #Databases #WebDev #Concurrency #SoftwareEngineering
