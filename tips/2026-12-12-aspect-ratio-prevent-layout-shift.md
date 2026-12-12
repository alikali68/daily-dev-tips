# Reserve Space with aspect-ratio to Kill Layout Shift

When an image, video, or embed loads late, everything below it jumps — and users tap the wrong button. The fix is to reserve the space before the asset arrives: give media an explicit `aspect-ratio` in CSS, or set `width` and `height` attributes so the browser can compute the ratio itself. Pair it with `object-fit: cover` so the image fills the reserved box without distortion. This one habit removes most Cumulative Layout Shift (CLS) from image-heavy pages.

```css
.card img {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
```

**Why it matters:** A stable layout feels fast and trustworthy — and CLS is a Core Web Vitals ranking signal, so reserving space helps both users and SEO.

#CSS #Frontend #WebDevelopment #UX #Performance
