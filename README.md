# brig·id — cli

`brigid`, the command line of the people who work on [brig·id](https://brig.id). It checks
and sets up a development machine, runs a command across the project's repositories, and
says what a release of each server would hold.

It is a tool of the project, not part of a server: a server has its own command
(`seedling`, `grove`, `forest`).

## Install

In the project's devcontainer ([`roots`](https://github.com/brig-id/roots)) it is already
there. Anywhere else, with Rust stable:

```bash
cargo install --locked --git https://github.com/brig-id/cli --branch main brigid
```

## Commands

| Command | What it does |
| --- | --- |
| `brigid check` | Says which prerequisites of local development are missing |
| `brigid setup` | Fixes what `check` found: the local certificate authority (mkcert), a development certificate, a master key |
| `brigid dev` | Starts the development processes side by side, after asking which |
| `brigid repos <status\|fetch\|pull\|branch\|install\|build\|test\|lint\|git …>` | One command in every repository of the workspace |
| `brigid release` | For seedling, grove and forest: what was merged since the last release, in the server and in what it is built from, and whether a person running the server would notice |
| `brigid release notes <server>` | The notes a release would have |
| `brigid release cut <server>…` | Starts the Release workflow of each server, after one confirmation. Nothing is released any other way |

`brigid release plan` is what the Release workflow itself runs
([`release-plan.yml`](https://github.com/brig-id/.github/blob/main/.github/workflows/release-plan.yml)):
the version and the notes of a release are computed in one place, here.

`brigid <command> --help` says the rest.

## Working on it

```bash
cargo fmt --all --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --workspace
```

The rules for a change are in [`AGENTS.md`](AGENTS.md). The release commands read GitHub
through [`gh`](https://cli.github.com/), which must be signed in.

## Licence

[LGPL-3.0-or-later](LICENSE).
