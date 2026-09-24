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

## Worked examples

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
