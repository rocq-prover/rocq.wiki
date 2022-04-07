# Dune Working Group

## Topics for discussion

Here are some preliminary things we might like to discuss / work on in this working group.

### The Coq Dune project
https://github.com/coq/coq/projects/15

### Improvements to coq stanza

- Calling coqdep once / using coqdep as a library (Ali Caglayan) Fix by Emilio upstream
= Coqdoc support (+ other documentation support, alectryon, dpdgraph, proviola) (Ali)
- coqchk rules (Ali)
- Error on warning for Coq (Ali)
- Native support (e.g. not building by default, but declaring .cmxs targets anyway) (Ali)
- Vos, vok support (Should be configurable, perhaps with a mode?) (Ali)
- vio, vio2vo support (do we want to support this? I hear no, but it still exists) (Ali)
- Fix bad crash with coq stanza https://github.com/ocaml/dune/issues/5530 (Ali)
- Extraction: https://github.com/ocaml/dune/issues/4158

### Dune usability

- dune init for Coq projects and plugin projects (Ali)
- Fixing watch mode: (Ali)
  + https://github.com/ocaml/dune/issues/5449
  + https://github.com/ocaml/dune/pull/5450

### Dune performance

- Possible mutable state in watch mode: https://github.com/ocaml/dune/issues/5549 (Ali)


## Participants

- Emilio
- Ali Caglayan




