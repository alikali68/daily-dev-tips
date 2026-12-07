# Circuit Breaker: Stop Calling a Service That's Already Down

When a downstream service starts failing, the worst thing your code can do is keep calling it. Every retry adds load to a service that is already struggling, burns your own threads and timeouts, and turns one outage into a cascade that takes your whole system down with it.

A circuit breaker watches for failures and, after a threshold (say, 5 failures in 10 seconds), "trips" — it stops making calls entirely and fails fast instead, returning a fallback or a clear error immediately. After a cooldown period it lets one probe request through (half-open state); if that succeeds, the circuit closes and traffic resumes, and if it fails, it trips again.

```js
// Pseudocode: a minimal circuit breaker
let failures = 0, state = "closed", openedAt = 0;

async function callService(fn) {
  if (state === "open") {
    if (Date.now() - openedAt < 30_000) throw new Error("Circuit open — failing fast");
    state = "half-open";
  }
  try {
    const result = await fn();
    failures = 0; state = "closed";
    return result;
  } catch (err) {
    if (++failures >= 5) { state = "open"; openedAt = Date.now(); }
    throw err;
  }
}
```

Pair the breaker with a sensible fallback — cached data, a degraded response, or a clear message — so users get something useful instead of a hanging request. And always log and alert when the circuit trips: a breaker that opens silently hides the real problem.

**Why it matters:** A circuit breaker turns a dependency's outage into a controlled, fast failure instead of a slow cascade — your service stays responsive, the failing service gets room to recover, and you find out about it from an alert, not from your users.

#Backend #WebDev #SoftwareEngineering #Resilience #SystemDesign
