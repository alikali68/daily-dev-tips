# Liveness Is Not Readiness: Health Checks That Actually Help

A single `/health` endpoint that always returns `200 OK` tells your load balancer almost nothing. Split it into two checks: **liveness** (is the process running and not deadlocked?) and **readiness** (can it actually serve traffic — database reachable, cache warm, migrations applied?). If liveness fails, the orchestrator should restart the instance; if readiness fails, it should simply stop routing new requests to it while it recovers. Mixing the two causes restart loops during a database outage, turning a partial failure into a total one.

```js
app.get('/health/live', (req, res) => res.sendStatus(200));

app.get('/health/ready', async (req, res) => {
  try {
    await db.query('SELECT 1');
    res.sendStatus(200);
  } catch {
    res.sendStatus(503);
  }
});
```

Keep readiness checks cheap and time-boxed — a slow health check under load can mark healthy instances as down and cascade the outage.

**Why it matters:** Correct health checks turn deploys and dependency outages into graceful degradation instead of user-facing downtime.

#Backend #WebDevelopment #DevOps #APIDesign #SoftwareEngineering
