This page is the one we would most like people to read before citing anything.

## A place named with goods is not evidence of where they came from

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
  [Vocabulary](Vocabulary).

## A shared person identifier is a hypothesis, not a finding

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

## Commodity identifications are curatorial, and still moving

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

## Quantities, measures and money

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
