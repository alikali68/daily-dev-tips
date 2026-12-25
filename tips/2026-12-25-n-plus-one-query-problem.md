# Fix the N+1 Query Problem

One query to fetch a list, then one extra query per row to fetch its relations — that is the N+1 problem, and it turns a fast endpoint into hundreds of round trips as data grows. It usually hides inside an innocent-looking loop or an ORM's lazy loading, so the code reads cleanly while the database does the suffering. The fix is to fetch the related data in the same pass: eager-load the relation, join it, or batch the IDs into a single `IN (...)` query. Log your query count per request in development, and treat a count that grows with the result size as a bug, not a coincidence.

```js
// Slow: 1 query for orders + 1 per order for its customer
for (const order of orders) {
  order.customer = await db.customers.findById(order.customerId);
}

// Fast: one batched query for all customers
const ids = [...new Set(orders.map((o) => o.customerId))];
const customers = await db.customers.findByIds(ids); // WHERE id IN (...)
const byId = new Map(customers.map((c) => [c.id, c]));
orders.forEach((o) => (o.customer = byId.get(o.customerId)));
```

**Why it matters:** N+1 queries scale with your data, so the endpoint that felt instant in testing becomes the slowest one in production.

#Backend #Databases #WebDev #Performance #Programming
