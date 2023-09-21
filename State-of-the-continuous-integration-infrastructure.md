_This page gathers known issues about the CI infrastructure._

You can use the label [`kind: ci-failure`](https://github.com/coq/coq/issues?q=is%3Aopen+is%3Aissue+label%3A%22kind%3A+ci-failure%22) to filter issues about unwanted / unexpected failures in the CI.

You can use the label [`kind: infrastructure`](https://github.com/coq/coq/issues?q=is%3Aopen+is%3Aissue+label%3A%22kind%3A+infrastructure%22) for more generic issues about the infrastructure, CI included.

# Migration to Gitlab CI

Some notes about documentation on the backend setup:

- "we had https://docs.gitlab.com/ee/administration/settings/continuous_integration.html#keep-the-latest-artifacts-for-all-jobs-in-the-latest-successful-pipelines checked (I'm unchecking now, it was already unchecked on .com)"
  note that we push many branches on gitlab, c.f. discussion at https://coq.zulipchat.com/#narrow/stream/237656-Coq-devs-.26-plugin-devs/topic/Migration.20to.20Inria.20GitLab.20for.20CI.20.28instead.20of.20GitLab.2Ecom.29/near/392347126
- Inria custom runners docs https://gitlab.inria.fr/inria-ci/custom-runner/

# 2019-11-08

## Linux runner VM-07e3a7b9-6845-48d2-a942-2899dd2e5f73 lacks space on disk

Running “docker system prune” as root freed 727 Mio.

## Windows runners lack space on disk

Who knows how to delete the files we no longer need?

# 2019-09-23

## Linux runner VM-3227fa4a-7673-4b6a-9e0e-eae19cf1fa69 lacks space on disk

# 2019-08-28

## Windows builds are broken

The Cygwin mirror lacks a file (setup.xz.sig)

# 2019-07-25

## Roquableu runner is down

Relevant issue: <https://github.com/coq/coq/issues/10542>.

## Windows Gitlab runners have TLS issues

Windows runners could not fetch the sources and raised an error similar to the one described there: <https://gitlab.com/gitlab-org/gitlab-runner/issues/3422>. The work-around proposed in that issue has been implemented in all untrusted machines.

## Jobs failing by lack of memory

Jobs `library:ci-fiat-crypto` and `library:ci-unimath` (branch 8.10 only) often fail after running out of memory. They work well when scheduled on Inria machines rather than shared runners from gitlab.com.

Relevant issues:
- <https://github.com/coq/coq/issues/10566>
- <https://github.com/coq/coq/issues/10437>

## macOS job on Azure sometimes fails

The strategy for pinning the homebrew repository is not reliable: sometimes it fails with
> fatal: reference is not a tree:

Relevant issue: <https://github.com/coq/coq/issues/10544>