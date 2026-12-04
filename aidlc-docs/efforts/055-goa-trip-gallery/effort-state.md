# Effort 055 — Goa trip gallery photos

| Field | Value |
|-------|-------|
| Ref | 055-goa-trip-gallery |
| Status | complete |
| Depth | minimal |
| Opened | 2026-12-04 |
| Closed | 2026-12-04 |
| Baseline | `main` @ `c4ce568` (effort 054, PR #73, merged) |
| ADRs | none — drop-zone photos only, no architectural or IA change |
| Commits | branch `content/goa-trip-gallery` |
| Reconstructed | no — recorded live |

## Intent

Owner asked to add five Goa trip photos to the gallery, open a pull request titled
"adding some of the goa trip images", and merge it into `main`.

## Stages

| Stage | Outcome |
|-------|---------|
| Planning | Confirmed `scripts/build-images.mjs` sorts `gallery/` by filename before numbering, and that `threads.cards[].image` in `site.ts` still points at `gallery:5` and `gallery:1`. Names starting with `goa-` sort after every existing `WhatsApp Image …` file, so indexes 1–15 stay put and the new photos become 16–20. |
| Build | Copied the five source photos into `gallery/` and ran `npm run images` (`15 → 20` gallery entries, `10` encoded: full + thumb for each new file). |
| Verify | Recorded below after typecheck, build, and a browser check of `/gallery`. |

## Units of work

- [x] **Drop-zone.** Five files in `gallery/`, named so they append:
  `goa-2026-12-04-01-sunset-rocks.jpg`, `goa-2026-12-04-02-shore-dusk.png`,
  `goa-2026-12-04-03-fort-wall.jpg`, `goa-2026-12-04-04-palm-beach.jpg`,
  `goa-2026-12-04-05-river-bridge.jpg`.
- [x] **Manifest.** `npm run images` rewrote `src/data/images.json`. Entries 01–15 are unchanged
  (`gallery:1` and `gallery:5` on the home card stack still resolve to the same two photos).
  New entries are `16.webp`–`20.webp` plus `-s` thumbs. `Gallery.tsx` already maps any length,
  so no component change.

## Verification

| Check | Result |
|---|---|
| `npm run images` | `images: 20 gallery, 27 projects, 10 encoded` |
| `npm run typecheck` | clean |
| `npm run build` | succeeds, 36 pages, `/gallery` present. `prebuild` then reported `images: 20 gallery, 27 projects, 0 encoded` and `process-stats: 54 efforts (001–055)` |
| Built HTML | `out/gallery.html` contains thumbs `01-s` through `20-s`. `out/index.html` still preloads `/img/gallery/05.webp` and `/img/gallery/01.webp`, and does not reference `16.webp` |
| Browser | Served `out/` on port 3300. `/gallery` shows the existing grid, then the five new photos (sunset on the rocks, shore at dusk, fort wall, palm beach, river bridge). Lightbox on photograph 20 opens the river photo and reads `20 / 20` |

## Notes

- Alt text stays the existing `Photograph N` pattern. No captions were added.
- `public/img/` is gitignored; only the drop-zone files and the generated manifest are committed.
