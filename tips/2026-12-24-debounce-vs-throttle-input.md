# Debounce vs. Throttle: Stop Flooding Your Handlers

Typing in a search box can fire dozens of events per second, and wiring each one straight to a network request wastes bandwidth and races responses out of order. Debounce waits until input pauses, so only the final value triggers work — perfect for search-as-you-type and autosave. Throttle instead caps how often a handler runs, which suits scroll and resize listeners that need steady updates without firing hundreds of times. Choosing the wrong one feels broken: debounced scroll feels laggy, throttled search still sends stale queries.

```js
const debounce = (fn, ms) => {
  let t;
  return (...args) => {
    clearTimeout(t);
    t = setTimeout(() => fn(...args), ms);
  };
};

input.addEventListener('input', debounce(search, 300));
```

**Why it matters:** Matching the timing strategy to the event keeps interfaces responsive while cutting needless requests and re-renders.

#JavaScript #Frontend #WebDev #Performance
