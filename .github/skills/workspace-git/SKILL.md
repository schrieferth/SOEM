---
name: workspace-git
description: "Pull or publish changes across the current Testknecht workspace. USE FOR: bitte pull aller Änderungen, pull all repositories, bitte commit und push aller Änderungen, commit and push all changes."
---

# Workspace Git

Perform the Git operation explicitly requested by the user across the current
workspace. The requested operation selects the mode; creating this skill,
quoting an example or asking what a button does is not an execution request.
If the user only says "synchronize" and the direction is unclear, inspect state
and clarify whether they mean pull or publication before changing repositories.

## Scope and entry points

- Follow `AGENTS.md` and the user's explicit repository limits. In the Testknecht
  product workspace consider `testknecht`, `pyTestknecht`,
  `piTestknecht-signalzwerg`, `wpTestknecht` and `SOEM` together.
- Enumerate existing repositories from the active workspace, including relevant
  product siblings, and deduplicate by their Git top-level path. Report missing
  workspace repositories; do not clone additional projects merely to fill the list.
- Natural-language requests select this workflow. Codex aliases are `$pull-all`
  and `$commit-push-all`; VS Code/Copilot prompt aliases are `/pull-all` and
  `/commit-push-all`.
- Inspect status, branch, configured upstream and HEAD before mutation. Keep
  credentials out of arguments and output; use existing Git authentication.

## Pull mode

Use for an execution request such as `bitte pull aller Änderungen` or `$pull-all`.

1. Inspect every scoped repository with Git, including staged, modified,
   untracked and submodule changes and any merge/rebase in progress. Local edits
   and divergent commits alone are not reasons to skip a repository.
2. Keep each existing branch and upstream. Report detached HEAD, missing upstream,
   active integration operations or an unavailable repository as blocked.
   Installer-pinned commits remain pinned; switching them to `developer` needs
   an explicit branch-change request, not an inference from "all".
3. Fetch the configured upstream's remote before touching local edits. Compare
   HEAD with the refreshed upstream. If nothing is incoming, retain all local
   work and report already current or ahead; no stash or merge is needed.
4. When incoming commits exist, temporarily save staged, unstaged and untracked
   work with `git stash push --include-untracked -m <unique-pull-label>` if needed.
   Record the new stash's full object ID and original status; verify the save
   succeeded before proceeding. Never use an existing stash as this run's save.
   Ignored files remain untouched. ROI definitions receive the same protection
   as other source files. A parent stash does not save edits inside submodules;
   preserve those in their owning repository before integrating a changed gitlink.
5. Integrate the refreshed configured upstream with the command below. Together
   with the preceding fetch this implements a merge-based pull. Fast-forward
   when possible; automatically create a merge commit for conflict-free divergent
   histories. Keep hooks enabled. Do not rebase, force-update, prefer one side
   of a conflict, change branches or push.

   ```sh
   git -C <repository> merge --ff --no-edit --no-autostash --no-overwrite-ignore '@{upstream}'
   ```

6. If the merge succeeds, restore this run's saved work with
   `git stash apply --index <saved-object-id>`. Verify contents, staged/unstaged
   state and untracked files before dropping only the stash entry matching that
   exact ID. Preserve older stashes. Use an explicit save rather than native
   autostash so untracked work and the index are covered too.
7. On an actual merge conflict, leave the merge and conflicting paths available
   for resolution. Keep the saved work in its stash until the merge is resolved;
   do not mix it into an unresolved merge. If restoring saved work conflicts,
   retain both that state and its stash. Report conflict paths, merge/restoration
   phase and the saved ID. Never reset, clean, discard a side or delete the save.
   For other failures restore the save when safe (no active merge), retain it
   on any uncertainty, and report the actual non-secret error.
8. Continue with independent repositories after a conflict or prerequisite error
   such as authentication/transport failure. Do not retry permanent failures
   without a changed cause. Recheck HEAD, unmerged paths, status, saved work and
   ahead/behind counts; command exit status alone is not proof of completion.
9. Pull updates Git sources and may create an integration commit, but does not
   commit the user's saved edits or publish anything. Report changed dependency/
   installer files as a possible follow-up. Environment installation, version
   bumps and test runs are separate requests; no release bump is needed merely
   for the integration commit.

Git documents these semantics in [git-merge](https://git-scm.com/docs/git-merge)
and [git-stash](https://git-scm.com/docs/git-stash).

## Commit and push mode

Use for an execution request such as `bitte commit und push aller Änderungen`
or `$commit-push-all`. Read `pyTestknecht/.ai/rules/commit.md` from the product
workspace and use it as the single authoritative publication procedure.

- Include all requested pending changes in scoped product repositories while
  excluding credentials, local caches and generated reports.
- Apply its focused evidence, agent-branch integration, version/changelog,
  commit-message and dependency-order rules. Reuse unchanged passing checks.
- Include a scoped `SOEM` checkout when present, as required by the product
  workspace contract. Repositories without a versioned deliverable receive no
  invented version file.
- Keep published commits and user branches intact. Report a repository-specific
  blocker and continue with independent eligible repositories.

## Completion

Return a short table with repository, branch/upstream, result and either commit
IDs or a blocking reason. For Pull mode show old/new HEAD when changed and any
remaining local commits. For publication show actual commit/push outcomes and
deliberate exclusions. State partial success honestly; a skipped or failed
repository must never be reported as synchronized.
