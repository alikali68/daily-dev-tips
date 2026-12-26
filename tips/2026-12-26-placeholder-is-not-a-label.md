# A Placeholder Is Not a Label

A placeholder disappears the moment someone starts typing, taking the only instruction for that field with it. That forces people to delete their input just to re-read what was asked, and screen readers handle placeholders inconsistently, so some users never hear the instruction at all. Keep a persistent, visible label above every field, and reserve the placeholder for a short example of the expected format, like `name@example.com`. If space is tight, a small floating label that stays visible after typing beats a placeholder-only field every time.

```html
<label for="email">Email address</label>
<input id="email" type="email" placeholder="name@example.com" autocomplete="email">
```

**Why it matters:** Persistent labels cut form errors and abandonment, and they keep the form usable for keyboard, screen-reader, and low-vision users alike.

#UXDesign #UIUX #WebDesign #Accessibility #Forms
