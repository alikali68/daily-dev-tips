# Tame Specificity with CSS Cascade Layers

CSS cascade layers (`@layer`) let you declare the priority order of your styles up front, instead of fighting specificity battles selector by selector. Define your layers once — for example `@layer reset, base, components, utilities;` — and styles in a later layer always beat styles in an earlier one, no matter how specific the earlier selector is. That means a simple `.btn` rule in the `components` layer cleanly overrides a heavy `#app .card .btn` rule sitting in `base`, without `!important` or selector arms races.

```css
@layer reset, base, components, utilities;

@layer base {
  .btn { padding: 0.5rem 1rem; background: gray; }
}

@layer components {
  .btn { background: #0066cc; } /* wins, despite equal specificity */
}
```

Keep third-party and framework styles in their own early layer so your own code always wins by default, and reserve the last layer for true overrides. Layers also make large codebases easier to reason about: anyone reading the layer list at the top of the file knows exactly which styles take precedence.

**Why it matters:** Cascade layers replace fragile specificity hacks with an explicit, readable priority system — fewer overrides, fewer bugs, and stylesheets that stay maintainable as they grow.

#CSS #WebDev #Frontend #WebDevelopment
