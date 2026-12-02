---
name: pull-all
description: "Pull all workspace repositories and automatically merge conflict-free changes using their existing upstreams."
agent: agent
---

Read [Workspace Git](../skills/workspace-git/SKILL.md) and execute **Pull mode**.
This command requests the operation for the current workspace. Honor explicit
repository limits, merge conflict-free changes, preserve local work and report
every updated repository, actual conflict or prerequisite error.
