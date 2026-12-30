# Native Popover API: Menus and Tooltips Without a Library

Most menus, tooltips, and small overlays no longer need a JavaScript library or a pile of z-index fixes. Adding the `popover` attribute to an element and pointing a button at it with `popovertarget` gives you top-layer rendering, light-dismiss on outside click, and Esc-to-close handling built into the browser. Style it with the `:popover-open` pseudo-class and animate entry with `@starting-style` for a smooth fade or slide. Keep JavaScript only for the cases that truly need custom positioning or complex state.

```html
<button popovertarget="menu">Open menu</button>

<div id="menu" popover>
  <a href="/profile">Profile</a>
  <a href="/settings">Settings</a>
</div>

<style>
  #menu:popover-open {
    opacity: 1;
    translate: 0 0;
  }
  #menu {
    opacity: 0;
    translate: 0 -4px;
    transition: opacity .18s ease, translate .18s ease;
  }
  @starting-style {
    #menu:popover-open {
      opacity: 0;
      translate: 0 -4px;
    }
  }
</style>
```

**Why it matters:** You ship less JavaScript, avoid z-index wars, and get accessible dismiss behavior for free.

#WebDev #Frontend #HTML #CSS #JavaScript
