# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Status

This is a **newly initialized repository** with no source code committed yet. This file should be updated as the project evolves to reflect the actual codebase structure, conventions, and workflows.

---

## Git Workflow

### Branch Naming

- All AI-assisted development branches follow the pattern: `claude/<task-slug>-<session-id>`
- Never push to `main` or `master` directly without explicit permission
- Always develop on the designated feature branch for each task

### Pushing Changes

```bash
git push -u origin <branch-name>
```

If a push fails due to network errors, retry up to 4 times with exponential backoff:
- Wait 2s, retry
- Wait 4s, retry
- Wait 8s, retry
- Wait 16s, retry

A 403 error usually means the branch name doesn't match the expected pattern (must start with `claude/` and end with the correct session ID).

### Commit Messages

- Use clear, descriptive commit messages that explain *what* changed and *why*
- Prefer imperative mood: "Add feature X" not "Added feature X"
- Keep the subject line under 72 characters
- Reference issue numbers where applicable

---

## Development Principles

### Code Quality

- Write the minimum code needed to solve the problem — avoid over-engineering
- Don't add features, refactors, or "improvements" beyond what was asked
- Don't add docstrings, comments, or type annotations to code you didn't change
- Only add comments where the logic isn't self-evident
- Trust framework and internal code guarantees; only validate at system boundaries

### Security

- Never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities
- Don't commit secrets, credentials, or `.env` files
- Only validate user input and external API responses at system boundaries

### File Management

- Prefer editing existing files over creating new ones
- Do not create documentation files (*.md) unless explicitly requested
- Remove unused code entirely rather than leaving it commented out or renamed

---

## Project Setup (To Be Filled In)

As the project grows, update the following sections:

### Technology Stack

_Document languages, frameworks, and major libraries here._

### Directory Structure

_Document the key directories and their purposes here._

### Installing Dependencies

```bash
# Add the install command for this project
```

### Running the Development Server

```bash
# Add the dev server start command
```

### Running Tests

```bash
# Add the test command
```

### Building for Production

```bash
# Add the build command
```

### Linting and Formatting

```bash
# Add lint/format commands
```

---

## Code Conventions (To Be Filled In)

Document project-specific conventions here as they are established:

- **Naming**: _e.g., camelCase for variables, PascalCase for components_
- **File structure**: _e.g., one component per file_
- **Imports**: _e.g., absolute imports preferred_
- **Testing**: _e.g., co-locate test files, use Jest + Testing Library_

---

## Environment Variables (To Be Filled In)

List required environment variables and their purpose:

| Variable | Required | Description |
|----------|----------|-------------|
| _TBD_    | _TBD_    | _TBD_       |

---

## External Services and Integrations (To Be Filled In)

Document any external APIs, databases, or services the project depends on.

---

_Last updated: 2026-03-04 — Repository is empty; update this file as the project develops._
