(sec-about)=
# C*-algebras

*A living, hypertextual encyclopaedia (prototype). Editor:
[LogicArtificialis](https://logicartificialis.org).*

```{image} ../images/logicartificialis/monogram.jpg
:alt: The LogicArtificialis monogram: navy LA initials with a gold turnstile, above the wordmark LogicArtificialis.
:width: 150px
:class: la-monogram
```

This is a prototype of a living, hypertextual reference work on the
fundamentals of the theory of C*-algebras: Banach algebras and the spectrum,
commutative C*-algebras and the functional calculus, positivity, ideals and
quotients, von Neumann algebras and the density theorems, states,
representations and the Gelfand–Naimark theorem, compact operators, AF
algebras, multiplier algebras and extensions, completely positive maps,
tensor products and Cuntz algebras. It is meant to grow: entries are added and
revised over time. Hover over a reference to a definition or theorem to
preview it.

The same entries are also available in a
[LaTeX version](https://modernmath.com/c-star-algebras/latex/), with a permanent tag
for every statement, a dependency graph and a PDF. The
[interactive proof tree](https://modernmath.com/c-star-algebras/proof-tree/) draws
every statement with what it rests on; selecting a result shows its
statement, its proof and its proof tree. The
[proof trees of the main results](https://modernmath.com/c-star-algebras/proof-tree/main/),
the theorems that no other statement uses, are collected on one page.

% map-of-the-encyclopaedia

**Conventions.** C*-algebras are complex. An ideal of a C*-algebra is
a norm-closed two-sided ideal, and a representation is a $*$-homomorphism into
$B(H)$, the bounded operators on a Hilbert space $H$, whose inner product is
linear in the first variable, as in {cite}`Davidson1996`. We write
$\mathcal{K}(H)$ for the compact operators on $H$, $\mathcal{K}$ for the
compact operators on $\ell^2$, $M_n$ for the $n\times n$ complex matrices,
$\sigma(a)$ for the spectrum and $r(a)$ for the spectral radius of $a$, and
$\widetilde{A}$ for the unitisation of a C*-algebra $A$ without unit (and for
$A$ itself if $A$ is unital).

**Sources and contributing.** The encyclopaedia is built from the public
repository <https://github.com/eulogica/cstaralgebras-encyclopaedia>. Every
page links to its source files there, with their history. Corrections and new
entries are proposed by pull request and reviewed by the editor, as explained in
[CONTRIBUTING.md](https://github.com/eulogica/cstaralgebras-encyclopaedia/blob/main/CONTRIBUTING.md).

**Status of the seed entries.** The seed entries were drafted with the help of
an AI assistant from the full texts of the cited books and papers, in the
editor's reference library. Every statement and attribution was checked against
the full text of the work cited for it, with the locator given there, and every
bibliographic record against MathSciNet or Crossref. Attributions to authors
whose papers are not cited directly are those of the cited books, and say so.
The short proofs follow the cited sources. The entries have not yet been
reviewed by the editor or by experts.

**The editor.** The encyclopaedia is edited by LogicArtificialis
(<https://logicartificialis.org>). Its seal and one of its emblems, reproduced
from its website, are shown below.

```{list-table}
:class: la-emblems

* - ![A gold circular seal with a sapphire turtle, a corgi, a capybara and the Latin motto Organum rationis, sapphirus mentis, above the wordmark LogicArtificialis.](../images/logicartificialis/seal.jpg)
  - ![A corgi and a capybara riding a green turtle above the wordmark LogicArtificialis and the motto Meaning guides. Syntax decides.](../images/logicartificialis/meaning-guides.jpg)
```

**Funding.** This work is supported by ERC grant DAT (Definable Algebraic
Topology), 101077154.

```{list-table}
:class: la-emblems la-funding

* - ![The DAT logo: the words Definable Algebraic Topology, with large magenta initials D, A and T.](../images/funding/dat-logo.svg)
  - ![Funded by the European Union, with the flag of the European Union, beside the logo of the European Research Council, established by the European Commission.](../images/funding/erc-eu-logo.png)
```

Funded by the European Union. Views and opinions expressed are however those of
the author(s) only and do not necessarily reflect those of the European Union
or the European Research Council Executive Agency. Neither the European Union
nor the granting authority can be held responsible for them.

```{toctree}
:maxdepth: 1
:caption: Entries

entries/01-banach-algebras
entries/02-cstar-algebras
entries/03-commutative
entries/04-positivity
entries/05-ideals
entries/06-von-neumann
entries/07-representations
entries/08-states
entries/09-compact-operators
entries/10-af-algebras
entries/11-multipliers-extensions
entries/12-completely-positive
entries/13-tensor-products
entries/14-cuntz-algebras
bibliography
```
