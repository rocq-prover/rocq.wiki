_This page gathers known issues about the CI infrastructure._

# 2019-07-25

## Roquableu runner is down

Relevant issue: <https://github.com/coq/coq/issues/10542>.

## Windows Gitlab runners have TLS issues

Windows runners could not fetch the sources and raised an error similar to the one described there: <https://gitlab.com/gitlab-org/gitlab-runner/issues/3422>. The work-around proposed in that issue has been implemented in all untrusted machines.

## Jobs failing by lack of memory

Jobs `library:ci-fiat-crypto` and `library:ci-unimath` (branch 8.10 only) often fail after running out of memory. They work well when scheduled on Inria machines rather than shared runners from gitlab.com.