# git-erg

**An issue tracker that's just files in your repo — offline, agent-native, zero-install.**

Author: Minh Ha-Duong <minh.ha-duong@cnrs.fr>
Last modified: 2026-11-26
Status: Working draft

## Start in 10 seconds — nothing to install

A ticket *is* a text file. You already have everything you need:

```bash
mkdir tickets
cat > tickets/0001-add-auth.erg <<'EOF'
%erg 0.1
Title: Add authentication flow
Created: 2026-05-29
Author: me

--- log ---
2026-05-29T10:00Z me created

--- body ---
Need auth before shipping the API.
EOF

ls tickets/                          # there's your backlog
grep -L '^Closed:' tickets/*.erg     # there's your open list
```

That's a working ticket system: in git, offline, no account, no server, no
database. Delete `tickets/` and it never existed.

## Why it's a no-brainer

- **Zero-install start.** `cat`, `grep`, `find`, `vim`, your agent's
  `Read`/`Edit` — the plain `.erg` file *is* the interface. No binary required
  to begin.
- **Offline-first.** No network, no API, no SaaS. Listing open work is a local
  file read, not an API call: `ls tickets/` works on a plane, in CI, in a locked-down
  sandbox.
- **A captain's log, not just a backlog.** Closing a ticket or adding a note is
  an append-only entry in git. You keep a versioned, `git blame`-able record of how
  you steered the repo, that travels with the code for reproducibility and audit.
- **Zero lock-in — owned, not rented.** It's text in git. No DB to migrate, no export
  step, no vendor whose terms can change under you. `rm -rf tickets/` and it's gone.
- **Agent-native.** Your coding agent picks its own work offline — no API keys,
  no MCP wiring. Drop `tickets/` into a repo and any agent (Claude Code,
  Cursor, Aider, Codex, …) reads, writes, and closes tickets with the tools it
  already has.

## Seven operating invariants

The `erg` CLI rests on seven non-negotiable properties (law:
[AGENTS.md](AGENTS.md), rationale: [pep-erg-v1.md](pep-erg-v1.md)):

- **Never lose data** -- atomic write, validate before replace, no truncation on kill.
- **Agnostic** -- a hand edit always wins; the plain `.erg` file is the contract.
- **Offline / disconnected** -- no embedded network client, and only `erg sync`
  asks git to fetch; it exits 0 when disconnected. Listing work is a local file read.
- **Standalone** -- one static binary plus POSIX; zero third-party dependencies.
  `erg sync` is the one verb that needs git, 2.24 or newer.
- **Stateless** -- the files are the only state; no `pending`/`claimed`/`doing` tags.
- **Fast** -- linear in corpus size; invoked per-commit, per-push, in agent loops.
- **Small** -- the binary is committed and travels with every clone; size is paid by all.

## Want more? Add the `erg` binary (optional)

The `erg` CLI is a fast, token-saving upgrade *on the same files*: strict
validation, `--json` queries, atomic close, and a pre-commit guardrail. It's
optional — the files stay the source of truth, and a hand edit always wins.
See **Install into a project** below.

---

The rest of this README is the design depth — how the plain files and the `erg`
CLI fit together, the spec, and the binary policy. The short version: the `.erg`
file is the universal interface, the CLI adds validation and `--json` on top, and
the same pair serves hooks, CI, agents, and humans (see below).

## Text files first, CLI second

Ticket `.erg` files are plain text. The *first* interface is text tools: `cat`, `grep`,
`find`, `sed`, `vim`, and an agent's `Read`/`Edit` tools. This is the universal
interface, available anywhere a shell runs. The `erg` binary offers a *second*
interface: a single static Go file that adds validation, atomic mutation, and
`--json` queries on top of the same files. Both interfaces serve the same
four users:

| User   | Text files direct                    | With the `erg` tool               |
|--------|--------------------------------------|-----------------------------------|
| Hooks  | `grep -l '^%erg 0.1' tickets/*.erg`  | `erg validate FILES`              |
| CI     | `find tickets -name '*.erg'`         | `erg check tickets/`              |
| Agents | `Read`/`Edit` on `.erg`              | `erg list --json`, `erg close ID` |
| Humans | `cat`, `vim`, `ls tickets/`          | `erg ls`, `erg --help`            |

