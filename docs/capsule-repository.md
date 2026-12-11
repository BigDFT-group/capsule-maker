# Shared capsule repository

This page describes how the collaboration stores, versions, combines and
distributes capsules in **one Git repository**,
[BigDFT-group/capsules](https://github.com/BigDFT-group/capsules) (site:
<https://bigdft-group.github.io/capsules/>). It explains the model for readers
and gives agents a procedure they must follow when they consolidate new
versions.

> **Status: published.** Each part is marked **working** (Capsule-Maker supports
> it today), **prototype** (tested, not in Capsule-Maker) or **proposed** (needs
> new Capsule-Maker development).

## Three objects

| Object | What it is | Status |
| --- | --- | --- |
| Capsule snapshot | The directory described in [the format](format.md): `manifest.json`, `SUMMARY.md`, procedures, evidence, tests | working |
| Lineage | The Git history of one capsule: each approved snapshot is one commit, each released version one tag | working ([Git-backed releases](git-releases.md)) |
| Release | One ZIP per tag: `README.md`, `release.json`, `capsule.bundle` (the lineage history), `capsule.zip` (the snapshot) | working |
| Index | `catalog.json` and review copies on branch `main`, pinning every release by tag, content ID and SHA-256 | working (repository tooling `tools/catalog.py`) |
| Umbrella | A lineage whose subdirectories are other capsules, composed with git-subrepo | prototype; verification proposed |

## How knowledge is stored

![One repository: main holds the index, orphan lineage branches hold the capsules, tags have release ZIPs](images/capsule-repository-layout.svg)

- **`main` is the index.** `catalog.json` lists every version: name, kind
  (`focused`, `research`, `umbrella`, `demo`), tag, `capsule_id`, Git commit,
  archive SHA-256 and download URL. `capsules/<name>/<version>/` holds review
  copies of `manifest.json`, `SUMMARY.md`, `RECEIVING.md` and `release.json`,
  so a pull request shows the knowledge that changed. The archive sits next to
  them in a local clone but is ignored by Git.
- **Each lineage is an orphan branch** such as `osi2026-6a/main`, with the
  capsule files at its root. Orphan branches share no history, so the bundle in
  a release carries one lineage only.
- **A sibling line of work** starts a new branch at the parent commit, for
  example `osi2026-6a/portability-claude` from the `v1` commit.
- **Tags mark versions**: `<name>/<version>`, for example `osi2026-6a/v2` or
  `osi2026-6a/portability-claude/v1`. A version tag is a checkpoint that the
  owner wants to keep; not every approved commit needs one.
- **Each tag has one release ZIP**, produced by
  `capsule-maker release . --ref <branch>` and attached to the tag as a
  release asset. A receiver needs only that ZIP and
  `capsule-maker import-release`.
- **Releases are kept for checkpoints and for the latest state only.** Every
  version tag keeps its release. When the head of a lineage is an approved
  commit without a version tag, its ZIP is published as the rolling release
  `<name>/latest`, replaced at each new commit. The repository therefore holds
  one release per checkpoint plus at most one rolling release per lineage,
  not one release per commit.

One rule keeps the views aligned: **the parent declared in a manifest is the
capsule of its Git parent commit.** The tag points at the commit recorded in
`release.json` and `catalog.json`.

## How knowledge propagates

![Seven steps from fetching the parent to the catalog pull request](images/capsule-repository-propagation.svg)

Steps 1–3 only read the repository. Step 4 is a human decision. Steps 5–7
write to Git; the maintainer commits locally and every push needs the
project owner's approval.

Published versions are never rewritten. A mistake is corrected by a new
version whose correction records supersede the old records, which keeps the
correction history.

## Combining capsules

![Children change on their own lineages; the umbrella copies them with git subrepo pull](images/capsule-repository-umbrella.svg)

An **umbrella capsule** represents a research project together with the
focused capsules it needs (for example the 2CzPN research capsule with BigDFT
installation, T-CDFT and PySCF capsules). It follows the BigDFT-suite model:
each subdirectory is a git-subrepo whose `.gitrepo` file records the remote,
branch and child commit.

- `git subrepo clone <repo> <dir> -b <child>/main` adds a child;
  `git subrepo pull <dir>` takes its new version. Several children can be
  updated in one umbrella commit.
- Children change **only on their own lineage**, through
  `capsule-maker extend` and approval. Pushing capsule files from the umbrella
  to a child (`git subrepo push`) is forbidden: it bypasses approval and
  leaves the child failing verification.
- The umbrella release is self-contained: one ZIP with the copies, imported
  without fetching anything else. Receivers do not need git-subrepo.
- Submodules were considered; they store pointers only, so each child would
  have to be fetched separately.

### Prototype results

A local prototype composed `2czpn-vibronic` and `bigdft-runtime` into an
umbrella with git-subrepo 0.4.9 and tested Capsule-Maker 0.1.0a1 on it:

| Test | Result |
| --- | --- |
| Child copy in the umbrella, without its `.gitrepo` | passes `verify --integrity-only`: the copy is byte-exact |
| Child copy with its `.gitrepo` | rejected: *Unsafe or nonportable file path* |
| Umbrella root | rejected: no `manifest.json` |
| `capsule-maker release` of the umbrella branch | rejected because of `.gitrepo` |
| `git subrepo pull` of a new child commit | works; `.gitrepo` records the new commit |
| One umbrella commit touching two children, then `git subrepo push` | each child receives only its own files |
| The child after that push | fails verification: *Integrity failure* |

### Proposed format 1.2: components

Umbrellas need Capsule-Maker support before they can be released:

1. A manifest field `components: [{path, capsule_id, manifest_sha256}]`. The
   umbrella inventory excludes those directories; each is verified as a
   capsule on its own, recursively, and its recomputed content ID must equal
   the declared one. The copy may duplicate bytes but never the identity.
2. Snapshots, imports and releases ignore `.gitrepo` files.
3. Size and file limits apply per component, with a global cap.
4. `inspect` and `resume` show the component tree.

Merging the knowledge records of two capsules into one remains a separate
question. Composition covers the planned T-CDFT exercise without it.

## Procedure for agents

An agent consolidating capsules must follow these rules. They are repeated in
the repository's `AGENTS.md`.

### Invariants

1. One lineage branch per capsule line. Its root holds exactly one capsule
   snapshot; every commit is an approved snapshot and nothing else.
2. A new version is a child commit of the previous version on the same
   branch. A different line of work is a new branch from the parent commit.
3. The manifest parent equals the `capsule_id` of the Git parent commit.
4. Version tags and their releases are never moved, deleted or rewritten.
   The only exception is the rolling `<name>/latest` tag and release, which
   are replaced when the lineage head moves. No force push, no rebase of a
   lineage branch.
5. Approval is a human act. An agent never runs `capsule-maker approve` on
   someone's behalf and never edits a manifest's `review` field.
6. Umbrellas only `git subrepo clone` and `pull`. Never `git subrepo push`
   capsule files and never edit files inside a component directory.
7. `main` changes only through `tools/catalog.py add` and documentation edits.
8. Nothing is pushed, tagged remotely or uploaded without the project owner's
   explicit approval for that action.

### New version of an existing capsule

```sh
python3 tools/catalog.py fetch osi2026-6a@v2
capsule-maker import-release capsules/osi2026-6a/v2/release.zip work/parent
capsule-maker verify --integrity-only work/parent
# work, record knowledge in the memory backend, then
capsule-maker extend --goal "..." work/parent memory.json work/child
# stop here: a person inspects work/child and runs capsule-maker approve
git worktree add ../lineage osi2026-6a/main
# replace the worktree content with exactly the approved snapshot
git -C ../lineage add -A && git -C ../lineage commit -m "Extend osi2026-6a v2: <what changed>"
rm -rf /tmp/check && mkdir /tmp/check              # verify the committed tree,
git archive osi2026-6a/main | tar -x -C /tmp/check  # not the checkout (.git)
capsule-maker verify --integrity-only /tmp/check    # must pass before tagging
git tag osi2026-6a/v3 osi2026-6a/main
capsule-maker release . --ref osi2026-6a/main --output /tmp/osi2026-6a-v3.zip
python3 tools/catalog.py add osi2026-6a v3 /tmp/osi2026-6a-v3.zip --kind research --source "..."
python3 tools/catalog.py check                      # must report 0 errors
```

### Checks before any commit or push

| Before | Check |
| --- | --- |
| committing on a lineage | the snapshot is approved and passes `verify --integrity-only` before it is copied in |
| tagging (tree) | the committed tree, exported with `git archive`, passes `verify --integrity-only` |
| tagging | the tag name is new; the commit's manifest parent is the previous version's `capsule_id` |
| a catalog commit | `tools/catalog.py check` reports 0 errors; review copies match the archive |
| an umbrella commit | `git subrepo status` shows each component at a catalogued child commit |
| any push | the owner approved this push; list the branches and tags it will create |

### Forbidden

- `git push --force`, deleting or moving version tags, rebasing lineage branches
  (only `<name>/latest` moves).
- Committing unapproved snapshots, or approving on someone else's behalf.
- `git subrepo push` from an umbrella, or editing files under a component.
- Committing an archive to Git; archives are release assets.
- Running bundled code during inspection; `verify --trust-code` only after a
  person has read the tests.
