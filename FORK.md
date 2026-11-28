# This fork

arosl/process_triage is a fork of [Dicklesworthstone/process_triage](https://github.com/Dicklesworthstone/process_triage), made for [arosl/agentic_coding_flywheel_setup](https://github.com/arosl/agentic_coding_flywheel_setup). That ACFS fork runs its coding agents in [herdr](https://herdr.dev) instead of tmux, and upstream's pt classes the herdr server as an abandoned process that is safe to kill. The fork follows upstream closely and carries only the changes below. Upstream is merged regularly, in a worktree (see "Merging upstream").

Last merge: upstream `main` at b4f44dc (committed 2026-11-27 22:10 -0500; v2.4.2 and 145 commits after it), merged in 40dd523 on 2026-11-28.

## Changes from upstream

| Change | Why | Commit |
|---|---|---|
| herdr is treated as a terminal multiplexer, like tmux and screen: its server is protected, and a herdr pane counts as a session signal | pt must never kill the server that runs every agent | 38c08b8; 40dd523 moved its session check onto upstream's fail-closed session analysis |
| `install.sh` defaults `OWNER` to arosl, and the `pt` wrapper's `pt update` reads the fork's releases | an install or an update would otherwise fetch upstream's build, which lacks the herdr change | d5d7065 |
| The version carries a `-herdr.N` suffix (`2.3.0-herdr.1`), and the installer's installed-version check keeps the suffix | it tells the fork's builds apart from upstream's; without the suffix the check never matches, and every run reinstalls | d5d7065 |
| CI's version-format check, and its installation test's `pt --version` check, accept that suffix | both checks accepted only `X.Y.Z` | 8e94674, 18fffbc |
| `.beads/` is no longer tracked, except its `.gitignore`, which ignores everything. The files stay on disk, and the fork's own work is tracked in this checkout's br. It is not part of a release. | ACFS's agents take reports on pt in this repo (the operator, 2026-10-14), and br writes the local user name and checkout path into every bead, while this fork is public | b643128 |
| A bare `pt update` runs the installer without `--verify` and warns that the release is unsigned; `pt update --verify` still requires a signature | the fork has no signing key (the operator, 2026-10-12), so a verified update refused every fork release | 83054a3; kept in 40dd523 on upstream's direct run of the downloaded installer |
| `release.yml`'s release notes take the install URL from `${{ github.repository }}`, show `--verify` only for a signed release, and say when a release is unsigned | the notes told readers to curl upstream's installer and to use a `--verify` that refuses the fork's releases | 2d3738b |
| Temporary musl build fix: `kernel_has_no_time_namespaces` in `action/prechecks.rs` compares `f_type` and `PROC_SUPER_MAGIC` as `u64`. Drop it once upstream builds for musl (bd-0phf). | upstream's comparison (5984a962) does not compile for musl, where `f_type` is `u64`, and the release needs the musl builds | e371115 |

## Releases

Push events don't start this fork's workflows. To release, tag `v<upstream version>-herdr.<N>` and start the release workflow on the tag: `gh workflow run release.yml --ref <tag> -f dry_run=false`. The version is in `VERSION`, `pt`, `crates/pt-core/Cargo.toml` and `Cargo.lock`.

Releases are unsigned: the fork has no signing key. A bare `pt update` installs them unverified, and `pt update --verify` refuses them. ACFS installs pt through this fork's `install.sh`, which it pins by hash.

| Release | Base |
|---|---|
| v2.3.0-herdr.1 | upstream's v2.3.0, plus the herdr, `OWNER`, version-suffix and CI changes above |
| v2.3.0-herdr.2 | v2.3.0-herdr.1, plus the local bead queue, the unsigned `pt update` and the release notes |
| v2.4.2-herdr.1 | tag only, no release: its release run failed on the musl builds (bd-0phf) |
| v2.4.2-herdr.2 | upstream `main` at b4f44dc (v2.4.2 and 145 commits after it), plus every change above, including the temporary musl build fix |

## Merging upstream

Merge in a worktree, never in the checkout where br runs: when upstream changes its bead files, the merge writes them over the local bead queue.

1. `git fetch upstream`, then `git worktree add --detach <scratch>/pt-sync main`, and in it `git merge --no-commit upstream/main`. Never rebase `main`.
2. Resolve each conflict so that the fork keeps exactly the changes in the table. Drop a change that upstream now has, and update the table. If the merge brought bead files in, run `git rm --cached -r --ignore-unmatch .beads ':!.beads/.gitignore'`.
3. Run the wrapper and installer tests (`bats test/pt_wrapper_mode.bats test/test_e2e_installer.bats`; the installer tests need a built pt-core in `PT_CORE_PATH`, as `test/test_helper/common.bash` says), commit the merge in the worktree, and in the main checkout run `git merge --ff-only <merge commit>`. Remove the worktree.
4. In ACFS, `checksums.yaml` pins this fork's `install.sh`. After any change to it, run ACFS's canonical checksum refresh (its `AGENTS.md`, "Verified Installer Checksum Discipline").
