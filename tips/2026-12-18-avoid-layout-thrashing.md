# Avoid Layout Thrashing: Batch DOM Reads and Writes

Reading a layout property such as `offsetHeight` or `getBoundingClientRect()` right after changing styles forces the browser to recalculate layout synchronously, and alternating reads and writes in a loop can trigger that expensive reflow dozens of times in a single frame. The fix is simple: collect every measurement first, then apply every style change, so the browser does one layout pass instead of many. This matters most in list rendering, resize handlers, and animation loops, where thrashing shows up as jank long before your JavaScript itself looks slow.

```js
// Slow: read-write-read-write forces repeated reflows
items.forEach(el => {
  el.style.height = el.offsetHeight + 10 + 'px';
});

// Fast: read everything, then write everything
const heights = items.map(el => el.offsetHeight);
items.forEach((el, i) => {
  el.style.height = heights[i] + 10 + 'px';
});
```

**Why it matters:** Batching reads before writes keeps animations and scrolling smooth without any extra libraries or complexity.

#JavaScript #WebPerformance #Frontend #WebDev #CleanCode
