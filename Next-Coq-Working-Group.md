Organization
------------

The next Coq Working Group will be held on December 16th and 17th at Inria Paris 
in room A215 on the 16th and C235 on the 17th (see details below for joining the visio calls).

Tentative Program
-----------------

## Monday the 16th

### 10am

- Open recursion pretyper [Pierre-Marie, 30']
- Deprecating coqdev in favor of https://coq.discourse.group/c/coq-development (Théo, 10-20 minutes)
- needs:discussion PRs

### 12.30-2.30pm

 Lunch

###  2.30-4pm

  Armaël Guéneau's PhD defense at Inria Paris.

## 4...

  Hacking session, afterwork+diner in Paris

## Tuesday the 17th

### 10am-12pm:

- Unmessing `Local` and `Global`: design a `#[scope]` attribute (Enrico, Maxime, Georges 45')
- Poll about corner cases in implicit arguments and notation (anonymous implicit arguments, inheritance of implicit arguments and scopes in notations, ...) [Hugo, 10' on my side]
- Primitive projections for positive tuple types [Hugo, 10' on my side]
- Coq and Machine Learning [Emilio, 30']

### 12am-2pm:

- Lunch

###  2pm-3.30pm:

- Integrating Scala as a new extraction language for Coq, see [Scallina](https://github.com/JBakouny/Scallina) [Joseph, 10' on my side].
- Coq and OCaml multi-core [Emilio, 20']
- Incremental type-checking [Emilio, 30']

- **important**: session with OCaml experts regarding compat with 8.10
  + https://github.com/coq/coq/pull/11123 and https://github.com/coq/coq/pull/11102 (ocaml 4.10 compat)
  What are Jacques-Henri's, Gabriel availabilities?

### 4pm-5pm:
- Maintainers update [Théo] (Emilio can help here too)
- Refactoring the refman [Théo and Matthieu, 30-45', as late as possible so that Jim can attend]

Participants
------------

* Matthieu Sozeau
* Arthur Charguéraud (remotely)
* Jim Fehrle (remotely in the late afternoon sessions)
* Enrico Tassi
* Théo Zimmermann
* Karl Palmskog (remotely for some topics)
* Emilio J. Gallego Arias [not available Mon 16th 10:30--11:30]
* Hugo Herbelin
* Joseph Bakouny (on Tuesday 17th)
* Gaëtan Gilbert (remote)
* Anton Trunov (remote)
* Pierre-Marie (maybe remote)
* Vasily Pestun
* Maxime Dénès
* PUT YOUR NAME here, for security reasons we must provide Inria with the list of non-Inria participants BEFORE
  the working group

Draft topics:
-------------


### Those were postponed to the next for the october working group (by Emilio I think)

- is it possible to dump a state from coqc when reaching an error, to allow loading this state into the IDE instantaneously? (Arthur)
- mechanisms for loading hint data bases locally so that eauto use them by default (Arthur)
- features with implementation problems:
  + `Let`
  + `abstract`
- Coq Platform
- development process: ownership, PR processing, topic branches`
  + in particular how to improve merge speed? the assignee system is quite blocking in context of long-term efforts / refactoring
  + some other large projects refuse to open the dev process due to these kind of issues

### Visio details

For the 16th: we'll use coq-working-group1@visio.inria.fr
For the 17th:  "Visioconférence 10 (310#9136, visio.inria.fr)" <siege-visioconference_10@zimbra-local.inria.fr> (URI: 310@visio.inria.fr - PIN: 9136 - Tel: +33 4 92 38 77 88) 

