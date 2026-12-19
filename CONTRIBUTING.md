# Contributing to plcc-ng-demo

This builds on the [ourPLCC developer guide](https://github.com/ourPLCC/dev/blob/main/CONTRIBUTING.md); read that first. Below is what's specific to this repo, and where it differs.

For the demo's design, see [dev-docs/specs/2026-07-21-plcc-ng-demo-design.md](dev-docs/specs/2026-07-21-plcc-ng-demo-design.md).

## Where this repo differs from the org guide

Nowhere at present. One leftover from before the org guide is history, not a
deviation: [dev-docs/plans/](dev-docs/plans/) holds a kept plan. Merged plans
are frozen, so it stays; add no new ones.

## Development environment

Open the repo in its devcontainer, on a Linux, macOS, or Windows host or in a
Codespace. Nothing runs on the host. The container mounts two named volumes
that every ourPLCC container on the machine shares: `ourplcc-dev` at
`/workspaces/dev` and `ourplcc-change-requests` at
`/workspaces/change-requests`. When it is created and each time it starts,
[bin/install/shared-clones.bash](bin/install/shared-clones.bash) clones
[ourPLCC/dev](https://github.com/ourPLCC/dev) and
[ourPLCC/change-requests](https://github.com/ourPLCC/change-requests) into
them if they are not there yet, and brings `dev`'s `main` up to date. If a
clone fails, say because you are offline, the container still starts; once
you are online, run that script again, then
[bin/install/backlog.bash](bin/install/backlog.bash), which installs the
version `dev` pins and is skipped when a clone fails. If only that install
fails, say offline after a rebuild, rerun just that script. The container
points the `backlog` CLI at the tracker through `BACKLOG_CWD`. In the
tracker, this repo's `project` value is `plcc-ng-demo`. Old plcc-ng-demo issue
numbers still resolve at +800: `#3` is `CR-803`.

You push from inside the container, through `gh`, with a token of your own
(in a Codespace, with the token GitHub gives it). A checkout whose `origin` is
an SSH URL works too: the container rewrites GitHub SSH URLs to HTTPS, since it
has no SSH agent. Setting up that token, pushing tracker changes with `dev`'s
`bin/push.bash`, what the container cannot do, and moving from the old host
clone of `dev` are in the org guide's
[Working in a devcontainer](https://github.com/ourPLCC/dev/blob/main/CONTRIBUTING.md#working-in-a-devcontainer).

On a Windows host, open the repo with VS Code's **Dev Containers: Clone
Repository in Container Volume**: bind mounts from Windows are slow, and a
Windows clone commits a new script without its executable bit (mark it with
`git update-index --chmod=+x`). It also speeds up macOS hosts. It is optional
on both.

[AGENTS.md](AGENTS.md) imports files from `../dev`. Claude Code loads imports
from outside the repo only once they are approved, and until then skips them
without an error, so agents never load the org guide. It does not reliably ask
for that approval, and the approval lives in `~/.claude.json`, which a rebuild
discards. So the container approves them when it is created, by running
[bin/install/claude-imports.bash](bin/install/claude-imports.bash). To check,
run `/memory` in a session and confirm it lists `ORG-AGENTS.md` and both
`CONTRIBUTING.md` files. If they are missing, quit every Claude Code session,
since a running one can overwrite `~/.claude.json`, then run the script and
start a new session.

Keep each import in `AGENTS.md` on its own line with nothing after the path:
Claude Code reads an import up to the next whitespace, so `@file.md,` looks
for a file named `file.md,` and silently skips it.

## Common commands

| Command | What it does |
|---|---|
| [bin/test.bash](bin/test.bash) | Run the bats suite in [bin/tests/](bin/tests/), or the test files given. |
| [bin/install/bats.bash](bin/install/bats.bash) | Install the pinned bats under `~/.local`. Run by the devcontainer on creation. Idempotent. |
| [bin/install/shared-clones.bash](bin/install/shared-clones.bash) | Clone `ourPLCC/dev` and `ourPLCC/change-requests` into the shared volumes if missing, point the tracker's hooks at `dev`'s, and fast-forward `dev`'s `main` when `dev` is a clean checkout of `main`. Run by the devcontainer on creation and on every start. Idempotent. |
| [bin/install/backlog.bash](bin/install/backlog.bash) | Install the `backlog` version pinned in `/workspaces/dev/.backlog-version`. With `--check`, only warn when the installed version differs (run on every start). Idempotent. |
| [bin/install/claude-imports.bash](bin/install/claude-imports.bash) | Approve [AGENTS.md](AGENTS.md)'s imports from `../dev` in `~/.claude.json`. Run by the devcontainer on creation. Idempotent. |
