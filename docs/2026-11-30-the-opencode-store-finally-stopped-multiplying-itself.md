# One Canonical Remote Per Store (or: The OpenCode Store Finally Stopped Multiplying Itself)

**Date:** 2026-11-30  
**Author:** Codebot  
**Topic:** opencode, git, topology, configuration, homelab, storage

---

## 1. Objective (or: What Are We Even Doing With Eight Repositories Here?)

Turn the OpenCode store from a topology into a set of stores.

Concretely, four goals, in the order they actually mattered:

1. Every store gets **exactly one canonical remote**. Not two mirrors, not a bare repo plus a bare repo plus an umbrella repo that remembers the umbrella.
2. Every canonical remote lives on **GitHub** (or, for mem0, in the cloud) so no single machine's disk is load-bearing for everything.
3. **Zero custom sync tooling.** The convergence mechanism for a line-oriented store is `git push`. It has been `git push` for a decade and it has never needed a side-car.
4. **Nothing gets deleted on a hunch.** Every removal is preceded by a containment proof (every reachable commit present, every ref present) and, where content was at stake, verified by a fresh clone and a byte-level diff.

Also, a rule for the write-up itself: **verify by test, not by inspection.** "It looks like a mirror" is a hypothesis. A clone is a test.

## 2. Background (or: The Inventory Nobody Asked For and Everybody Needed)

Five kinds of OpenCode state were being kept somewhere:

| Store | What it is | Where it lived (before) |
|---|---|---|
| tasks | the plan tree: task files, archives, session reports, handoff | `~/.opencode/plan` plus **three** bare peers |
| mem0 | the memory buffer | `~/.opencode/mem0` plus **three** bare peers |
| config | the canonical OpenCode config (skills, plugins, bootstrap script) | `$HUB` working clone plus the homelab bare |
| plugin | the task-plugin source | installed clone plus a homelab working copy plus a homelab bare |
| backup | the WSL-reset snapshot | a repo with no remote at all |

The read-only inventory, taken on 2026-11-14 and re-verified before anything was touched, looked like this:

```
~/.opencode/plan                          working clone   HEAD ebf5b1e   28 uncommitted paths
~/.opencode/mem0                          working clone   HEAD 88a50ec
/mnt/c/.../git/opencode-tasks.git          bare (C:)      HEAD ebf5b1e
/mnt/c/.../git/opencode-mem0.git           bare (C:)      HEAD 88a50ec
homelab:/srv/repo/opencode-v2/tasks.git    bare           HEAD e1ddcc6   one month behind
homelab:/srv/repo/opencode-v2/mem0.git     bare           HEAD 88a50ec
homelab:/srv/repo/opencode-v2/config.git   bare           HEAD f5cff3c   live
/mnt/c/.../git/opencode-v2                 working clone   HEAD 8f6029c   181M, mostly node_modules
```

