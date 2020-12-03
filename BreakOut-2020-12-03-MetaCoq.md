WG on MetaCoq
-------------

- Zoe's point about handling primitive objects. Is anyone planning to work on it? Do we expect any difficulty?
  It would be nice to have at least reification/quotation support for 1.0.

- tHole or (tMeta?) in TemplateCoq to ease term construction
    + Not a full treatment of evars, but a convenience tool, as with `_` in coq.
    + What's the cleanest way? `tHole : Ast.t`?
    + Does the unquote operation just have to create a fresh evar and then call some `typecheck this` function? If yes: which one? 
    + The monad `tmInferInstance` could then probably be implemented with these `tHole`s.
    + Is it possible in the `Extractable` monad?

- Status of completeness of type checking (Meven and Jakob)

- Subsuming template polymorphism with universe polymorphism -- impact on erasure?

- Guardedness checking and quoting of inductives (Lennard, Yannick)