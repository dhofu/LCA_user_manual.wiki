# London Customs Accounts, 1380–1560

Welcome to the project wiki. This is the **practical companion** to the published
edition: how to read what the data says, what it does *not* say, how to get hold of
it, how to cite it, and how to tell us when something is wrong.

It deliberately does not repeat the
[documentation site](https://ihr-digital.github.io/london-customs-accounts-1380-1560/documentation/),
which explains how to use the Table, Chart and Map and how the dataset is made.
Start there for *how the tools work*; start here for *what the data means and what
you may do with it*.

| Where | What is there |
|---|---|
| [The site](https://ihr-digital.github.io/london-customs-accounts-1380-1560/) | The edition: Table, Chart, Map, glossary, name clusters, customs officials |
| [The documentation](https://ihr-digital.github.io/london-customs-accounts-1380-1560/documentation/) | How to use each view; how the dataset was built |
| [The repository](https://github.com/ihr-digital/london-customs-accounts-1380-1560) | Data files, site code, licences, citation metadata |
| [`https://w3id.org/mlca/`](https://w3id.org/mlca/) | Persistent identifiers for every lading, cargo and commodity concept |

---

## 1. What this is an edition *of*

The data is derived from **Stuart Jenks's transcriptions** of the particular customs
accounts of the port of London, published by the Hansischer Geschichtsverein. It is
not a transcription of the manuscripts made by this project, and it is not a
substitute for consulting them.

Two consequences follow, and they matter for how you cite and how far you push an
argument:

- Where the data is wrong about a word, the error may lie in our parsing of the
  transcript **or** in the transcript itself. The project corrects its own parsing;
  it does not silently emend Jenks.
- The archival originals are at The National Archives. The account books are listed,
  with their archival references, under **Particular Customs Accounts** in the site's
  *More* menu, and each of the 46 source files links to the corresponding published
  PDF at the Hansischer Geschichtsverein.

## 2. What is in the corpus, and what is not

Measured from the published data on 22 September 2026 (see
[§9, Where these figures come from](#9-where-these-figures-come-from)):

| | |
|---|---|
| Ladings | **33,548** |
| Cargos (individual consignments within ladings) | **212,196** |
| Source account-book files | **46** |
| Volumes represented | **I–IV** |
| Date span of dated ladings | **1380–1557** |
| Ladings carrying no date at all | **90** |
| Commodity concepts in the glossary | **2,452** |
| Spelling forms recorded across those concepts | **19,414** |
| Person groups in the name index | **111,964**, over **248,475** name mentions |

Coverage by volume:

| Volume | Files | Ladings | Dated range |
|---|---|---|---|
| I | 3 | 2,344 | 1380–1398 |
| II | 12 | 5,460 | 1400–1461 |
| III | 6 | 3,467 | 1461–1485 |
| IV | 25 | 22,277 | 1487–1557 |

**This is not a continuous series.** The London particular accounts survive
unevenly. Two-thirds of the ladings here (22,277 of 33,548) come from Volume IV
alone; of the 178 years between 1380 and 1557, **133 have at least one lading and 45
have none**, and the longest unbroken silence runs from 1413 to 1419. Nor is a year
with ladings necessarily a full year. Any count of ships, merchants or goods per year is a
count of *what survives and has been transcribed*, never of what passed through the
port. The Chart view exists precisely to let you set a filtered set against the
crown's enrolled annual totals and see how small a share it is.

## 3. What the data claims — and what it does not

This section is the one we would most like people to read before citing anything.

### A place named with goods is not evidence of where they came from

"Holland cloth", *fili Colonie*, *vini Vasconie* — the place is part of how the goods
were **named**, not a statement of manufacture or origin. Holland cloth need not come
from Holland; "Vitré" canvas is a cloth type, not a consignment from Vitré. The site
is careful about this: the Map's *Commodity provenance* layer and its popups say
**"goods named with this place"**, never "came from", and the annotation's own default
answer to the origin question is *undecided*.

Three further distinctions the data keeps apart, and that are easy to collapse by
accident:

- **Goods places** (a place on a commodity or its qualifier) are separate from
  **merchants' places of origin** (*mercatore Colonie*), which are recorded on the
  person, not the goods, and are not shown on that map layer at all.
- A place is treated as **evidenced on the map** only when a *lading heading* names
  it. A place mentioned only inside a cargo description does not put a marker on
  the map.
- The word *provenance* is used in the tools in more than one sense — a concept's
  geographic identifier, a "provenance qualifier" on a cargo, and the map layer. See
  [§5, the project's vocabulary](#5-the-projects-own-vocabulary).

### A shared person identifier is a hypothesis, not a finding

Every merchant and shipmaster name in the data carries a person identifier, which the
site uses to gather that person's mentions together. Those groups are formed
**automatically** — by
exact forename, surname and status, split where mentions are more than fifty years
apart. No human has reviewed and merged names across different spellings.

What that means in practice:

- **68.2%** of the 111,964 person groups contain exactly one mention. A "person" in
  this data is very often a single attestation, not a reconstructed career.
- Two spellings of the same man will normally sit in two different groups. The
  **Name Clusters** page exists so you can see which forms the project judges
  similar, and judge for yourself whether a person filter is catching everything.
- Conversely, one group may hold two men who shared a name in the same period.
- **92.8%** of the 506,120 personal-name annotations resolve to a person group; the
  rest are not clickable, and an unclickable name is an honest "we could not resolve
  this", not an error to work around.

Treat a person identifier as a convenient handle on a set of mentions. Do not treat
it as the project asserting an identity.

### Commodity identifications are curatorial, and still moving

The glossary maps the words in the accounts onto commodity concepts, most of them
aligned to the Getty *Art & Architecture Thesaurus* or Wikidata. That alignment is an
act of interpretation: some identifications are exact, some are deliberately recorded
as *close* or *broader* matches, some are flagged uncertain, and a standing
**Unidentified** grouping holds the concepts nobody has yet been able to place.

- Of **316,272** commodity annotations in the corpus, **310,140** matched a glossary
  form exactly and **6,132** matched fuzzily. A fuzzy match is a suggestion that has
  not been individually confirmed.
- **96.4%** of cargos (204,652 of 212,196) carry at least one commodity annotation.
  The remainder carry none — usually text the parser could not claim.
- Words the annotator did not claim are simply left unhighlighted. Unhighlighted text
  is *unclaimed*, not *meaningless*.
- The glossary is described by its own curators as a working draft converging on the
  evidence. Spellings are missing, some qualifiers are still baked into forms, and
  some identifications are provisional.

If your argument depends on a particular commodity identification, check the concept's
own page, which records the identifiers, the match type and the reasoning.

### Quantities, measures and money

Cargo records break a consignment into rows: a commodity, its quantity, the measure it
was counted or weighed in, its qualifiers and its concept, inside a frame of merchant,
shipmaster and ship. There is one such record for each of the 212,196 cargos,
carrying **324,907** commodity rows in all.

**Values are read from the transcript and converted arithmetically where the text
allows; they carry no judgement about what the goods were worth.** A sum given in
pounds, shillings and pence may therefore also appear as a number of pence, but that is
arithmetic on what the clerk wrote, not an estimate of value, a conversion to any other
currency, or an adjustment for anything. Where the text does not state a figure, none
is supplied.

## 4. Getting the data

### From the site, for a filtered set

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
publisher's style, not a finished reference in any particular one — see §6.

### Whole-corpus files, from the repository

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

### Linked Data: one URI per record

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

## 5. The project's own vocabulary

Words used in a particular sense throughout the site and the data.

**Lading** — one consignment entered under one heading in the account: a ship, a
master, a date, and the goods entered beneath. One row of the Table. In the later
sixteenth-century accounts a single lading can legitimately span several ships,
because ship and master are named per cargo rather than in the heading.

**Cargo** — one merchant's entry within a lading: "De Thoma Braughing, indigena, pro
3095 pellibus lanutis in 8 fardellis…". The unit most analysis actually wants.

**Cargo record** — the structured reading of a cargo: a row per commodity with its
quantity, measure, qualifiers and concept, plus the merchant, master and ship around
it.

**Annotation** — a span of the original text tagged with what it is (a forename, a
commodity, a quantity, a unit, a sum of money…). Annotations sit *over* the
transcript; the transcript itself is unaltered.

**Concept** — an entry in the commodity glossary: one traded good or class of goods,
identified by a key such as `orange` or `woolfell`. Not a word — a thing that many
words in the accounts refer to.

**Form** — one spelling attested in the accounts for a concept (`orynges`, `orrengges`,
`pomis oringe`). The **headword** is the form chosen to stand for the concept.

**Qualifier** — a modifier that refines a commodity: colour, weave, size, quality,
treatment, or a place. "White" in "white cloth"; "Holland" in "Holland cloth".

**Grouping** — a coarse subject heading (*Textiles & cloth*, *Furs, skins & leather*)
derived automatically from a concept's Getty AAT ancestry. A concept can belong to
several. Groupings replaced the edition's original flat categories.

**Attested** — a concept is attested when at least one cargo in the annotated corpus
is actually tagged with it. Unattested concepts exist in the glossary as reference
entries; the tools can hide them.

**Provenance** — used in three distinct senses, and worth naming them apart: a
*concept's* geographic identifier in the glossary; a *provenance qualifier* on a cargo
(a place used to qualify goods); and the *Commodity provenance* map layer, which plots
the second of those. None of the three asserts where goods were made — see §3.

**Person identifier (pid)** — the handle attached to a personal name annotation,
pointing at an automatically formed group of same-name mentions. See §3.

**Status** — the fiscal standing recorded with a merchant: *indigena* (denizen),
*alienigena* (stranger), *hans*, and others. It is part of how person groups are
formed, so it is part of the identity, not a separate attribute.

**Hans** — a merchant trading under the privileges of the Hanse: a third standing
beside denizen and stranger, and recorded because it bore on what was owed. It is the
fourth commonest status in the corpus, on 9,121 cargos, with *Hanse* (84) and *Hansse*
(2) as further spellings.

> **Watch for this one.** *Hans* is also a common forename in these accounts, and both
> can appear in the same entry: "De **Hans** Swalynborugh, **Hans**, pro 4100 fungiis"
> is Hans Swalynborugh, a Hanse merchant. The first is his name and the second is his
> standing. Searching the transcript text for *Hans* finds both indiscriminately;
> filtering on status does not.

## 6. How to cite

Cite the **Zenodo record**, not the GitHub repository. The concept DOI always resolves
to the most recent version:

> Colson, J., Scheltjens, W., Benbow, E., Gadd, S., & Grove-Gordillo, M.
> *London Customs Accounts, 1380–1560: machine-readable data and research tools*
> [Data set]. Zenodo. <https://doi.org/10.5281/zenodo.22709785>

`CITATION.cff` in the repository carries the same metadata in machine-readable form,
and GitHub's **Cite this repository** button reads it.

**Two things to know before you cite:**

1. The current Zenodo version (`0.0.0-beta`) deliberately **contains no data files**.
   It exists to establish the identifier and the authorship record while rights
   clearance is completed. Cite it where you are referring to the project and its
   team; cite a later version where you are referring to data. If you used data
   downloaded from the site today, say so and give the date of access, because the
   data on the site moves ahead of the deposited releases.
2. Where you are pointing at a single record rather than the dataset, quote its
   persistent URI (`https://w3id.org/mlca/2-4-A-0086`) — and cite Jenks's edition for
   the transcript itself.

### Worked examples

These are **suggestions, not a house style** — adapt them to the conventions of wherever
you are publishing. What matters is that all three elements appear somewhere: the
dataset, the individual record if you are citing one, and Jenks's edition for the
transcript the data was made from.

**The dataset.**

> Colson, J., Scheltjens, W., Benbow, E., Gadd, S., & Grove-Gordillo, M. *London Customs
> Accounts, 1380–1560: machine-readable data and research tools* [Data set]. Zenodo.
> https://doi.org/10.5281/zenodo.22709785

**A single lading**, where the argument rests on one record. Give the persistent URI and
the date you saw it, because the site moves ahead of the deposited releases:

> Lading 2-4-A-0086, *London Customs Accounts, 1380–1560*.
> https://w3id.org/mlca/2-4-A-0086 (accessed 22 September 2026).

**A single cargo** within a lading, which is the level most arguments about commodities
actually work at:

> Cargo 2-4-A-0086-0007, *London Customs Accounts, 1380–1560*.
> https://w3id.org/mlca/2-4-A-0086-0007 (accessed 22 September 2026).

**The transcript behind it.** The structured data is derived from Stuart Jenks's
transcriptions, and a reader checking your reading needs the edition, not only the
database:

> Jenks, S. (ed.), *The London Customs Accounts*, vol. II-4. [Cite the volume in the
> form your publisher uses; the wiki gives the volume and folio for every lading.]

**A commodity concept**, where you are relying on the project's identification of a
commodity rather than on a transaction:

> Glossary concept `woolfell`, *London Customs Accounts, 1380–1560*.
> https://w3id.org/mlca/glossary/woolfell (accessed 22 September 2026).

## 7. Licence and reuse

Licensing **differs by component**, and the single licence GitHub and Zenodo display
for the repository does not tell the whole story:

- **Site code** (JavaScript, HTML, CSS) — MIT.
- **Project-authored data** — CC BY 4.0, attributed to *Unlocking Upcycled Medieval
  Data (IHR / Universität Bamberg)*, citing the DOI of the release used.
- **Material deriving from earlier editions and reference works** — not cleared.
  Until a file is published with its rights position stated, no permission to reuse it
  is granted or implied.

The authoritative statement is in the repository
[README](https://github.com/ihr-digital/london-customs-accounts-1380-1560#status-and-licence)
and the `LICENSE` files. **Read it before redistributing anything**, because the
underlying transcripts are not the project's to relicense.

The glossary data file carried an embedded licence statement of its own saying **CC
BY-SA 4.0**, which contradicted the README, `LICENSE`, `CITATION.cff` and
`.zenodo.json`. **Settled on 22 September 2026: the compilation is CC BY 4.0, with no
share-alike.** The share-alike had been written into the file's generator rather than
required by anything in it — of the source text quoted in the glossary, the Getty AAT
material is attribution-only and the Wikidata material is public domain. The one
description that did carry share-alike has been rewritten in the project's own words.

## 8. Found an error? Tell us

Corrections are welcome and genuinely useful — an edition of this size cannot be
checked by its makers alone. Two things are worth knowing before you write, because
both affect what you can reasonably expect to happen next.

**This edition has an end date.** Project funding ends in **March 2027**. After that
the repository will not be actively maintained: it is intended to remain available, and
to stand largely as it is, rather than to go on changing. A correction sent well before
that date has a good chance of being acted on; one sent afterwards may be read, but is
unlikely to be incorporated. If you are building on this data, treat that as the working
assumption rather than a distant caveat — and cite a specific version (§6), since the
version you used will not later be superseded.

**Reporting needs a GitHub account.** Corrections go through the repository's issue
tracker, and GitHub requires an account to post one. Accounts are free, but if you would
rather not create one, write to the Institute of Historical Research instead, using the
project page linked below, and say that it concerns the London Customs Accounts data.

**Open an issue** on the repository:
<https://github.com/ihr-digital/london-customs-accounts-1380-1560/issues>

Please include, where you can:

- the **lading or cargo identifier** (`2-4-A-0086`, or `2-4-A-0086-0007`), or the
  persistent URI — this is by far the most useful thing you can give us;
- what the data currently says and what you believe it should say;
- whether you think the problem is in **our reading of the transcript** or in the
  **transcript itself** — the two need different remedies, and we cannot emend Jenks;
- for a commodity, the glossary concept key (`orange`), and for a person, the name as
  it appears.

Broader enquiries about the project go to the Institute of Historical Research via the
[project page](https://www.history.ac.uk/research/centre-history-people-place-community/unlocking-upcycled-medieval-data).

## 9. Where these figures come from

Every number on this page was measured from the data published in this repository on
**22 September 2026**, not copied from prose:

| Figure | Measured from |
|---|---|
| Ladings, cargos, dates, volumes, customs types | `docs/data/ladings/*.json.gz` (46 files) |
| Commodity annotations, exact/fuzzy split, coverage | the same files |
| Name annotations and their resolution rate | the same files |
| Glossary concepts and spelling forms | `docs/data/glossary_data.json` |
| Person groups, mentions, single-mention share | `docs/data/name_index.json.gz` |
| Cargo records and commodity rows | `docs/data/records/*.json.gz` |
| Persistent identifier behaviour | live requests to `https://w3id.org/mlca/` |

Figures published elsewhere in the project's own materials disagree with some of these,
because they were written at different times and were not all revised together. Where
this page and another project document differ, **this page states the date of
measurement and the file measured** — which is the thing to check, rather than which
document looks more official.

---

*This wiki was written by the project team while the edition, the glossary and the name
index were still being curated; the figures on it were measured on 22 September 2026 and
will have drifted as that work continued. Project funding ends in March 2027, and the
wiki and the repository are expected to stand as they are from that point rather than to
be maintained. Cite a specific version (§6) rather than "the current data".*