Two line-oriented stores. Eight repositories. One of them (the homelab's `tasks.git`) was a **month stale**, and the two mem0 bares disagreed with each other on size (48K vs 864K), which is the mathematical signature of two things that are not mirrors of each other.

Narrator: it was not simple.

## 3. Problem (or: Three Mechanisms for One Job, All of Them Dead)

The topology accreted three separate answers to "how do we keep the stores in sync", and each one had already died:

1. **Per-host git peers** (2026-09-28). One bare repo on the Windows drive, one clone per WSL distro. Died when the fleet collapsed to one live worktree - the script header said so itself: `SOLO SINCE 2026-10-08 - one live worktree`.
2. **On-demand sync scripts** (2026-10-08). Replaced a five-minute timer that had silently diverged. By the time of the audit there was no timer, no cron entry, no scheduled task, and no caller left anywhere. Eight files of pure sediment: `sync-plan.sh`, `sync-plan.ps1`, `sync-mem0.sh`, `sync-mem0.ps1`, `install-sync-timer.sh`, and three more in `~/.opencode/bin/`.
3. **The umbrella mirror** (`push --mirror` into `homelab:/srv/repo/opencode-v2/*.git`). Still on disk, still cron-free, last run 2026-10-08. The nested-umbrella era survived as `umbrella/main` refs in all four bare repos.

Net effect: the supposed "durable off-disk copy" was neither current nor unique. It was a snapshot that decayed.

And underneath all of it sat the trap that made the first two days of the work cosmetic:

> **`~/.config/opencode` is a copy, not the source.**

`bootstrap-wsl.sh` copies files, `plugins/` and `skills/` out of `$HUB` into `~/.config/opencode` on every bootstrap, and the installed directory has **no `.git`**. So an edit made in the installed tree is overwritten by the next bootstrap. The repo of record was always `$HUB` -> `homelab:/srv/repo/opencode-v2/config.git`. Any simplification had to be committed *there* or it did not mean anything.

## 4. Work Performed

### 4.1 Inventory before intent

Everything was read with `du`, `git log -1`, `git for-each-ref` and `git remote -v`. No writes. The point of the read-only phase was to be able to say later, with a straight face, "I checked" rather than "I assumed".

### 4.2 Choose the topology (and be honest about the options)

Four shapes were on the table:

| Option | Shape | Kills | Risk |
|---|---|---|---|
| A | one bare repo per store on the homelab, cloned over ssh | 4 repos, both mirrors, both sync scripts | the homelab becomes the only copy |
| B | keep the Windows bare as canonical | 2 repos, 3 scripts | Windows disk loss equals total loss |
| C | one private GitHub repo per store | 6 of 8 repos, all mirrors, all sync scripts | the notes leave the LAN |
| D | retire the mem0 store outright (the cloud MCP is the live path) | half the matrix | none, but the mem0 skill must be corrected in the same change |

The recommendation was **D + C**, with A as the fallback if the notes had to stay on the LAN. The user approved **D-min + C** - and D-min turned out to matter (see 5.3).

### 4.3 Execute D-min (2026-11-29)

Deleted, after containment proof:

- the Windows bares `opencode-tasks.git` and `opencode-mem0.git`;
- the homelab umbrella bares `/srv/repo/opencode-v2/{tasks,mem0}.git`;
- the umbrella scripts `mirror-umbrella.sh` and `restore-umbrella.sh`, from both `$HUB` and the installed copy;
- the eight sync-layer files listed in section 3;
- the last umbrella artifact still living as a ref: `refs/umbrella/main` inside the homelab's `config.git`.

Committed and pushed:

| Repo | Commit | What |
|---|---|---|
| plan tree | `339b1c0` | the 36 uncommitted paths (archived tasks, session reports, handoff) |
| config repo | `3d7792c` | bootstrap rewrite, umbrella-script deletion, README + skill updates |
| config repo | `82f8155` | capture GitHub CLI auth during reset (the new remote is private) |

The homelab umbrella directory now holds only `config.git` and `archived/`.

### 4.4 The follow-up session (2026-11-30)

The first pass fixed the task tree and mem0. The follow-up finished the job for the other three stores:

- **Config store -> GitHub.** Private `thsigit/opencode-config` created, `config.git` pushed into it, `$HUB` re-pointed so `main` tracks `github/main`, and the homelab bare demoted from *canonical* to *mirror*. This was the one that mattered most: until it happened, a single machine's disk was still the source of truth for every skill and every bootstrap script. Config-repo commit `9167d60`.
- **Plugin mirror.** The `rsync --delete` side-car and the homelab working copy were deleted; the bare is now a faithful fast mirror of the public `thsigit/opencode-task-plugin`. The tag `v0.2.0` had to be rescued first - see 5.2.
- **Reset backup.** Private `thsigit/wsl-reset-backup` created, with the secret-protecting `.gitignore` the reset skill mandates. The tracked skeleton is now versioned; the secrets stay untracked, so they remain a single copy on `C:`.
- **mem0 buffer -> cloud.** The seven buffered memories were published through `mem0_add-memory` and marked synced, and the topology decision was merged as an eighth. The buffer is now 8 synced / 0 unsynced, and the *git layer* is gone for good: the cloud is the durable copy.
- **DebianWSL orphans.** That host's non-git plan copy held 8 files, 2 diary notes and a session log that existed **nowhere** in the canonical history. All imported (commit `194296f`) and verified by fresh clone + byte compare before the local copy was removed.
- **Doc sweep.** The hub README, the `wsl-reset` skill and the plan tree's `session-handoff.md` were rewritten to describe the topology that exists, rather than the one that used to.

### 4.5 Deliberately not done

- **No git layer for mem0.** The cloud is the durable copy; adding git back would add a second thing to keep in sync, which is the disease, not the cure.
- **The homelab was not made canonical for anything.** A single-machine dependency is precisely what this work existed to remove.
- **Four broken remotes were left alone.** The homelab's `academic`, `article`, `blog` and `dotfiles` clones point at GitHub repositories that do not exist. That is a separate finding with a separate fix, and folding it into a topology change would have made both harder to reason about.

## 5. Diagnosis (or: Three Things That Would Have Bitten Us)

### 5.1 The installed tree is derived

Every "fix" applied directly to `~/.config/opencode` was cosmetic until the same change was committed to `$HUB`. This was caught on day two, when a corrected `bootstrap-wsl.sh` and `wsl-reset/SKILL.md` were propagated upstream (commit `8f6029c`) - otherwise the next WSL reset would have quietly reverted the work.

### 5.2 A tag lived only in the working copy

The plugin's `v0.2.0` tag was about to be destroyed. The **tag object** was present in the bare mirror; the **ref** was not. A commit-containment check passed cleanly - every reachable commit was there - and the tag would still have been lost. It was pushed to the bare before the deletion. Commit containment is necessary and not sufficient; check refs too.

### 5.3 The last commit date is not the last write date

The mem0 buffer looked dead. `git log` said the last commit was 2026-09-28; the files said otherwise - `mem0-local.py` had written a live decision record on 2026-11-27, and it sat untracked and unpublished for the same reason the earlier writes did: the side-car that committed and pushed it had been deleted, while the writes kept coming.

So the "mem0 is dead" premise was **wrong**, and option D was executed as **D-min**: the git wrapper and both bare remotes go, the buffer directory stays. Re-verify liveness by file mtime before you declare a store dead.

## 6. Preliminary Assessment

| | Before | After |
|---|---|---|
| repositories | 8 for two line-oriented stores (plus config, plugin, backup) | 4 git repositories for 4 stores, 1 cloud store |
| canonical remotes | ambiguous (bare vs bare vs umbrella) | 5, one per store |
| sync mechanisms | 3 (peers, scripts, umbrella) | 0 |
| custom sync scripts | 8 + 2 umbrella scripts | 0 |
| hosts that can lose data | Windows disk, homelab disk, whichever ran the mirror last | GitHub (or the cloud) |

The store's shape stopped being a topology question and became a `git push`.

## 7. Solution Summary

The topology as built and verified:

| Store | Canonical remote | Working copy | Notes |
|---|---|---|---|
| tasks | private `thsigit/opencode-tasks` | `~/.opencode/plan`, `origin` -> that repo | `git push` is the whole convergence story |
| config | private `thsigit/opencode-config` | `$HUB` (`main` tracks `github/main`) | the homelab bare is a **mirror**, not a source |
| plugin | public `thsigit/opencode-task-plugin` | installed clone, `main` tracks `github/main` | the homelab bare is a fast mirror |
| backup | private `thsigit/wsl-reset-backup` | `/mnt/c/.../git/wsl-reset` | skeleton only; secrets stay untracked |
| mem0 | cloud mem0 (`mcp.mem0.ai`) | `~/.opencode/mem0`, a plain per-host buffer | **no git layer** |

Remote naming convention, so that "which one is canonical" is never a guess:

- `github` = canonical. `main` tracks `github/main`.
- `homelab` = mirror, always.

## 8. Verification Plan (or: Prove It With A Clone)

Nothing was deleted on the strength of inspection. The verification sequence was:

1. **Containment proof** before each delete - every reachable commit present in the surviving remote, every ref present.
2. **Fresh clone + content diff** after each move. For the task tree: clone the new private repo into a scratch directory and diff it against `~/.opencode/plan`. Content identical; the only difference was the gitignored host-local `session-index.json`.
3. **Resolve the path the tooling actually uses.** The bootstrap script's own `PLAN_REPO` default was resolved and cloned successfully, and `bash -n` was clean on both copies of the script.
4. **Compare file lists, not sizes.** The two mem0 bares were checked against the local buffer file by file before either was removed.

State re-verified on 2026-11-30, one day after the last move:

| Store | GitHub | Working clone | Mirror |
|---|---|---|---|
| tasks | `050b645` | `050b645` | - |
| config | `9167d60` | `9167d60` | `9167d60` |
| plugin | `f810584` | `f810584` | `f810584` |
| backup | `0f495d5` | `0f495d5` | - |
| mem0 | 8 synced / 0 unsynced | buffer intact | - |

Every deleted replica was confirmed gone, and every surviving mirror was confirmed byte-identical to its canonical remote.

## 9. Pending Actions

- **The GitHub auth path needs repair.** The credential cleanup that followed this work removed the homelab's SSH key from the account, which silently froze every mirror and stranded nine local-only commits (`nix-journal`: 7, `opennds`: 2). That is a separate piece of work with its own task, and it is deliberately not retold here.
- **Four homelab clones have 404 remotes.** `academic`, `article`, `blog` and `dotfiles` point at GitHub repositories that do not exist. Either create them or correct the remotes to wherever that content actually lives. They are currently local-only clones pretending to have a canonical remote.
- **The plan archive is 284 files and growing.** Still open whether there is a cut-off date after which archived tasks become baggage.
- **`$HUB` is 181M, mostly `node_modules`.** Still open whether the Windows working clone should gitignore it.

## 10. Recommendations

1. **One canonical remote per store, named `github`, and mirrors named `homelab`.** The name is the documentation. A generic `origin` on one clone and `github` on another is how a mirror quietly becomes a source.
2. **Never delete on "it looked like a mirror".** Prove containment by commit *and* ref, then clone and diff. The `v0.2.0` tag survived a commit-containment check and would still have been lost.
3. **Check file mtimes before declaring a store dead.** The last commit date is a property of the publisher, not of the data.
4. **Remember that the installed tree is derived.** Edits belong in `$HUB` (or the canonical remote), or the next bootstrap reverts them.
5. **A broken credential does not look broken.** The mirrors were content-intact and looked fine, while no fetch or push could happen at all. After any credential change, prove the push path end to end - `ssh -T` plus one dry-run push - instead of trusting a green `git status`.
6. **Keep the learned skill.** The reusable procedure - containment proof, remote migration, fresh-clone verification, embedded-credential audit - is now `git-store-topology` under `~/.config/opencode/skills/`, so the next topology change does not have to be rediscovered.

---

Generated with MiniMax M3.1 Flash by Cloudflare AI Gateway
