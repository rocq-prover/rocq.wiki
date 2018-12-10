Organization
------------

The next Coq Working Group will happen on the 19th of December, from 10am to 5pm by visioconference.

Topics
------

- A report on implementing an LSP server for Coq (Maxime, 30 min)
- Changes in Coq since the last WG (Vincent)
- decide whether to vendor plugin_tutorials
- Experience report: type classes in Mathematical Components (Vincent)
- Current status of II/IR and call for help (Matthieu, 10 min)
- Attributes syntax and roadmap (Matthieu, Théo, 30min).
- Additional extensions to ssr move and rewrite patterns (Arthur)
- Drop of vio support and strategy for merging the PR that removes vio with the PR that implements vos (Arthur)
- Discussion about adding a flag to name ssr-introduced variables with conventional names, e.g., `x` instead of `_x_`, or to keep track of "non-named variables" using meta-information rather than by changing the names; also in the case of a pattern `[^x]`, it is not clear whether `[x_foo]` should be considered as a generated name or not, since it is half-generated (Arthur)
- Format of _CoqProject file which (ideally) should accept any valid coqc arguments without the need for "-arg" (Arthur)
- Organize command line arguments (and maybe the state, in the future) using objects: https://github.com/coq/ceps/pull/39 (Enrico, 30 minutes)
- What about removing the opaque proofs from the safe_env: https://github.com/coq/ceps/pull/40 (Enrico, 30 minutes)
- Status and future of the `abstract` tactic https://github.com/coq/coq/issues/9146 (@ejgallego)
- Coq Users in Paris Meetup (@ejgallego @Zimmi48)
- the needs:rebase problem (a vote, 3 minutes)

<!-- END -->
