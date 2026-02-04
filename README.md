# Claude Code Git Flow

A standardized Git workflow for Claude Code that ensures clean, professional commit messages.

## Overview

This repository contains Claude Code commands and agents that automate the Git commit workflow while maintaining high-quality commit message standards.

## Components

### `/commit-push` Command

A slash command that orchestrates the entire commit-push workflow:

1. Launches the commit-message-standardizer agent
2. Executes `git add` and `git commit` with the generated message
3. Pushes changes to remote

**Usage:** Type `/commit-push` in Claude Code after making changes.

### `commit-message-standardizer` Agent

A specialized agent that:

- Runs pre-commit validation (lint & build)
- Analyzes staged changes via `git status` and `git diff`
- Generates standardized commit messages following best practices
- Ensures messages are clean (no AI attribution, emojis, or generic text)

## Installation

Copy the `.claude` directory to your project root:

```bash
cp -r .claude /path/to/your/project/
```

Or add this repository as a submodule:

```bash
git submodule add git@github.com:alexismunoz1/cc-git-flow.git .claude-git-flow
cp -r .claude-git-flow/.claude .
```

## Commit Message Standards

### Approved Action Verbs

| Verb | Usage |
|------|-------|
| `add` | New features, files, dependencies |
| `fix` | Bug fixes and corrections |
| `change` | Modifications to existing functionality |
| `update` | Dependencies, docs, configurations |
| `refactor` | Code restructuring (no behavior change) |
| `improve` | Performance, UX, code quality enhancements |
| `remove` / `delete` | Removing code, files, or features |
| `rename` | Renaming files, variables, functions |
| `move` | Relocating files or code |

### Message Format

```
<verb> <concise description>

[Optional: Detailed explanation if needed]
```

### Prohibited Content

- AI attribution (Co-Authored-By, Generated with Claude, etc.)
- Emojis
- Generic messages ("update files", "misc changes", "WIP")
- Personal pronouns ("I added", "we fixed")

## Customization

### Pre-commit Validation

By default, the agent runs `pnpm lint` and `pnpm build` before generating commit messages. Modify the agent file to match your project's commands:

```markdown
# In .claude/agents/commit-message-standardizer.md

1. **CRITICAL: Pre-commit validation**
   a. Run `npm run lint` to verify code style
   b. Run `npm run build` to ensure project builds
```

## License

MIT
