Organization
------------

The next Coq Working Group will happen October 22nd and 23rd, 
from 10am to 5pm each day. We will be using video-conference equipment,
we booked Visioconférence 11 (311#9137, 128.93.162.102) for the two days.

- In Paris, at Inria Paris, room A120 (ask Matthieu for more details)
- In Sophia, at Inria room ??? (ask Maxime for more details)
- In Rennes, at Inria room Corsica on Monday, Bréhat on Tuesday morning, Aix on Tuesday afternoon (ask Vincent for more detail)
- In Nantes, at Inria "salle immersive" (ask Gaetan or Pierre-Marie for details)

It is also possible to connect from H323-compatible clients. If you plan
to do so, please contact Maxime.

Video streaming is available on the [YouTube channel](https://www.youtube.com/channel/UCbJo6gYYr0OF18x01M4THdQ)

If you plan to participate, please add your name to the participants list below (especially if from outside Inria). 

Participants
---------------
Matthieu Sozeau
Théo Zimmermann

Arthur Charguéraud will try to join on Tuesday afternoon for PR discussions.

Schedule
------------------

Monday:
- 10-10.30: SProp integration (Gaëtan)
- 10.30-11: Build system (Emilio)
- 11-11.30: Coq 8.9 status (Guillaume)
- 11.30-12: Release plan for 8.10 and round-table on current projects (everyone, led by Matthieu)
- 12-14: lunch
- 14-17: Discussion of current PRs and work on PRs
  - Attributes in 8.9 ?
  - unifall status (Matthieu)

Tuesday:

- 10.00-10.30: Discussion/discuss. Théo Zimmermann
- 10.30-10.40: Benchmarks (see [related issue](https://github.com/coq/coq-bench/issues/41)) (Emilio?)
  [Emilio has a doctor appointment I may be a bit late]
- 10.40-10.50: Vendoring policy [for example https://github.com/coq/pull/8667] (Emilio, Pierre-Marie?)
- 10.50-11: coqc vs coqtop (https://github.com/coq/coq/pull/8690)
- 11-11.30: Documentation Licensing https://github.com/coq/coq/issues/8774 (~~Théo ?~~ Emilio)
- 11.11.30: Coq's CI and external projects' requirements (with the case of CompCert as an example, cf https://github.com/AbsInt/CompCert/pull/257).
- 11.30-12: Serialization / Printers / Instrumentation (Emilio ? Maxime ?)

- 12-14: lunch

- 14-17: PRs
  - Integration of the components in the proof save path.
  - Validating design choices for Arthur's PR https://github.com/coq/coq/pull/8642 for compiled interfaces
    I suggest we also discuss general plans for vo / vio as hinted in https://github.com/coq/coq/issues/8767
  - Validating design choices for Arthur's PR https://github.com/coq/coq/pull/8560 for coqide unicode bindings

PRs that need to be discussed (possibly around a computer)
----------------------------------------------------------------

- https://github.com/coq/coq/pull/8700 what is going on in the definition save path, why do we have inversion of control there?

Issues that need to be discussed (possibly around a computer)
------------------------------------------------------------------
