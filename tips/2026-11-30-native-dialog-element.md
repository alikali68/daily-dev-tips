# Use the Native `<dialog>` Element Instead of Hand-Rolled Modals

Most modal implementations are hand-rolled divs with a pile of JavaScript: focus trapping, Escape handling, scroll locking, backdrop clicks, and ARIA roles — and most of them get at least one of those wrong. The native `<dialog>` element gives you all of it for free. `showModal()` opens it as a top-layer element with a built-in backdrop, focus is trapped inside automatically, and Escape closes it by default.

```html
<dialog id="confirm">
  <h2>Delete this project?</h2>
  <p>This can't be undone.</p>
  <button id="cancel">Cancel</button>
  <button id="confirm-btn">Delete</button>
</dialog>

<script>
  const dialog = document.getElementById('confirm');
  dialog.showModal();
  document.getElementById('cancel').addEventListener('click', () => dialog.close());
</script>
```

Style the backdrop with `::backdrop`, and listen for the `close` event to know how the dialog was dismissed. For non-modal popups that shouldn't block the page, use `show()` instead of `showModal()`.

**Why it matters:** Accessible, keyboard-friendly modals with zero dependencies — less code to maintain, and users on keyboards and screen readers get a correct experience by default.

#HTML #WebDev #Frontend #Accessibility #JavaScript
