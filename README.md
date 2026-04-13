# Codex Skills

A collection of custom skills, commands, and agents for [Codex](https://openai.com/codex) that automate the repetitive parts of everyday development workflows.

## Why this exists

Most development work follows the same pattern: pick up a ticket, create a branch, write code, review it, commit, push, open a PR. Each step is straightforward on its own, but strung together across a full day they add up to a surprising amount of context switching and mechanical overhead. These skills encode those workflows into repeatable commands that Codex can execute end-to-end, so you can stay focused on the actual problem you're solving.

The other motivation is consistency. Code reviews catch different things depending on who's reviewing and how much time they have. The `code_check` skill runs the same thorough, multi-agent review every time — checking for bugs, test gaps, silent failures, comment accuracy, type design, and platform-specific pitfalls — without the variance that comes from doing it manually.

## Installation

Install directly from the Codex marketplace:

```
/install-marketplace andrewjmorrell/codex-skills
```

Or install individual skills by browsing the marketplace in Codex:

1. Run `/marketplace` to open the marketplace browser
2. Search for `codex-skills` or browse by category
3. Select the skills you want to install

After installation, the skills are available as slash commands in any project.

## Skills

### Development workflow

| Skill | Description |
|-------|-------------|
| `start_ticket` | Pick up a Jira ticket, create a branch and worktree, ready to develop |
| `start_branch` | Create a new branch and worktree from an up-to-date base branch |
| `commit_work` | Stage and commit changes with an auto-generated commit message |
| `commit_push` | Commit and push in one step |
| `pr_summary` | Generate a PR description from the branch diff |
| `process_ticket` | Full ticket lifecycle: find a Jira ticket, branch, solve, commit, push, open PR, update Jira |
| `pwd_branch` | Print the current working directory and branch |

### Code quality

| Skill | Description |
|-------|-------------|
| `code_check` | Multi-agent code review on branch changes |

`code_check` runs up to twelve specialized agents in parallel, each focused on a different dimension of code quality:

**General agents** (run on every project):
- **code-reviewer** — bugs, security vulnerabilities, AGENTS.md compliance
- **code-simplifier** — clarity, redundancy, maintainability
- **test-analyzer** — test coverage gaps and test quality
- **comment-analyzer** — comment accuracy and long-term value
- **silent-failure-hunter** — swallowed errors, empty catches, hidden failures
- **type-design-analyzer** — type invariants, encapsulation, enforcement
- **documentation-reviewer** — missing, stale, or inaccurate documentation (README, API docs, changelogs, migration guides)

**Platform agents** (auto-detected from file types):
- **android-reviewer** — Kotlin idioms, Jetpack Compose best practices
- **ios-reviewer** — Swift idioms, SwiftUI best practices
- **react-native-reviewer** — React Native patterns, bridge performance, navigation
- **flutter-reviewer** — Dart idioms, Flutter widget lifecycle and rebuild optimization
- **web-reviewer** — Accessibility, web performance, framework patterns (React/Next.js/Vue/Svelte/Angular), security

## Usage

Once installed, skills are invoked as Codex slash commands:

```
/start_ticket                        # Pick up a Jira ticket and set up a worktree
/start_branch my-feature             # Create a branch and worktree
/code_check                          # Full multi-agent review of branch changes
/code_check android errors           # Only Android + error handling review
/commit_work                         # Commit with auto-generated message
/commit_push                         # Commit and push
/pr_summary                          # Generate a PR description
/process_ticket                      # Full ticket-to-PR automation
```

## Requirements

Some skills depend on external tools and environment variables:

- **Git** and **GitHub CLI** (`gh`) — used for all branch, commit, and PR operations
- **Jira** — `start_ticket` and `process_ticket` require the Atlassian MCP plugin and `JIRA_CLOUD_ID` environment variable
- **`GITHUB_REPO_OWNER`** and **`GITHUB_REPO_NAME`** — required by `process_ticket`

## Repository structure

```
skills/      Skill definitions (SKILL.md with metadata and trigger descriptions)
commands/    Command workflows (step-by-step instructions Codex follows)
agents/      Agent definitions (general + platform-specific reviewers)
```

Each skill has two files:
- A **SKILL.md** in `skills/{name}/` — metadata and trigger description (when the skill activates)
- A **command file** in `commands/` — the full step-by-step workflow Codex follows
