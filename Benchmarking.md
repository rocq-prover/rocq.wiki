Benchmarking
------------

For changes based on master:
Make a PR and have someone with the rights on gitlab to start the "bench" job.

To compare arbitrary Coq commits: currently impractical.

The job itself produces a looooong log. At its end you should see the results rendered as a table:

![benchmarking-results.0.png](files/ci/benchmarking-results.0.png)

Each line shows the measurement for a single OPAM package.

Each measured/computed quantity has its own column.

The git commits, that were considered are stated explicitely below the table as **NEW** and **OLD**.

E.g., in the table shown above, we see that the compilation of **coq-geocoq**

-   originally took 2394.71 seconds
-   now it takes 2215.65
-   which means that it decreased by cca. 7%

The lines of the table are ordered wrt. improvements in the overall compilation times.

Benchmarking (with "overlays")
------------------------------

The following two environment variables

-   `new_coq_opam_archive_git_uri`
-   `new_coq_opam_archive_git_branch`

enable us to define "overlays", i.e. tweak the definitions of OPAM packages to be used with `new_coq_commit`.

They can be set when starting the bench job.