## Specification

- Normative specification: `erg spec` (or `tickets/spec-erg-v1.md` in older installs).
- Reference implementation: `src/go/` (source), `tickets/erg` (bootstrap binary).
- Design rationale: `pep-erg-v1.md`.
- Contributing (build, test, adding a subcommand): `CONTRIBUTING.md`.

## Forge layer: `erg-github`

`erg core` is offline and forge-blind. `tickets/erg-github` is a separate
committed POSIX-sh helper (it travels with the clone) that adds GitHub
integration. It is not a subcommand of `erg` -- run it directly:

- `tickets/erg-github install` writes `.github/workflows/erg-verify.yml`, a
  required pre-merge check.
- `tickets/erg-github verify` fails a PR that references a still-open ticket
  ("Please close ticket NNNN in this PR"). The close is committed in the PR by
  the author (`erg close`); this only discovers and enforces, with no bot and
  no dependency on any merge tooling. A PR that references no ticket passes
  (an audited escape hatch for emergency/unlinked merges), and outside CI the
  check degrades non-blockingly when `gh` is unavailable.

### Vendoring contract: you own your copy, `erg` tells you when it drifts

`erg-github` is **vendored, not installed**. `erg init` does not write it,
`erg sync` does not refresh it, and nothing in the toolchain will ever
overwrite it: you may have edited it or wired it into your own CI, and that
copy is yours.

What `erg` does instead is **report**. The binary embeds a read-only reference
copy, and `erg check` emits a `NOTE` when the `erg-github` in your store
differs from it:

```
NOTE erg-github: differs from the erg-github this binary ships -- it is
vendored, so erg never writes it; ...
```

The note claims no direction: a difference may be an upstream fix you have not
picked up (the case this exists for -- an `erg-github` bug fixed upstream
reaches you only when you re-vendor) or a local customisation of your own. It
consults no `.erg-assets` stamp, because `erg` never wrote the file and the
stamp says nothing about it. A repo with **no** `erg-github` at all is silent:
the forge layer is optional and stays optional.

To re-vendor, copy the helper over your own, then read the diff before
committing it -- especially if you have customised it:

```bash
# erg version prints the revision this binary was built from; pulling the
# helper from that same revision is what makes the note go quiet.
# ERG_VERSION_NO_DISCOVER=1 keeps the output to THIS binary: discovery mode
# also lists every other erg it finds, each with its own "revision:" line, so
# without it REV becomes a list of revisions and the URL below is malformed.
REV=$(ERG_VERSION_NO_DISCOVER=1 tickets/erg version | awk '/revision:/{print $2; exit}')
curl -fsSL "https://github.com/MinhHaDuong/git-erg/raw/$REV/tickets/erg-github" \
  -o tickets/erg-github && chmod +x tickets/erg-github
```

From a git-erg clone at that revision, `cp <clone>/tickets/erg-github
tickets/erg-github` does the same. Pulling from `main` instead works too, but
if your binary is older the note will simply change sides -- helper and binary
are shipped as one vintage, so upgrade both together.

Offline, with neither network nor clone, the binary already holds the copy the
note is comparing against:

```bash
erg init --show erg-github > tickets/erg-github && chmod +x tickets/erg-github
```

`--show` prints an embedded asset and nothing else, so it also serves the step
this section asks for -- reading the diff before you commit it:
`erg init --show erg-github | diff - tickets/erg-github`. It is byte-identical
to what the compare uses, by construction, so a clean diff and a silent `erg
check` are the same statement. The `chmod` is not decoration: the compare sees
content only, so a copy with the right bytes and mode 0644 is silent here and
still fails in CI with "permission denied".

Maintainers: the reference copy is `src/go/assets/erg-github`. Edit that one
and run `make regen-assets`; `tests/test_selfcoherence.sh` fails CI if the
deployed `tickets/erg-github` drifts from it.

