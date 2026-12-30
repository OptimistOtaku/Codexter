# File helper

Requires Python 3.10+, standard library only, and Git on PATH. Run the helper by its actual installed path. Git checks run read-only with optional locks disabled. It refuses to proceed if Git is missing or the workspace's repository status cannot be established.

## Commands

```text
python <skill-dir>/scripts/cleanup.py init --workspace <absolute-workspace> --run task-42
python <skill-dir>/scripts/cleanup.py plan --workspace <absolute-workspace> --run task-42 --keep temp/repro
python <skill-dir>/scripts/cleanup.py apply --workspace <absolute-workspace> --run task-42 --plan <plan-id>
```

`init` refuses an existing run directory. It creates the ownership manifest and empty `temp`, `cache`, `evidence`, `plans`, and `receipts` directories. No existing material is adopted. A run ID is 1–64 ASCII letters/digits/hyphens/underscores, starting with a letter/digit.

`plan` reads only the run and writes a new JSON plan under `plans/`. It deletes nothing. `--keep` is repeatable, literal and run-relative; it accepts only a path inside `temp/` or `cache/`, including either whole root. A keep covers descendants, and keeps used in any plan remain in the manifest for future plans. To remove a keep requires manual review/edit of the manifest; the CLI never clears retention rules. Default preservation includes Git-tracked files and protected names such as `.git`, `.env*`, credentials, evidence, outputs, plans and receipts.

`apply` takes the returned hexadecimal plan ID, not an arbitrary path. It recomputes the complete disposable-tree inventory, file hashes, identities and Git protection before any deletion. Added/deleted/modified files or changed retention rules invalidate the plan. A plan digest detects accidental/tampered edits; it is not a signature or protection from someone who can rewrite the entire workspace. Never edit a plan to add deletion targets.

Links, Windows reparse points/junctions, nested repositories and special files are blockers. Hard-linked files are blockers too. The helper never follows them. Protected ordinary files/directories stay in place. No recursive delete is used: individual validated files are unlinked and only then are validated empty directories removed. The `temp/` and `cache/` roots stay available.

Evidence, manifests, plans and receipts are retained with no automatic pruning. stdout reports only counts, logical file bytes and report locations. Receipts record deleted paths and per-path failures; do not publish local reports without reviewing paths and diagnostics. Logical bytes are file lengths, not physical disk-space gain or RAM saved.

Stop all writers before plan/apply. This is a cleanup helper for a trusted quiescent workspace, not an adversarial filesystem sandbox. It rechecks paths before each mutation, but cannot eliminate every OS-level time-of-check/time-of-use race on all supported platforms.

## Failure and recovery

Validation errors exit `2` without deletion. A filesystem failure during apply may leave partial deletion; exit `1` and a receipt report exactly what succeeded. Already-applied plans return their existing receipt, preventing replay from re-deleting recreated files. Use a new plan for new scratch data. An unexpectedly missing/tampered receipt is not proof of completion.

Nothing touches old unregistered scratch files, shared caches or other runs. Review those separately using creation records. Do not move important material into this helper's disposable trees to bypass its scope.

## Optional Codex home maintenance

For explicitly requested home maintenance, run the separate `codex-home`
command. Close other Codex sessions and stop writers before preview and apply.
The command uses `CODEX_HOME` when set, otherwise `~/.codex`. An explicit
`--codex-dir` overrides that location. The directory must contain a regular
`config.toml` and a real `sessions/` directory. Filesystem roots, symbolic links
and Windows reparse points (including junctions) are refused as home paths.

```text
python <skill-dir>/scripts/cleanup.py codex-home --max-age-days 7
python <skill-dir>/scripts/cleanup.py codex-home --apply <returned-plan-id>
```

Preview is the default (`--dry-run` is also accepted). The retention period
must be finite and non-negative. Eligibility is limited to:

- Directories named `git-` followed by six ASCII alphanumeric characters
  directly under `.tmp/`, matching Codex's temporary Git artifacts.
- Regular shell snapshot files named `<uuid>.<numeric-timestamp>.sh` directly
  under `shell_snapshots/`.
- Every descendant of an eligible directory must be old enough, readable,
  on the same filesystem and free of links, special files and protected names.
  Git-tracked entries protect the whole candidate, including files staged
  after preview. Preview and apply both require successful Git inspection.
  A single blocker preserves the whole candidate.

All entries under `tmp/` and unrecognized entries under the other categories
are reported and preserved. The naming conventions identify candidate artifacts,
so review their contents and confirm they are disposable before applying.

Open the JSON file at the returned `report` path. It lists each candidate,
its individual files and directories, fingerprints, retention period and skipped
entries. Apply requires that saved plan ID and uses its original retention period.
Plans and receipts are stored under `codexter-home-maintenance/` in the selected
Codex home. Apply checks each candidate against the saved snapshot and records
changed candidates, deletion failures, deleted files and removed directories
in the receipt. Directories are removed only when empty.

If a candidate changes or a deletion fails, inspect the receipt and create a
new preview after resolving the cause. An existing receipt prevents replaying
the same plan. Filesystem checks cannot make concurrent external writes and
deletions atomic, so keep writers stopped throughout maintenance.

## Optional Git worktree maintenance

Use this separate command for explicitly requested Git maintenance. Stop work
in the relevant checkouts first. Preview lists protected and unknown worktrees.
Only paths explicitly marked finished by the operator are eligible for removal.

```text
python <skill-dir>/scripts/cleanup.py worktrees --repo <repo> --base main --finished <absolute-worktree-path>
python <skill-dir>/scripts/cleanup.py worktrees --repo <repo> --apply <returned-plan-id>
```

Repeat `--finished` for each checkout whose task is complete and whose local
files are disposable. Omit it for an inventory-only preview. Review the JSON
report at the returned path before applying. The plan binds each eligible
path, branch, commit and directory identity to the repository and base commit.
Plans and receipts are kept in `codexter-worktree-maintenance/` under Git's
common metadata directory.

The primary checkout, selected checkout, checkout containing the current
directory, base branch, locked, detached, missing and unreadable worktrees
are protected. A candidate must belong to the same repository, be merged
into the local base branch and have no modified, untracked or ignored files.
Worktrees with assume-unchanged or skip-worktree index entries are preserved
because Git status can hide edits to those files, including in sparse checkouts.
Apply repeats these checks immediately before Git's normal worktree removal.
It records changed or failed candidates in the receipt. Repository-wide
pruning is outside this command's scope. An existing receipt prevents replay.
Keep writers stopped throughout maintenance.
