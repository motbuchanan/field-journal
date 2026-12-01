# Adding a region pack

You do not need to know how to code. You need an eBird account and about
ten minutes.

## 1. Download the data

For each state in your region:

1. Log in to eBird.
2. Go to `https://ebird.org/barchart?r=US-OH` (swap `US-OH` for your state).
3. Click **Change Date**. Set **Entire Year**, and years **2015 to now**.

   Don't use 1900. Bird ranges have shifted: cardinals moved north, ravens
   returned to the Northeast, collared-doves arrived in the 90s. A century-wide
   window blends today's distribution with a century of obsolete ones.

4. Scroll to the very bottom. Click **Download Histogram Data**.
5. It saves as a `.txt` file. Leave it alone. Don't open it in Excel, don't
   rename it. The script reads it as-is.

State codes for each region are in [regions.md](regions.md).

## 2. Build the pack

    python3 build-pack-from-ebird.py \
        --input ~/Downloads/ebird_US-OH_*.txt \
        --id ohio \
        --name "Ohio" \
        --subtitle "269 species from eBird checklists" \
        --min-freq 0.005 \
        --out pack-ohio.json

Multiple states in one region? Pass them all:

    python3 build-pack-from-ebird.py \
        --input ~/Downloads/ebird_US-OH*.txt ~/Downloads/ebird_US-MI*.txt \
        --id midwest --name "Midwest" --out pack-midwest.json

Run it with `--report` first. It lists every species that still needs an
entry in `species-fieldmarks.json` (most common first) and any name that
looks like a renamed bird, such as "House Wren" next to "Northern House
Wren". A sighting saved under one name won't carry over to the other, so
settle renames before a pack ships. The real build stops with exit code 2
until every species has field marks. It stamps `packVersion` with today's
date; pass `--pack-version` to set it.

`regions.md` lists the eBird codes for each pack, and
`ebird-download-checklist.md` has a link per state with the dates set.

Each state is weighted by how many checklists it contributes. A species on
30% of Kansas lists but absent from heavily-birded Ohio comes out *uncommon*
region-wide, not common. That's correct.

## 3. Register it

Add an entry to `packs.json`:

    {
      "id": "ohio",
      "name": "Ohio",
      "subtitle": "269 species from eBird checklists",
      "speciesCount": 269,
      "file": "pack-ohio.json",
      "status": "available"
    }

## 4. Bump the version

These **must match**, or installed phones never see the update:

- `<meta name="build">`, `const VERSION`, `BUILD_DATE` and the badge text in `index.html`
- `const VERSION` in `sw.js`

Tapping the version badge in the app checks for a newer build and loads it.

## The mono field

Each species can carry `"mono": true` (male and female look alike, so one
photo completes its card) or `"mono": false` (two photos, male and female).
Check it against a real field guide. When a species has no `mono` value the
app falls back to reading the female plumage text, and with no text at all it
asks for two photos.

## species-fieldmarks.json

One entry per species, shared by every pack:

    { "name": "Snowy Owl", "mono": false,
      "male": "Big white owl with yellow eyes...",
      "female": "Much more heavily barred...",
      "source": "https://en.wikipedia.org/wiki/Snowy_owl",
      "note": "optional: why a call was made" }

`male` and `female` are short field marks written in our own words. `mono`
follows one rule: false only when an ordinary birder can reliably tell the
adult sexes apart in a photo. Size-only or very subtle differences count as
alike. Every Ohio species has an entry; a new region adds entries for its
new species, and the pack builder will refuse to build a pack with gaps.

Packs carry a `packVersion` (a date). Bump it when a pack changes so
installed phones swap in the new copy.

## 5. Open a PR

---

## How status is decided

eBird frequency is the share of complete checklists reporting the species.
Peak weekly value maps to:

| Frequency | Status |
|---|---|
| ≥ 20% | common |
| ≥ 2%  | uncommon |
| < 2%  | rare |

`--min-freq` (default 0.005, i.e. 1 checklist in 200) drops true vagrants so
a pack doesn't fill up with birds nobody will see.

## Writing species accounts

`species-*.py` holds the hand-written accounts: plumage, diet,
habitat, behavior. A species with no account still ships; it just gets a
name, a status and a frequency. Adding one is a single `S(...)` call.

**Do not add measurements.** Length, weight, wingspan and lifespan were
deliberately removed from this project because they could not be verified at
scale. If you want them back, bring a citable source.
