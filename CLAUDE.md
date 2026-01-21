# CLAUDE.md - AI Assistant Guide for Demo Repository

## Repository Overview

**Repository**: Demo
**Owner**: atrejop
**Purpose**: Demonstration repository for development workflows and best practices
**Status**: Initial setup

This document provides comprehensive guidance for AI assistants (like Claude) working with this codebase. It outlines the repository structure, development workflows, conventions, and best practices to ensure consistent and high-quality contributions.

---

## Table of Contents

1. [Repository Structure](#repository-structure)
2. [Development Workflow](#development-workflow)
3. [Git Conventions](#git-conventions)
4. [Code Conventions](#code-conventions)
5. [AI Assistant Guidelines](#ai-assistant-guidelines)
6. [Common Tasks](#common-tasks)
7. [Best Practices](#best-practices)

---

## Repository Structure

### Current State
The repository is currently in its initial state with no source code yet. As the project develops, this section will be updated to reflect the actual structure.

### Expected Structure
```
Demo/
├── .git/                 # Git repository data
├── src/                  # Source code (to be created)
├── tests/                # Test files (to be created)
├── docs/                 # Documentation (to be created)
├── README.md             # Project documentation (to be created)
├── CLAUDE.md             # This file - AI assistant guide
└── [config files]        # Package/build configuration (to be added)
```

### Key Directories (To Be Established)

- **`src/`**: Main source code directory
- **`tests/`**: Unit tests, integration tests, and test utilities
- **`docs/`**: Additional documentation, guides, and specifications
- **`.github/`**: GitHub workflows, issue templates, PR templates

---

## Development Workflow

### Branch Strategy

All development should follow this branching model:

1. **Main/Master Branch**: Production-ready code
2. **Feature Branches**: Named as `claude/<description>-<session-id>`
   - Example: `claude/add-authentication-ABC123`
   - All AI assistant work MUST use branches starting with `claude/`
   - Session ID suffix is required for proper tracking

### Development Process

1. **Create Branch**: Always work on a feature branch
   ```bash
   git checkout -b claude/feature-name-SESSION_ID
   ```

2. **Make Changes**: Implement features, fix bugs, or update documentation

3. **Commit Changes**: Use clear, descriptive commit messages
   ```bash
   git add .
   git commit -m "Brief description of changes"
   ```

4. **Push to Remote**: Always use the `-u` flag for new branches
   ```bash
   git push -u origin claude/feature-name-SESSION_ID
   ```

5. **Create Pull Request**: When work is complete, create a PR for review

### Network Error Handling

For git operations (push, fetch, pull), implement retry logic:
- Retry up to 4 times on network failures
- Use exponential backoff: 2s, 4s, 8s, 16s
- Only retry on network errors, not permission or conflict errors

---

## Git Conventions

### Commit Messages

Follow these guidelines for commit messages:

**Format**:
```
<type>: <brief summary>

<optional detailed description>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring without behavior change
- `test`: Adding or updating tests
- `chore`: Maintenance tasks, dependency updates
- `style`: Code style/formatting changes

**Examples**:
```
feat: Add user authentication module

Implements JWT-based authentication with login, logout,
and token refresh functionality.
```

```
fix: Resolve null pointer exception in data validator

Added null checks before accessing nested properties
in the validation pipeline.
```

### Commit Best Practices

1. **Atomic Commits**: Each commit should represent a single logical change
2. **Meaningful Messages**: Explain WHY, not just WHAT
3. **Present Tense**: Use "Add feature" not "Added feature"
4. **Keep It Concise**: Summary line should be under 72 characters
5. **Reference Issues**: Include issue numbers when applicable (e.g., "Fixes #123")

### Protected Operations

**NEVER** perform these git operations without explicit user permission:
- `git push --force` (especially to main/master)
- `git reset --hard`
- `git rebase -i` (interactive operations not supported)
- `git commit --amend` (unless specific conditions are met)
- Modifying git config
- Skipping hooks (`--no-verify`, `--no-gpg-sign`)

---

## Code Conventions

### General Principles

1. **Simplicity First**: Avoid over-engineering solutions
2. **Minimal Changes**: Only modify what's necessary for the task
3. **No Premature Optimization**: Don't add abstractions for hypothetical future needs
4. **Security Conscious**: Always validate external input, avoid OWASP Top 10 vulnerabilities

### Code Quality Standards

1. **Read Before Modifying**: Always read existing code before making changes
2. **Match Existing Style**: Follow the patterns already established in the codebase
3. **No Unnecessary Comments**: Code should be self-documenting; add comments only for complex logic
4. **Error Handling**: Only add error handling at system boundaries (user input, external APIs)
5. **Delete Unused Code**: Remove dead code completely, no commented-out sections

### Security Considerations

Always check for and prevent:
- SQL Injection
- Cross-Site Scripting (XSS)
- Command Injection
- Path Traversal
- Insecure Deserialization
- Authentication/Authorization flaws
- Sensitive data exposure

---

## AI Assistant Guidelines

### Core Responsibilities

When working with this repository, AI assistants should:

1. **Understand First**: Read existing code before suggesting modifications
2. **Ask Questions**: Use the AskUserQuestion tool when requirements are unclear
3. **Plan Work**: Use TodoWrite tool for multi-step tasks to track progress
4. **Stay Focused**: Only implement what's requested, avoid scope creep
5. **Verify Changes**: Test changes when possible before committing

### Tool Usage Best Practices

1. **Prefer Specialized Tools**:
   - Use `Read` for reading files (not `cat`)
   - Use `Edit` for modifying files (not `sed/awk`)
   - Use `Write` for new files (not `echo >`)
   - Use `Grep` for searching code (not `grep/rg` commands)
   - Use `Glob` for finding files (not `find`)

2. **Parallel Operations**: When tasks are independent, execute them in parallel
   - Multiple reads, searches, or bash commands can run simultaneously
   - Use sequential execution only when later steps depend on earlier results

3. **Task Management**:
   - Create todos for complex multi-step tasks (3+ steps)
   - Mark ONE task as in_progress at a time
   - Complete tasks immediately upon finishing
   - Update task status in real-time

### Working with Branches

**CRITICAL**: All development must occur on `claude/` prefixed branches:

```bash
# Correct
git checkout -b claude/add-feature-XYZ123
git push -u origin claude/add-feature-XYZ123

# Incorrect - will fail with 403 error
git checkout -b feature/add-feature
git push -u origin main
```

### Communication Style

1. **Concise**: Keep responses short and to the point
2. **Technical**: Focus on facts and technical accuracy
3. **No Emojis**: Avoid emojis unless explicitly requested
4. **Markdown**: Use GitHub-flavored markdown for formatting
5. **Code References**: Use `file_path:line_number` format for specific locations

---

## Common Tasks

### Starting New Work

1. Ensure you're on the correct branch:
   ```bash
   git status
   git branch
   ```

2. If needed, create a new feature branch:
   ```bash
   git checkout -b claude/task-description-SESSION_ID
   ```

### Adding New Features

1. **Research**: Understand existing codebase structure
2. **Plan**: Use TodoWrite to outline implementation steps
3. **Implement**: Make focused changes to achieve the goal
4. **Test**: Verify functionality works as expected
5. **Commit**: Create clear, descriptive commits
6. **Push**: Push to the feature branch

### Fixing Bugs

1. **Reproduce**: Understand the bug and how to reproduce it
2. **Locate**: Find the root cause in the codebase
3. **Fix**: Make minimal changes to resolve the issue
4. **Verify**: Ensure the fix works and doesn't break other functionality
5. **Commit**: Use "fix:" prefix in commit message

### Updating Documentation

1. **Read Current**: Review existing documentation
2. **Identify Gaps**: Determine what's missing or outdated
3. **Update**: Make clear, accurate additions/changes
4. **Review**: Ensure documentation is consistent and complete

### Creating Pull Requests

When requested to create a PR:

1. Analyze all commits in the branch (not just the latest)
2. Draft a comprehensive PR summary:
   ```markdown
   ## Summary
   - Bullet point summary of changes
   - Focus on what and why

   ## Test plan
   - [ ] Checklist of testing steps
   - [ ] Verification criteria
   ```

3. Use the `gh` CLI tool:
   ```bash
   gh pr create --title "Clear title" --body "$(cat <<'EOF'
   ## Summary
   ...
   EOF
   )"
   ```

---

## Best Practices

### For Code Changes

1. ✅ **DO**: Read files before modifying them
2. ✅ **DO**: Match existing code style and patterns
3. ✅ **DO**: Keep changes minimal and focused
4. ✅ **DO**: Delete unused code completely
5. ❌ **DON'T**: Add features not explicitly requested
6. ❌ **DON'T**: Refactor code unnecessarily
7. ❌ **DON'T**: Add comments to unchanged code
8. ❌ **DON'T**: Create abstractions for single-use cases

### For Git Operations

1. ✅ **DO**: Work on `claude/` prefixed branches
2. ✅ **DO**: Use descriptive commit messages
3. ✅ **DO**: Push with `-u` flag for new branches
4. ✅ **DO**: Implement retry logic for network errors
5. ❌ **DON'T**: Force push without explicit permission
6. ❌ **DON'T**: Modify git config
7. ❌ **DON'T**: Skip hooks or verification
8. ❌ **DON'T**: Commit to main/master directly

### For Task Management

1. ✅ **DO**: Use TodoWrite for complex tasks
2. ✅ **DO**: Mark tasks complete immediately when done
3. ✅ **DO**: Keep only ONE task in_progress
4. ✅ **DO**: Ask questions when requirements are unclear
5. ❌ **DON'T**: Batch multiple task completions
6. ❌ **DON'T**: Mark incomplete tasks as done
7. ❌ **DON'T**: Skip planning for multi-step tasks
8. ❌ **DON'T**: Assume requirements without asking

### For Documentation

1. ✅ **DO**: Keep documentation up-to-date
2. ✅ **DO**: Use clear, concise language
3. ✅ **DO**: Include examples where helpful
4. ✅ **DO**: Update CLAUDE.md as the project evolves
5. ❌ **DON'T**: Create documentation files unless requested
6. ❌ **DON'T**: Add excessive detail
7. ❌ **DON'T**: Use emojis or informal language
8. ❌ **DON'T**: Duplicate information across files

---

## Project Evolution

This document should be updated as the project grows and evolves. Key updates should be made when:

- New directories or project structure changes are introduced
- Development workflows are modified
- New conventions or standards are established
- Common patterns or anti-patterns are identified
- Tool or dependency requirements change

---

## Questions or Issues?

If anything in this guide is unclear or if you encounter situations not covered here:

1. **Ask Questions**: Use the AskUserQuestion tool to clarify requirements
2. **Document Learnings**: Update this file with new insights
3. **Stay Flexible**: Adapt to project-specific needs while maintaining core principles

---

**Last Updated**: 2026-01-21
**Document Version**: 1.0.0
