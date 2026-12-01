# Field Journal Roadmap

**Current:** v5.5 · Dec 1 2026 (public build), Ohio pack 2026-11-30

## Shipped
- v4.6: region packs loaded at runtime, Ohio pack (269 species from eBird),
  network-first service worker, 29 family silhouettes, back-button fix
- v5.0: Cards mode (photo slots, male/female rule, rarity points, targets,
  IndexedDB thumbnails, export carries photos)
- v5.1: six-page first-run guide, reopenable from the ? button
- v5.2: starts empty (the built-in sample list is gone; installs that got it
  see a one-time keep-or-clear choice), Clear targets button, `mono` field
  read from packs, hyphen-safe silhouette matching, tappable version badge
  that checks for updates, empty-state message on Cards, docs updated
- v5.3: Ohio pack finished: all 269 species have male/female field marks and
  a checked `mono` value (species-fieldmarks.json, sources cited); packs carry
  a `packVersion` and installed phones pick up a newer pack automatically
- v5.4: guide text on the photo rule matches how it works now
- v5.5: new app icon (teal journal, orange bird) for the home screen, browser tab and iPhone

## Locked decisions
- Local-first and offline. No account, no tracking.
- Flat repo, no subfolders.
- Sightings keyed by species name; storage keys `bft_v1_*`, photos in
  IndexedDB `fj-photos`.
- Species data comes from eBird (2015 to now), never from memory. A pack
  only claims accuracy for its own region.
- No body measurements in packs.

## Queue
1. Builder merges field marks, writes `mono`, and refuses to build a pack
   with gaps
2. Lower 48 region packs, one at a time: Midwest, Northeast, Southeast,
   Texas & Oklahoma, Southwest, California, Northwest
3. New silhouettes for roadrunner, kiskadee and frigatebird (southern packs)
4. Later: decide on Alaska, Hawaii, Canada and Mexico
