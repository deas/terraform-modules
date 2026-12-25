# AGENTS.md

Small Terraform modules around GitOps; `README.md` says what they are for and
`make` targets are in the `Makefile`.

## Handing work back

An agent's work ends as a pushed `feature-*` branch cut from `main`; the
operator opens the pull request against `main` and merges it. An agent never
pushes `main` or a tag, never force-pushes a branch it did not create, and
never merges. A GitHub ruleset keeps everyone but the owner off `main`.
