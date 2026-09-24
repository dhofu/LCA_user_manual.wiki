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
the second of those. None of the three asserts where goods were made — see [What the data claims](What-the-data-claims).

**Person identifier (pid)** — the handle attached to a personal name annotation,
pointing at an automatically formed group of same-name mentions. See [What the data claims](What-the-data-claims).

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
