# Dune Working Group

## Topics for discussion

Here are some preliminary things we might like to discuss / work on in this working group.

### The Coq Dune project
https://github.com/coq/coq/projects/15

### Topics for discussion:
- Benefits of using dune
- Converting your Coq project to dune
- Advanced dune / Coq usage (plugins etc)
- (opam) Packaging with help from dune
- Hacking on dune itself

### Improvements to coq stanza

- Coqdoc support (+ other documentation support, alectryon, dpdgraph, proviola) (Ali)
  - In progress https://github.com/ocaml/dune/pull/5695
- coqchk rules (Ali)
- Error on warning for Coq (Ali)
- Native support (e.g. not building by default, but declaring .cmxs targets anyway) (Ali)
- Vos, vok support (Should be configurable, perhaps with a mode?) (Ali)
- vio, vio2vo support (do we want to support this? I hear no, but it still exists) (Ali)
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
- Rudi Grinberg