## Install into a project

The zero-install path above already works. To add the optional `erg` CLI,
drop it into `tickets/` so each project carries its own pinned version — no
global install, no version skew across machines or teammates.

1. Create a `tickets/` dir at the project's root (if you haven't).
2. Drop the `erg` binary into it. If you have a git-erg clone, the
   committed `tickets/erg` is the prebuilt Linux x86-64 binary — just copy
   it. From outside a clone, download it:

   ```bash
   curl -fsSL https://github.com/MinhHaDuong/git-erg/raw/2026-05-30/tickets/erg \
     -o tickets/erg && chmod +x tickets/erg
   ```

   The URL is pinned to the signed release tag `2026-05-30`. To get a newer
   version, find the latest tag at
   [github.com/MinhHaDuong/git-erg/tags](https://github.com/MinhHaDuong/git-erg/tags)
   and substitute it in the URL above.

   This committed `tickets/erg` is the *traveling* binary (Linux x86-64) — keep
   it as-is for hooks and CI. To also run `erg` locally on macOS, ARM, or Windows,
   build a *system* binary for your machine (clone this repo and `make build`, or
   ask your coding agent to) and put it on your PATH; don't overwrite `tickets/erg`.
   See **Binary policy** below.
3. Run `tickets/erg init` to unpack `.ergrc` and `AGENTS.md` and create
   `tickets/.claims/`: ID claims are required in every store. If the project
   already has tickets, init says so; run `tickets/erg migrate --claims tickets`
   and commit `tickets/.claims/` before the next step.
4. Run `tickets/erg install --hooks` to set up the pre-commit, pre-merge-commit
   and pre-push hooks,
   and (for AI agents) `tickets/erg install --inject-agents` to point your root
   `AGENTS.md` at `tickets/AGENTS.md`. Run `erg integration` for the full guide:
   setup, the long-form ticket conventions (ID claims, ID-collision recovery and
   its rename scope) and the handoff-document template.
5. Optional: write your own project-specific ticket lore -- local CI job names,
   helper scripts, past incidents -- into `tickets/LOCAL.md`. erg never writes,
   reads or upgrades that file, and `erg check` ignores it. Keep it out of
   `tickets/AGENTS.md`: that one is an erg asset, it is re-read at the start of
   every agent session, and editing it costs you every later upgrade of it.

**No prebuilt binary for your platform? You don't need one.** The text-files path
is fully functional without `erg`, and a `grep`-based pre-commit hook validates
tickets without the binary. Why the binary ships is in **Binary policy** below;
build and CI mechanics are in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Quick start (with the `erg` binary)

The zero-install demo at the top creates and queries tickets with stock POSIX
tools. The `erg` binary adds validation and structured queries over the same
files:

```bash
# Create a new ticket
tickets/erg new "Add authentication flow"
# → CREATED 0001-add-authentication-flow.erg

# Validate a single ticket (validate takes file paths, not IDs)
tickets/erg validate tickets/0001-add-authentication-flow.erg

# Or validate the whole store at once
tickets/erg check tickets/

# List ready tickets
tickets/erg ready
```

## Managing dependencies

Add `Blocked-by:` lines to a ticket header to encode dependencies; `tickets/erg
close ID REASON` clears them from dependents automatically (otherwise you edit
the lines out by hand). Full semantics: `erg close --help` or
`design/erg-manual.md`.

## Syncing

`erg sync` aligns a clone with the binary vendored in the current project's
`origin`; it does not check the git-erg project for a newer version. To import
explicitly from git-erg, run `erg sync --upstream` and review or verify the
resulting `tickets/erg` before executing it. A binary older than `sync` has
`update` instead: `ERG_UPDATE_URL=https://github.com/MinhHaDuong/git-erg.git
tickets/erg update` imports the same way. `sync` always replaces that
project/CI artifact, never a system-native `erg` used to launch it. A store
from before ID claims fails `erg check` until migrated: first run
`tickets/erg migrate --claims tickets`. Then, on Linux x86-64, run
`tickets/erg init` to deliver embedded doc changes (on another platform, update
or rebuild the native system `erg` from the same reviewed git-erg revision,
then run `erg init`). Commit `tickets/.claims/` with the refreshed docs; each
clone then pulls and runs `erg install --hooks` once (after the migration: the
hooks reject commits in an unmigrated store). Details: `erg sync --help` or
`design/erg-manual.md`.

## Binary policy

`erg` ships as two binaries, by role:

- **Traveling binary** — committed at `tickets/erg`, always Linux x86-64. It rides
  in the repo so the same bytes run your hooks and CI/CD on the Linux boxes
  automation uses. One artifact for the whole team; nobody cross-compiles for the
  pipeline.
- **System binary** — on your PATH, built for your own architecture, for
  interactive use. On Linux x86-64 it's the same build as the traveling one (you
  can just run `tickets/erg`); on macOS, ARM, or Windows you build a native one —
  clone git-erg and `make build`, or ask your coding agent to — and run that
  locally. Either way, leave `tickets/erg` as the Linux binary: overwriting it with
  your architecture breaks the shared pipeline.

