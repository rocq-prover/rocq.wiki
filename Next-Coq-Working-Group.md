Organization
------------

The next Coq Working Group will be held Salle du Conseil (Bât 34, room 404), on Nantes
Campus on October 1st and 2nd 2019, [Google Maps](https://goo.gl/maps/CMdWnpeZSc9sSDTE7).
See the [[WG Page|Coq-Working-Groups]] for information on all Coq Working Groups.

To connect to the visio:

```
Windows or Unix: http://desktop.visio.renater.fr/scopia?ID=728305***7733&autojoin
IP	194.214.202.146
Téléphone ou RNIS	+33 (0)9 88 83 00 07
SIP	sip:726558@195.98.238.109
H.323	h323:726558@mgmt.visio.renater.fr
Numéro de la conférence	728305 (terminer par #)
Code d'accès	7733 (terminer par #)
```


  - Tuesday:
    
    9am-10am: Hacking session.

    Morning talk by Damiano Mazza at 10.30am, room ABC, ground floor of building 34.
    "Backpropagation in the Simply-Typed Lambda-Calculus with Linear Negation".

    11.30am-1.30pm: Lunch (in the WG room)

    Hugo won't be there on Tuesday.
    In the afternoon:
   
    * 8.10 update - Vincent ([Notes](Notes-on-the-release-process-of-Coq-8.10)), Matthieu (10min)
    * 8.11 plans - Pierre-Marie, Matthieu (30min)
    * needs:discussion PRs
      Each PR to be discussed should have a discussion leader present
      (who looks at the PR and can present it in advance): 
      the goal is to come to a conclusion that allows removing 
      the needs:discussion label at the end of a (set!) time.
      Add the PRs here so we can schedule.
      https://github.com/coq/coq/labels/needs%3A%20discussion

      + [10633](https://github.com/coq/coq/pull/10633) Ltac2 substitution - Pierre-Marie (??min)
      + [9897](https://github.com/coq/coq/pull/9897) Ignore the hidden boolean when comparing projections and fix micromega wrt projections - Vincent L (10 mn)
      + [10478](https://github.com/coq/coq/pull/10478) Remove "VARIABLE" object, Print All, Print Section, Inspect - Gaëtan (<15 min hopefully)
      + [8228](https://github.com/coq/coq/pull/8228) (Partially) Revert "Make Environ.globals abstract
     
    * SProp + UIP (Gaëtan, Pierre-Marie and Matthieu, hacking session)
    * Moving from template to full universe-polymorphism in the stdlib
      (Nicolas, Matthieu, anyone interested?, hacking session)
 
  Diner supported by the WG funding as well: 7:30 pm at [La Cigale](https://www.lacigale.com/)

  - Wednesday:

    10am:
 
    * Multiple universe hierarchies / handling sorts (Gaëtan, PMP, Matthieu, Hugo, design working group, 30min discussion, led by Matthieu)
 
      https://github.com/coq/coq/wiki/Multiple-Universe-Hierarchies

    * Reals (Vincent Semeria, Cyril and Kazuhiko remotely, maybe Bas remotely, discussion, 30min)

    * CI: tooling & allowed failures (Enrico, 20 minutes, mostly questions/requests for CI folks)

    12-2pm: Lunch

    * Coq Platform (Michael Soegtrop, 20min, remotely)

    * Coq opam repository (current status of packages and test system, Guillaume Claret, 5min)
        * test platform https://coq-bench.github.io/
        * Gitter channel for opam bugs https://gitter.im/coq/opam-bench-reports
        * by Erik Martin-Dorel: setup free CI for personal projects on GitHub: https://github.com/coq-community/docker-coq/wiki/CI-setup

    * [CoqMT](https://hal.archives-ouvertes.fr/hal-01664457) reloaded (Maxime, Matthieu, Nicolas, Bas?, P-Y will be there in Nantes, design/planning working group, ??min)

    * HoTT, Math-comp & Equations integration progress report (Andreas Lynge, Matthieu Sozeau, 10min)

    * Ltac2 ? Binding ? (Hugo and PMP, discussion, maybe PMP can remind us exactly what Ltac2's semantics related to binding are in ??min)

   Alexis Saurin will be there

Participants
------------

* Matthieu Sozeau
* Hugo Herbelin (Wed)
* Alexis Saurin
* Maxime Dénès
* Enrico Tassi (both arriving at noon Tuesday)
* Gaëtan Gilbert
* Assia Mahboubi
* Simon Boulier
* Vincent Semeria
* Nicolas Tabareau
* Pierre-Yves Strub
* Pierre-Marie Pédrot
* Cyril Cohen (remotely)
* Kazuhiko Sakaguchi (remotely)
* Yves Bertot (same as Maxime and Enrico)
* Vincent Laporte
* Andreas Lynge
* Michael Soegtrop (remotely, partly)
* Guillaume Claret
* ...

Draft topics:
-------------

- Coq OPAM vs OCaml's OPAM (who??)

Links to presented information
------------------------------

- Coq platform: https://github.com/MSoegtropIMC/coq-platform/blob/master/charter.md

# Postponed to next-next:
- UI WG updates
- features with implementation problems:
  + `Let`
  + `abstract`
- Coq and OCaml multi-core
- proof handling refactoring (part 2)
- Coq Platform
- Brief overview of plans for each developer?
- development process: ownership, PR processing, topic branches`
  + in particular how to improve merge speed? the assignee system is quite blocking in context of long-term efforts / refactoring
  + some other large projects refuse to open the dev process due to these kind of issues
- What commit of upstream to test in the CI https://github.com/coq/coq/issues/6724

<!-- END -->
