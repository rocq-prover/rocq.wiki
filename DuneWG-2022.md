# Dune Working Group

## Topics for discussion

Here are some preliminary things we might like to discuss / work on in this working group.

### The Coq Dune project
https://github.com/coq/coq/projects/15

### Improvements to coq stanza

- Calling coqdep once / using coqdep as a library (Ali Caglayan)

### Dune performance

- Dune 3.0.3 is somewhat slow building coq. For example after having finished a `dune build` and then running `dune build` again, you would expect that it finishes very quickly. However currently it does a lot of thinking to reach that point. We should investigate what is happening here, otherwise I will file an issue upstream. (Ali) https://github.com/ocaml/dune/issues/5549

## Participants

- Emilio
- Ali Caglayan