Both are caches of the source in `src/go/` — the authoritative artifact, which
lives in git-erg and is never copied into the projects that use erg. The committed
binary exists for boxes where Go is unavailable and the text-files path isn't
enough. Rationale: `design/audit-infrastructure-class.md`. Rebuild/refresh mechanics:
[`CONTRIBUTING.md`](CONTRIBUTING.md). Verification: below.

`erg version` reports which role the running binary is (`role: traveling` for a
path ending in `tickets/erg`, `role: system` otherwise), so you never have to
guess which copy you're looking at.

**Opt out of committing the binary.** Committing `tickets/erg` is the default —
one artifact runs everyone's hooks and CI. If you'd rather not vendor a binary
(e.g. every box has Go, or policy forbids committed binaries), add `tickets/erg`
to your `.gitignore`. Then there is no traveling copy: each machine builds its own
system binary (`make build`, or the curl install below) and that single copy on
your PATH does everything. The leverage against "which binary is this?" confusion
is this one-binary-on-disk opt-out, not an arch suffix — the traveling binary,
when committed, stays a single Linux x86-64 artifact for CI and agents.

## Verifying the binary

The committed `tickets/erg` is a convenience, but also a risk. Pick the trust model
that fits you — nobody should run binaries from the internet blindly.

### a/ Trust the maintainer; verify you got the right blob
Releases are signed. Import the key once, check the tag you pinned to, and confirm
the file's hash:

```bash
gpg --recv-keys 4A46C91E03B83B23   # from keys.openpgp.org (or: gpg --import signing-key.asc)
git verify-tag 2026-05-30          # confirms the maintainer signed this release
sha256sum tickets/erg              # compare against the hash that tag attests
```

Key fingerprint: `04E2 A281 FC44 DCA6 9C71  4A6A 4A46 C91E 03B8 3B23`
UID: `Minh Ha-Duong (git-erg signing) <minh.ha-duong@cnrs.fr>`

This proves the blob is the one the maintainer published — i.e., authenticity. If you
took a `main` build rather than a signed release, there's no tag to check — use **b/**
below.

### b/ Trust no one; have your AI verify
The source is small, single-package, and dependency-free, so it's genuinely
reviewable. Point a capable AI at `src/go/`, have it audit the code, then rebuild and
byte-compare:

```bash
make verify     # rebuilds tickets/erg from src/go/ and diffs it — expect: verify: PASS
```

Reviewable source beats an opaque blob. Needs Go, but no trust in the committed binary or the maintainer.

The full threat model — what we defend, against whom, and the repeatable check — is in
[`design/threat-model.md`](design/threat-model.md) and
[`design/red-team-checklist.md`](design/red-team-checklist.md).

## License

MIT. Copyright and permission notice (the full licence text; also recorded in
`CITATION.cff` as `license: MIT`):

```text
MIT License

Copyright (c) 2026 Minh Ha-Duong

Copyright (c) 2026 Minh Ha-Duong

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
