Coq 8.12 includes [major improvements](https://coq.github.io/doc/v8.12/refman/changes.html#refman) to the reference manual: in particular, the **documented syntax has been fixed** in a large part of the manual and the manual has been given a **new and more logical organization**. [CEP#43](https://github.com/coq/ceps/pull/43) explains the motivation for this new organization. This recent [Coq WG talk](https://youtu.be/foRHeEtORsM?t=3024) gives background on the changes to the manual since 2018 and the plans for the future.

The 8.12 manual is available at: https://coq.github.io/doc/v8.12/refman/

But there is still a lot that could be done to improve the new manual in 8.12.0 (which is scheduled for July) and beyond. We are looking for **volunteers to help rewrite or add new material** (such as better explanations and more examples) to the new pages.

### Summary of what was already done in Coq 8.12+beta1

- The introduction has been rewritten (feedback is welcome)
- The previous organization, with a long list of top-level chapters, has given way to a new one, where the manual is organized in three main parts + an appendix, which are divided in a total of nine top-level chapters, which themselves are divided into multiple pages.
- The documented syntax has been fixed in most of the first two chapters (except the "Polymorphic Universes", "SProp", "Implicit Coercions", "Typeclasses" and "Program" pages).
- The page documenting [Ltac](https://coq.github.io/doc/v8.12/refman/proof-engine/ltac.html) has been enhanced with new explanations and examples and the documented syntax has been fixed (feedback welcome).

### What could still be improved in Coq 8.12.0 and further releases (*we need you!*) 

Many new pages have been created from material coming from various sources in the previous organization. These pages often need:
- a better introduction,
- better explanations,
- more examples,
- and sometimes even a different structure.

#### :warning: What to do if you want to participate?

Below, we list the new pages and provide a short summary of their status.

Choose a page where there is no volunteer yet, add your name, an expected delivery date (this is non binding of course, but it helps us keep track of what is going on and what is being delayed), create a new issue and add a link to it.

If there is already a volunteer but you want to help, go to the issue and propose your help.

If you need help or advice, you can ping [**@Zimmi48**](https://github.com/Zimmi48) and [**@jfehrle**](https://github.com/jfehrle) in your issue or start a chat on [Zulip](https://coq.zulipchat.com/#narrow/stream/237656-Coq-devs.20.26.20plugin.20devs).

If you need help from an expert, ping [**@Zimmi48**](https://github.com/Zimmi48), who will try to point you to the right person. Experts may also volunteer by going to the dedicated issue and proposing their help or by adding `@GitHub_nickname (expert)` to the volunteer column if there is no issue yet.

If you need help with finding the right English formulation, ping [**@jfehrle**](https://github.com/jfehrle).

### List of new pages

#### Chapter [Core language](https://coq.github.io/doc/v8.12/refman/language/core/index.html)

| New page | Source of the material | Current state | Volunteers | Expected delivery date | Issue |
|:--------:|:----------------------:|:-------------:|:----------:|:----------------------:|:-----:|
|[Basic notions and conventions](https://coq.github.io/doc/v8.12/refman/language/core/basic.html)|Gallina + Vernacular chapters + new material|Already reviewed, in good shape|N/A|N/A|N/A|
|[Sorts](https://coq.github.io/doc/v8.12/refman/language/core/sorts.html)|Gallina chapter (syntax) + CIC chapter|Acceptable, could be revised together with [page on universes](https://coq.github.io/doc/v8.12/refman/addendum/universe-polymorphism.html)| | | |
|[Functions and assumptions](https://coq.github.io/doc/v8.12/refman/language/core/assumptions.html)|several sections of the Gallina chapter|**Needs** an introduction, possibly fewer sections, glossary definitions, examples| | | |
|[Definitions](https://coq.github.io/doc/v8.12/refman/language/core/definitions.html)|several sections of the Gallina chapter|**Needs** an introduction, more explanations and examples| | | |
|[Conversion rules](https://coq.github.io/doc/v8.12/refman/language/core/conversion.html)|CIC chapter|**Needs** a better introduction and some concrete examples, could get new material describing the various reduction machines
|[Typing rules](https://coq.github.io/doc/v8.12/refman/language/cic.html)|CIC chapter|**Needs** new introduction, section on terms could be reduced, examples wouldn't hurt| | | |
|[Variants and the `match` construct](https://coq.github.io/doc/v8.12/refman/language/core/variants.html)|several sections of the Gallina chapter|**Needs** an introduction, rewritten explanations and examples| | | |
|[Record types](https://coq.github.io/doc/v8.12/refman/language/core/records.html)|Gallina extensions chapter|**Needs** proofreading and partial rewrite| | | |
|[Inductive types and recursive functions](https://coq.github.io/doc/v8.12/refman/language/core/inductive.html)|several sections of Gallina + CIC chapters|**Needs** an introduction, proofreading, deciding where the template polymorphism description should go (coordination with [section on universe polymorphism](https://coq.github.io/doc/v8.12/refman/addendum/universe-polymorphism.html))| | | |
|[Co-inductive types and co-recursive functions](https://coq.github.io/doc/v8.12/refman/language/core/coinductive.html)|several sections of the Gallina chapter|**Needs** a rewrite to emphasize the negative vs positive presentations and the limitations of the latter| | | |
|[Section mechanism](https://coq.github.io/doc/v8.12/refman/language/core/sections.html)|Gallina extensions chapter|Acceptable but proposal for improvements are welcome| | | |
|[The Module System](https://coq.github.io/doc/v8.12/refman/language/core/modules.html)|Module chapter + several sections of Gallina extensions|**Needs** complete proofreading, more explanations about `Inline`, possibly more examples| | | |
|[Primitive objects](https://coq.github.io/doc/v8.12/refman/language/core/primitive.html)|Gallina extensions chapter|Could deserve an introduction| | | |

#### Chapter [Language extensions](https://coq.github.io/doc/v8.12/refman/language/extensions/index.html)

| New page | Source of the material | Current state | Volunteers | Expected delivery date | Issue |
|:--------:|:----------------------:|:-------------:|:----------:|:----------------------:|:-----:|
|[Existential variables](https://coq.github.io/doc/v8.12/refman/language/extensions/evars.html)|Gallina extensions chapter|**Needs** fewer sections, could get more working knowledge and a connection with the documentation of patterns| | | |
|[Implicit arguments](https://coq.github.io/doc/v8.12/refman/language/extensions/implicit-arguments.html)|Gallina extensions chapter|**Needs** fewer sections, more examples, glossary definitions| | | |
|[Extended pattern matching](https://coq.github.io/doc/v8.12/refman/language/extensions/match.html)|Extended pattern matching + Gallina extensions chapters|**Needs** proofreading and possibly restructuring with fewer sections| | | |
|[Setting properties of a function's arguments](https://coq.github.io/doc/v8.12/refman/language/extensions/arguments-command.html)|Gallina extensions chapter and pieces from other sources|**Needs** an introduction and more explanations| | | |
|[Canonical Structures](https://coq.github.io/doc/v8.12/refman/language/extensions/index.html)|Canonical structures + Gallina extensions chapter|**Needs** proofreading and possibly restructuring| | | |

#### Chapter [Libraries and plugins](https://coq.github.io/doc/v8.12/refman/using/libraries/index.html)

| New page | Source of the material | Current state | Volunteers | Expected delivery date | Issue |
|:--------:|:----------------------:|:-------------:|:----------:|:----------------------:|:-----:|
|[Functional induction](https://coq.github.io/doc/v8.12/refman/using/libraries/funind.html)|Gallina extensions + tactics + schemes chapters|**Needs** an introduction and proofreading| | | |
|[Writing Coq libraries and plugins](https://coq.github.io/doc/v8.12/refman/using/libraries/writing.html)|Gallina chapter|Could get more material moved here and new material| | | |

#### Chapter [Command-line and graphical tools](https://coq.github.io/doc/v8.12/refman/using/tools/index.html)

| New page | Source of the material | Current state | Volunteers | Expected delivery date | Issue |
|:--------:|:----------------------:|:-------------:|:----------:|:----------------------:|:-----:|
|[Documenting Coq files with coqdoc](https://coq.github.io/doc/v8.12/refman/using/tools/coqdoc.html)|Utilities chapter|In good shape, could use some proofreading| | | |

### What's left for Coq 8.13

Revising the part of the manual on "Proofs" is left for Coq 8.13. In particular, the main task will be to revise the very long page on tactics into multiple and more focused pages, to fix the syntax and to improve the documentation. A call for help will be sent in due time.

The Vernacular chapter will also be split and its content will be scattered throughout the manual, in particular in the part on "Using Coq".

Help is welcome to add new chapters or sections to the "Using Coq" part, for instance on "Reviewing a Coq formalization" or on "Proof engineering" topics such as maintenance and tests.

The documented syntax will be fixed in the rest of the manual.