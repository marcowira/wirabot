# CLAUDE.md — wirabot

This file documents the repository structure, development workflows, and conventions for AI assistants (Claude Code and similar tools) working in this codebase.

## Repository Overview

**Project**: wirabot
**Owner**: marcowira
**Remote**: `http://local_proxy@127.0.0.1:36014/git/marcowira/wirabot`
**Status**: Initial setup — no source code committed yet.

This file should be updated as the project grows.

---

## Git Configuration

- Commits are **GPG-signed** via SSH key (`/home/claude/.ssh/commit_signing_key.pub`)
- Signing is enforced: never use `--no-gpg-sign` or `--no-verify`
- Git user: Claude <noreply@anthropic.com>

### Branch Conventions

- Feature branches follow the pattern `claude/<description>-<session-id>`
- Always develop on the designated branch; never push directly to `main` without explicit permission
- Push with tracking: `git push -u origin <branch-name>`

### Commit Style

- Use clear, imperative commit messages (e.g., `Add authentication module`, `Fix null pointer in parser`)
- One logical change per commit
- Do not amend published commits; create new ones instead

---

## Development Workflow

> **Note:** The following sections are placeholders. Update them once the project stack is established.

### Setup

```bash
# Clone and install dependencies (update once stack is known)
git clone <repo-url>
cd wirabot
# e.g., npm install  /  pip install -r requirements.txt  /  cargo build
```

### Running the Project

```bash
# Update this section with the actual start command
# e.g., npm run dev  /  python main.py  /  cargo run
```

### Running Tests

```bash
# Update this section with the actual test command
# e.g., npm test  /  pytest  /  cargo test
```

### Building for Production

```bash
# Update this section with the actual build command
# e.g., npm run build  /  docker build .
```

---

## Codebase Structure

> To be filled in once source files exist.

```
wirabot/
├── CLAUDE.md          # This file
├── README.md          # (to be created) Human-facing project documentation
└── .git/              # Git internals
```

---

## Conventions for AI Assistants

### General Rules

1. **Read before editing**: Always read a file before modifying it.
2. **Minimal changes**: Only change what is directly requested or clearly necessary. Do not refactor unrelated code.
3. **No speculative additions**: Do not add features, error handling, or abstractions that were not asked for.
4. **Security first**: Never introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities.
5. **No secrets in code**: Do not commit `.env` files, API keys, tokens, or credentials.

### Git Operations

- Always work on the designated `claude/` branch.
- Confirm before any destructive git operation (`reset --hard`, `push --force`, `branch -D`).
- If a push fails due to network errors, retry up to 4 times with exponential backoff: 2s → 4s → 8s → 16s.
- Do not push to `main`/`master` unless explicitly authorized.

### File Editing

- Prefer `Edit` over full rewrites.
- Use `Write` only for new files or complete rewrites.
- Do not create documentation files (`.md`) unless explicitly requested.
- Keep solutions simple; three similar lines of code is better than a premature abstraction.

### Testing

- Run existing tests after making changes.
- Do not mark a task complete if tests are failing.
- Do not skip hooks (`--no-verify`) to force a commit through.

---

## Environment Variables

> To be documented once the project stack is established.

| Variable | Description | Required |
|----------|-------------|----------|
| _(none yet)_ | | |

---

## Dependencies

> To be documented once `package.json` / `requirements.txt` / equivalent is added.

---

## CI/CD

> To be documented once workflows are configured.

---

*Last updated: 2026-03-02. Update this file whenever the project structure, conventions, or workflows change significantly.*
