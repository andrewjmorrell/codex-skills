# AGENTS.md

This file provides guidance to Codex when working with code in this repository.

## Repository Purpose

This repository stores custom Codex skills, commands, and agents for streamlining development workflows.

## Structure

```
skills/      Skill definitions (SKILL.md with metadata and trigger descriptions)
commands/    Command workflows (step-by-step instructions Codex follows)
agents/      Agent definitions (specialized reviewers for code_check)
```

**Commands vs Skills**: A command file (e.g., `commands/foo.md`) contains the complete execution steps. Its corresponding skill file (e.g., `skills/foo/SKILL.md`) contains metadata and a human-readable summary used for skill discovery and matching.

## Skills

- **code_check** — Multi-agent code review on branch changes (11 agents: 6 general + 5 platform-specific)
- **commit_work** — Commit uncommitted changes with an auto-generated message
- **commit_push** — Commit and push (uses commit_work, then pushes)
- **pr_summary** — Generate a PR-ready summary of branch changes
- **pwd_branch** — Print current working directory and branch
- **start_branch** — Create a new branch and worktree from an up-to-date base branch
- **start_ticket** — Start work on a Jira ticket (fetch details, create branch and worktree)
- **process-ticket** — Jira-to-PR automation (requires env vars: `JIRA_CLOUD_ID`, `GITHUB_REPO_OWNER`, `GITHUB_REPO_NAME`)

## Conventions for Adding New Skills/Commands

- Command filenames should match their skill directory name (e.g., `commands/foo.md` pairs with `skills/foo/SKILL.md`)
- SKILL.md files must include YAML frontmatter with `name`, `description`, and `version`
- Command files should include error handling instructions (stop on failure, report which step failed)
