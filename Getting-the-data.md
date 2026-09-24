## From the site, for a filtered set

Every export acts on **the set currently showing**, not on the whole corpus. The icons
sit above the Table:

| Icon | What it does |
|---|---|
| Link | Copies the current URL — filters and view are encoded in it, so it is a shareable, reproducible query |
| Quotation mark | Copies a citation for the current view, including its URL and the date of access |
| CSV | One row per cargo, with the lading's fields repeated, and a `uri` column carrying the persistent identifier of each lading and cargo |
| JSON | The filtered ladings; **right-click** to include the annotation layer |
| PDF | Print-ready, colours preserved, hiding cargos irrelevant to an active Commodities or People filter |

The citation the quotation-mark button copies carries the authors, title and concept
DOI, names Jenks as the source of the transcripts, and appends the view you were
looking at with the date you saw it. It is a starting point to adapt to your
publisher's style, not a finished reference in any particular one — see [How to cite](How-to-cite).

## Whole-corpus files, from the repository

These are in the repository under `docs/data/`:

| File | What it holds |
|---|---|
| `ladings/<volume>.json.gz` | 46 files, one per account book: the ladings, their cargos, and every annotation |
| `records/<volume>.json.gz` | The structured cargo records (commodity, quantity, measure, qualifiers, concept) |
| `glossary_data.json` | The commodity glossary: concepts, spelling forms, qualifiers, identifiers, groupings |
| `geo/*.geojson` | The corpus gazetteer and the other map layers |
| `enrolled/` | The enrolled-accounts totals used by the Chart |
| `customs_officials.json` | The officers who kept the accounts |

Nothing here needs a login, but please cite the release you used rather than "the
GitHub repository", because these files change as curation proceeds.

## Linked Data: one URI per record

Every lading, cargo and commodity concept has a persistent identifier under
`https://w3id.org/mlca/`, which redirects to the site. Ask for HTML and you get a
human-readable page; ask for JSON-LD and you get the record.

```
https://w3id.org/mlca/2-4-A-0086          a lading
https://w3id.org/mlca/2-4-A-0086-0007     a cargo within it
https://w3id.org/mlca/glossary/orange     a commodity concept
https://w3id.org/mlca/context             the JSON-LD context
```

```bash
# the machine-readable record
curl -sL -H "Accept: application/ld+json" https://w3id.org/mlca/2-4-A-0086

# the same record as a web page
xdg-open https://w3id.org/mlca/2-4-A-0086
```

A lading identifier reads `volume-book-series-sequence`, with the volume in arabic
numerals even though volumes are conventionally cited in roman: `2-4-A-0086` is the
86th lading of series A in book 4 of Volume II. A cargo identifier adds a four-digit
position within its lading. These identifiers are meant to be quoted in footnotes:
they are the stable way to point at a single record.

*(Checked live on 22 September 2026: all four patterns above resolve and return
data.)*
