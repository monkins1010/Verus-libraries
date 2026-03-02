# Contributing to Verus Libraries

Thank you for your interest in contributing to the Verus ecosystem! This document provides guidelines and information for contributors.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Adding Your Project to the Ecosystem](#adding-your-project-to-the-ecosystem)
- [Contributing Code](#contributing-code)
- [Contributing Documentation](#contributing-documentation)
- [Pull Request Process](#pull-request-process)
- [Style Guides](#style-guides)
- [Getting Help](#getting-help)

---

## Code of Conduct

This project adheres to a [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior in the [Verus Discord](https://discord.gg/veruscoin).

---

## How Can I Contribute?

### 1. Build Something from the Roadmap

Check the [ROADMAP.md](ROADMAP.md) for items marked 🔲 **Needed**. These are open for anyone to work on.

**Process:**
1. Open an issue in this repo declaring your intent (e.g., "Working on Python RPC Client")
2. Fork the appropriate repository (or create a new one if it's a new library)
3. Build, test, and document
4. Submit a PR (to the relevant repo) and link it to the issue here
5. Once merged, submit a PR to update the roadmap status

### 2. Write Documentation

Documentation is as valuable as code. Contributions include:
- RPC method documentation
- Getting started tutorials
- Integration guides
- Translations
- Fixing typos and improving clarity

### 3. Report Bugs

Found a bug in any Verus library?
- Check if it's already reported
- Open an issue on the **relevant repository** (not this one, unless it's about this repo's docs)
- Use the bug report template

### 4. Suggest Features

Have an idea?
- Open an issue on this repository with the `feature-request` label
- Describe the feature, its use case, and how it fits into the ecosystem

### 5. Review Pull Requests

Help review PRs across the [VerusCoin GitHub org](https://github.com/VerusCoin). Code review is essential and always appreciated.

---

## Adding Your Project to the Ecosystem

Building something with Verus? Get it listed in the [Ecosystem section](README.md#-ecosystem--community-projects) of the README.

### Steps:

1. **Fork this repository**
2. **Edit `README.md`** — Find the appropriate category table in the Ecosystem section
3. **Add your project row:**

```markdown
| My Project Name | Brief description of what it does | [GitHub](https://github.com/...) or [Website](https://...) | ✅ Live / 🚧 In Progress / 📋 Planned |
```

4. **Submit a Pull Request** with:
   - Title: `Ecosystem: Add [Project Name]`
   - Description: Brief overview of your project

### Guidelines for Ecosystem Listings:

- **Must be related to Verus** — Uses Verus blockchain, VerusID, or Verus libraries
- **Must have public code or a live product** — No vaporware
- **Include accurate status** — Be honest about whether it's live, in progress, or planned
- **Keep descriptions concise** — One sentence, under 80 characters
- **Link to the most useful resource** — GitHub repo, website, or documentation

### Don't See Your Category?

If your project doesn't fit existing categories, you can add a new one:

```markdown
### 🏷 Category Name
<!-- Add community [category] projects here -->
| Project | Description | Link | Status |
|---|---|---|---|
| Your Project | Description | [Link](url) | Status |
| *Your project here* | *Submit a PR to be listed* | — | — |
```

---

## Contributing Code

### Setting Up Your Development Environment

1. **Install Prerequisites:**
   - [Node.js](https://nodejs.org) (v18+) — for JavaScript/TypeScript libraries
   - [Rust](https://rustup.rs/) — for Rust libraries and WASM compilation
   - [Python 3.10+](https://python.org) — for Python libraries
   - [verusd](https://verus.io/wallet) — for integration testing

2. **Fork and Clone:**
   ```bash
   git clone https://github.com/YOUR-USERNAME/REPO-NAME.git
   cd REPO-NAME
   ```

3. **Create a Branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **Make Your Changes** — Following the style guides below

5. **Test:** Ensure all existing tests pass and add tests for new functionality

6. **Commit:** Use meaningful commit messages (see below)

7. **Push and Create a PR**

### Commit Message Format

```
type(scope): brief description

Longer description if needed.

Closes #123
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

**Examples:**
```
feat(rpc): add getcurrency method to Python client
fix(wasm): resolve memory leak in transaction signing
docs(readme): add Python SDK to library reference table
```

---

## Contributing Documentation

Documentation lives in two places:

1. **This repository** (`docs/` folder and `README.md`) — for ecosystem-level docs
2. **Individual library repos** — for library-specific API docs

### Writing Guidelines

- **Be concise** — Developers want answers, not essays
- **Show code** — Include working code examples
- **Multi-language** — When documenting RPC methods, include examples in cURL, JavaScript, Python, and Rust
- **Keep it current** — If the API changes, update the docs
- **Use templates** — Follow existing documentation patterns

### Documentation Templates

#### RPC Method Documentation
```markdown
## `methodname`

Description of what the method does.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `param1`  | string | Yes | What it is |
| `param2`  | number | No | What it is (default: 0) |

### Returns

\`\`\`json
{
  "field1": "description",
  "field2": 123
}
\`\`\`

### Examples

**cURL:**
\`\`\`bash
curl -X POST http://127.0.0.1:27486 \
  -d '{"method": "methodname", "params": ["value"]}'
\`\`\`

**JavaScript:**
\`\`\`javascript
const result = await client.methodname("value");
\`\`\`

**Python:**
\`\`\`python
result = client.methodname("value")
\`\`\`
```

---

## Pull Request Process

1. **Ensure your PR has a clear title and description**
2. **Link related issues** (use "Closes #123" in the description)
3. **All CI checks must pass** (if applicable)
4. **At least one maintainer review** is required for merging
5. **Keep PRs focused** — One feature/fix per PR
6. **Update documentation** if your change affects the public API

### PR Title Format

```
type(scope): description
```

Examples:
- `feat(python-sdk): initial Python RPC client implementation`
- `docs(roadmap): update WASM library status to in-progress`
- `fix(ts-primitives): correct type definition for VerusID`

---

## Style Guides

### JavaScript / TypeScript
- Use TypeScript for all new code
- Follow existing code style in the repo
- Use ESLint with the repo's configuration
- Prefer `async/await` over raw Promises
- Export clear types for all public APIs

### Rust
- Follow Rust standard conventions (`cargo fmt`, `cargo clippy`)
- Use meaningful type names
- Document public items with `///` doc comments
- Include examples in doc comments

### Python
- Follow PEP 8
- Use type hints everywhere
- Use dataclasses or Pydantic for structured data
- Include docstrings for all public functions/classes

### Documentation
- Use Markdown
- Use ATX-style headers (`#`, `##`, `###`)
- Include a table of contents for long documents
- Use code blocks with language tags for syntax highlighting

---

## Getting Help

- **Discord:** [discord.gg/veruscoin](https://discord.gg/veruscoin) — developer channels
- **GitHub Issues:** Open an issue on the relevant repo
- **This Repository:** Open an issue here for ecosystem-level questions

---

<p align="center">
  <em>Every contribution matters. Thank you for helping build the Verus ecosystem.</em>
</p>
