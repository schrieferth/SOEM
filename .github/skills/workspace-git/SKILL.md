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
   untracked and submodule changes and any merge/rebase in progress.
2. Leave a dirty repository unchanged and report the blocking paths. Saved
   ROI definitions are user source files and receive the same protection.
   Do not commit, stash, clean or reset them to make a pull pass.
3. Keep each existing branch and upstream. Report detached HEAD, missing upstream,
   active integration operations or an unavailable repository as blocked.
   Installer-pinned commits remain pinned; switching them to `developer` needs
   an explicit branch-change request, not an inference from "all".
4. For each eligible repository run `git -C <repository> pull --ff-only` using
   its configured upstream. Do not select one branch name for every repository,
   rebase local commits, create merge commits, force-update or push.
5. Continue with the remaining independent repositories if one is blocked or
   fails authentication, transport or fast-forward integration. Keep its exact
   non-secret diagnosis. Do not retry permanent failures without a changed cause.
6. Recheck HEAD, status and ahead/behind counts. Distinguish an updated checkout,
   one already current, and one with local commits ahead of its upstream.
   Ahead-only commits are retained and are not published by Pull mode.
7. Pull updates Git sources. Report changed dependency/installer files as a
   possible follow-up; environment installation, version bumps, test runs,
   commits and pushes are separate requests.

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
