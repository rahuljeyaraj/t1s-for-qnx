<!--
SPDX-FileCopyrightText: 2026 Rahul Jeyaraj
SPDX-License-Identifier: Apache-2.0
-->

# Contributing to t1s-for-qnx

Thank you for helping. This repository holds the README and the
submodules. The code is in the repository of each part, so most issues
and pull requests belong there. Each part has its own `CONTRIBUTING.md`.

Open an issue here when something is wrong with this README, or when two
parts do not work together at the versions pinned here.

## Moving a part to a new version

A submodule points to a commit on `main` of its repository. Move it in a
commit of its own, and say in the message what was tested.

```sh
git submodule update --remote qnx-t1s
git add qnx-t1s
git commit -s
```

## Commits

- **Subject.** `area: summary`, 72 characters or fewer, no full stop.
  The areas are `docs`, `parts` (the submodules), `build` and `ci`.
- **Body.** It says why, and how the change was tested.
- **Sign-off.** Every commit is signed off under the
  [Developer Certificate of Origin 1.1](https://developercertificate.org/).
  Add it with `git commit -s`.

### AI assistance

AI coding tools may be used. A commit they helped with carries an
`Assisted-by:` trailer that names the tool and the model, for example
`Assisted-by: Claude:claude-opus-5-5`.

An AI tool adds a `Signed-off-by:` only on the instruction of the person
it names. Only a person can certify the DCO, and the person named makes
that statement for the change, whoever or whatever typed it. The
maintainer's own AI-assisted commits follow the same rule.

## Pull requests

`main` always passes CI and its history is linear. Pull requests are
merged with "Rebase and merge". CI checks the licences, the commit
messages and the spelling.
