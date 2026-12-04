# Requirements delta — Effort 055

## Added

- **Five gallery photographs** from a Goa trip, in the `gallery/` drop-zone. The image
  pipeline publishes them as `/img/gallery/16.webp` through `/img/gallery/20.webp`
  (and matching `-s` thumbs). `/gallery` already renders whatever `images.gallery` contains.

## Not changed

- **No route, component, or copy change.** `Gallery.tsx` and the home card stack are untouched.
- **Gallery indexes 1–15 are unchanged.** The new filenames sort after the existing
  `WhatsApp Image …` files, so `gallery:1` and `gallery:5` in `src/content/site.ts` still
  point at the same two photos.
- **No ADR.** This is the same drop-zone path effort 022 used.
