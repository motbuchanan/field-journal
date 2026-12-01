# Field Journal: Bird Tracker

A free, offline birding life list with collector cards. Installs to your
phone, works with no signal, and keeps every sighting on your own device.

No account. No cloud. No tracking. No ads.

**Live:** https://motbuchanan.github.io/field-journal/

---

## What it does

- Pick your region and get a checklist of the birds that actually occur there
- **Field Notes:** mark a species seen and write notes on it
- **Cards:** every bird is a card. Photograph it to fill the card: one photo
  when male and female look alike, two when they don't. Rarer birds are worth
  more points.
- **Targets:** star the birds you're chasing so they sit at the top
- Add any species yourself: vagrants, birds outside the region, anything
- Export your whole list (notes, targets and photo thumbnails) to one file,
  and restore it on another phone
- Everything saves on-device. Close the browser, it's still there.

The app starts empty. Nothing is pre-marked.

## Regions

Each pack is a separate JSON file that loads at runtime. Sightings are stored
under the species *name*, in their own bucket, so switching regions or a new
pack landing never touches your list.

| Pack | Species | Source |
|---|---|---|
| Ohio | 269 | eBird checklists, 2015 to 2026 |
| Start From Scratch | 0 | none |

Seven more Lower 48 regions are in progress (see `packs.json`). See
[CONTRIBUTING.md](CONTRIBUTING.md) to build one yourself.

---

## Where the data comes from

The species list and the common / uncommon / rare status for each pack are
generated from **eBird bar chart data**: how often real birders report each
species on real checklists in that region.

This matters. An earlier build of these packs was written from memory and it
was wrong: it listed Common Raven for the Midwest, where the species does not
occur. That's exactly the error a birder spots on sight. The data-driven
pipeline drops the raven automatically, because eBird's Ohio frequency for it
is effectively zero.

For the same reason, body measurements (length, weight, wingspan, lifespan)
are **not** in these packs. They could not be verified at scale, so they were
left out rather than published unverified. Descriptions of plumage, diet,
habitat and behavior are qualitative and hand-written.

If you spot an error, open an issue. Birders will find things I didn't.

eBird makes its data free for non-commercial use, with credit to eBird and
the Cornell Lab of Ornithology. Field Journal is free with no ads, so it
uses the data on those terms. Anyone building a paid version from these
packs needs permission from eBird first.

---

## Install it on your phone

Open the live link in Chrome or Safari, then "Add to Home Screen." It runs
fullscreen and works offline from then on. Tap the version badge in the
corner to check for an update.

## Run it yourself

It's a static site, with no build step and no dependencies.

    git clone https://github.com/motbuchanan/field-journal
    cd field-journal
    python3 -m http.server 8000
    # open http://localhost:8000

**Note:** packs load over `fetch()`, which browsers block on `file://` URLs.
Opening `index.html` straight from your file manager shows the
"Start From Scratch" option and a manual pack loader, but not the region
picker. Serve it over HTTP (as above, or via GitHub Pages) for the full app.

---

## Repo layout

    index.html                  the whole app: HTML, CSS and JS in one file
    sw.js                       service worker (VERSION must match index.html)
    manifest.json               PWA manifest
    icon-*.png, apple-touch-icon.png   app icons
    fonts.css + *.woff2         the app's fonts, served locally

    packs.json                  the pack list the app reads at startup
    pack-ohio.json              269 species, from eBird
    pack-blank.json             empty starter
    species-fieldmarks.json     male/female field marks + one-or-two-photo rule, with sources

    build-pack-from-ebird.py    generates a pack from eBird data
    regions.md                  eBird region codes per pack
    ebird-download-checklist.md one link per state, dates set, for building packs
    species-*.py                hand-written species accounts
    ROADMAP.md                  where the project stands and what's next

Everything sits at the repo root, with no subfolders. That's deliberate:
GitHub's web uploader can't take a folder from a phone, only files.

## Contributing a region pack

See [CONTRIBUTING.md](CONTRIBUTING.md). Short version: download an eBird bar
chart for your states, run one script, open a PR.

## License

MIT. Take it, fork it, ship your own.

Bird data derives from [eBird](https://ebird.org), Cornell Lab of Ornithology.
If this tool is useful to you, go contribute checklists. That's what makes
the packs possible.

Fonts (Caveat, IM Fell English, Cutive Mono under the SIL Open Font License;
Special Elite under Apache 2.0) are served from this repo, so the app makes
no calls to outside servers.
