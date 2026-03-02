# Using AI to Develop on Verus — Complete Guide

> How to effectively use AI assistants (ChatGPT, Claude, Copilot, Gemini, Cursor, etc.) to accelerate Verus blockchain development.

---

## Table of Contents

- [Why AI + Verus?](#why-ai--verus)
- [Quick Start: Context for Your AI](#quick-start-context-for-your-ai)
- [What AI Can Build (and How Well)](#what-ai-can-build-and-how-well)
- [Detailed Prompt Templates](#detailed-prompt-templates)
- [AI Development Workflows](#ai-development-workflows)
- [Best Practices](#best-practices)
- [Known Limitations](#known-limitations)
- [Contributing AI-Generated Code](#contributing-ai-generated-code)

---

## Why AI + Verus?

Verus has **strong protocol-level features** but a **young library ecosystem**. This is exactly where AI shines:

1. **Pattern translation** — Verus's RPC API follows standard JSON-RPC patterns. AI can port existing libraries (e.g., TypeScript → Python) with high accuracy.
2. **Documentation generation** — AI can read source code and generate API docs, tutorials, and examples.
3. **Boilerplate reduction** — Creating typed RPC clients, test suites, and SDK wrappers is repetitive work that AI handles well.
4. **Multi-language reach** — One developer with AI can produce libraries in 5+ languages instead of 1.

**The opportunity:** A single motivated developer using AI effectively could build more library coverage for Verus in a month than a team of 5 could in a quarter — if they know how to prompt correctly.

---

## Quick Start: Context for Your AI

Copy and paste this into your AI assistant at the start of a session:

```
I'm developing on the Verus blockchain. Here's what you need to know:

ABOUT VERUS:
- UTXO-based blockchain (Bitcoin/Zcash lineage, NOT Ethereum-style)
- All features (identity, currency, DeFi, privacy) are at the C++ daemon level
- Interaction is via JSON-RPC to the verusd daemon (port 27486)
- Has VerusID (decentralized identity), multi-currency, fractional reserve AMM, 
  zk-SNARK privacy, and PBaaS (launch your own blockchain)

KEY REPOSITORIES:
- Core daemon: https://github.com/VerusCoin/VerusCoin (C++)
- TS data types: https://github.com/VerusCoin/verus-typescript-primitives
- TS RPC client: https://github.com/VerusCoin/verusd-rpc-ts-client
- VerusID client: https://github.com/VerusCoin/verusid-ts-client
- Rust RPC server: https://github.com/VerusCoin/rust_verusd_rpc_server
- Light wallet backend: https://github.com/VerusCoin/lightwalletd
- Ethereum bridge: https://github.com/VerusCoin/Verus-Ethereum-Contracts

DEVELOPMENT PATTERNS:
- Libraries wrap JSON-RPC calls to verusd
- Mobile app signs transactions locally, sends raw TX to API server
- Web apps currently need a backend daemon; WASM library (needed) would enable 
  client-side crypto
- TypeScript primitives define the data structures all JS/TS libraries use

CURRENT TASK: [describe what you're building]
```

---

## What AI Can Build (and How Well)

### Excellent Fit (⭐⭐⭐⭐⭐)

| Task | Why It Works | How to Prompt |
|---|---|---|
| **Port RPC client to new language** | Mechanical translation with clear reference implementation | Feed it the TS client source + target language conventions |
| **Generate API documentation** | Pattern recognition from source code | Provide source, ask for structured docs with examples |
| **Write test suites** | Test patterns are highly repetitive | Give it the library + test framework, ask for comprehensive coverage |
| **Create code examples** | Simple RPC calls with typed responses | Describe the use case + RPC method |
| **Type definitions** | JSON → Types is straightforward | Provide JSON-RPC responses, ask for typed interfaces |
| **README/docs writing** | Technical writing from structured context | Provide key facts, ask for professional documentation |

### Good Fit (⭐⭐⭐⭐)

| Task | Notes |
|---|---|
| **Frontend components** | Provide the API + desired UI, AI generates React/Vue/Svelte components |
| **CLI tools** | Describe commands and behavior, AI generates the tool |
| **Data transformation** | Converting between Verus data formats |
| **Error handling** | Describe error scenarios, AI creates robust handling |

### Moderate Fit (⭐⭐⭐)

| Task | Notes |
|---|---|
| **WASM compilation** | AI can guide the process but may need iteration |
| **Cryptographic code** | AI can write it but must be carefully audited |
| **Protocol-level changes** | Requires deep C++ and consensus knowledge |
| **Security audits** | Useful for initial review but not a replacement for experts |

### Not Recommended for AI (⭐)

| Task | Why |
|---|---|
| **Consensus algorithm changes** | Too complex and risky |
| **Cryptographic primitive design** | Must be done by domain experts |
| **Private key handling** | Correctness is critical — use audited libraries |

---

## Detailed Prompt Templates

### Template 1: Port a Library to a New Language

```
TASK: Create a [TARGET LANGUAGE] RPC client for verusd

REFERENCE: Here is the complete TypeScript implementation:
[paste verusd-rpc-ts-client source files]

REQUIREMENTS:
1. Implement all RPC methods from the reference
2. Use [TARGET LANGUAGE] idioms and best practices
3. Strong typing for all requests and responses
4. Proper error handling (network errors, RPC errors, timeout)
5. Connection configuration (host, port, auth)
6. Async/concurrent support where the language supports it
7. Include comprehensive docstrings/comments
8. Include unit tests
9. Include a README with installation and usage examples
10. Package for the standard registry ([pip/cargo/go modules/nuget/maven])

STRUCTURE:
- src/ — main library code
- tests/ — test suite
- examples/ — usage examples
- README.md — documentation

Start by creating the project structure, then implement the core
RPC communication layer, then add all RPC methods.
```

### Template 2: Generate Documentation for an RPC Method

```
TASK: Generate complete documentation for the Verus RPC method: [METHOD]

SOURCE CODE (from verusd C++ source):
[paste the relevant C++ implementation]

EXISTING HELP TEXT:
[paste output of: ./verus help methodname]

GENERATE:
1. Method description (clear, concise)
2. Parameter table (name, type, required/optional, description, default)
3. Return value structure (documented JSON with field descriptions)
4. Code examples in:
   - cURL
   - JavaScript (using verusd-rpc-ts-client)
   - Python (using requests)
   - Rust (using reqwest)
5. Common use cases (2-3 scenarios)
6. Error scenarios and how to handle them
7. Related methods (what else a developer might need)

FORMAT: Clean Markdown, ready for a documentation site.
```

### Template 3: Build a VerusID Integration

```
TASK: Integrate VerusID login into a [FRAMEWORK] application

REFERENCE IMPLEMENTATIONS:
[paste relevant code from verusid-ts-client]
[paste relevant code from verus-login-consent-client]

THE LOGIN FLOW:
1. App generates a challenge/login consent request
2. User signs the request with their VerusID (via wallet)
3. App receives the signed response
4. App verifies the signature against the blockchain
5. App creates a session for the authenticated user

REQUIREMENTS:
1. Full implementation of the login flow above
2. Session management (JWT or session cookies)
3. Middleware for protected routes
4. Frontend component for the login button/modal
5. Error handling for: invalid signature, expired challenge, 
   network errors, revoked identity
6. Example with a complete working demo

PROVIDE: Full source code with comments explaining each step.
```

### Template 4: Create a Web Application

```
TASK: Build a [TYPE] web application using Verus

APPLICATION DESCRIPTION:
[describe what the app should do]

VERUS FEATURES USED:
- [e.g., VerusID for login]
- [e.g., sendcurrency for payments]  
- [e.g., getcurrency for displaying token info]

TECH STACK:
- Frontend: [React/Vue/Svelte/Next.js]
- Backend: [Node.js/Python/Go]
- Verus interaction: verusd-rpc-ts-client (or direct RPC)

RPC METHODS NEEDED:
[list the specific RPC methods]

Please provide:
1. Project structure
2. Backend API routes
3. Frontend components
4. Verus service layer (RPC calls)
5. Error handling
6. README with setup instructions
```

### Template 5: Write Tests for a Verus Library

```
TASK: Create a comprehensive test suite for [LIBRARY NAME]

SOURCE CODE:
[paste the library source]

TESTING FRAMEWORK: [jest/pytest/cargo test/etc.]

GENERATE:
1. Unit tests for every public function/method
2. Integration tests (if daemon access is available)
3. Mock RPC responses for offline testing
4. Edge cases: empty responses, errors, timeouts, malformed data
5. Type checking tests
6. Test fixtures/factories for common Verus data structures

STRUCTURE:
- tests/unit/ — unit tests
- tests/integration/ — integration tests (optional, requires daemon)
- tests/fixtures/ — mock data and test helpers
```

---

## AI Development Workflows

### Workflow 1: Building a New Library (3-5 days with AI)

```
Day 1: Setup & Core
├── Feed AI the context (Quick Start section above)
├── Generate project scaffolding (ask AI for project structure)
├── Implement core RPC communication layer
└── Implement 5-10 most common RPC methods

Day 2: Complete API Coverage  
├── Feed AI the full RPC method list
├── Generate all remaining method implementations
├── Generate type definitions for all responses
└── Review and fix any issues

Day 3: Testing & Docs
├── Generate comprehensive test suite
├── Generate API documentation
├── Generate README with examples
└── Fix bugs found during testing

Day 4-5: Polish & Ship
├── Package for registry (npm/PyPI/crates.io)
├── Generate CI/CD configuration
├── Final review and cleanup
└── Publish and update the Verus-libraries roadmap
```

### Workflow 2: Documenting RPC Methods (1-2 days with AI)

```
1. Extract all RPC method names from verusd (./verus help)
2. For each method, get help text (./verus help methodname)
3. Feed AI batches of 5-10 methods with their help text
4. Ask it to generate structured documentation
5. Review, test examples, and publish
```

### Workflow 3: Creating a Web Integration (1-2 days with AI)

```
1. Describe the application to AI
2. Ask it to generate the project structure
3. Implement backend (AI generates RPC service + routes)
4. Implement frontend (AI generates components)
5. Test, iterate, and deploy
```

---

## Best Practices

### DO:
- **Provide maximum context** — The more code and docs you feed the AI, the better the output
- **Use reference implementations** — Always point AI to existing Verus libraries as examples
- **Iterate in small pieces** — Generate one component at a time, test it, then move on
- **Review crypto code carefully** — Never trust AI with key management or signing without thorough review
- **Test everything** — AI-generated code should be treated as a first draft
- **Document your prompts** — Save prompts that work well for others to reuse

### DON'T:
- **Don't trust AI with private keys** — Never paste real private keys into AI prompts
- **Don't skip testing** — AI code often has subtle bugs in edge cases
- **Don't copy-paste without understanding** — Make sure you understand what the code does
- **Don't use AI output for security-critical logic without auditing** — Especially cryptographic operations
- **Don't forget attribution** — If you use AI to generate code, mention it in your PR

---

## Known Limitations

1. **AI doesn't know Verus-specific details** — It may confuse Verus with Zcash or Komodo. Always provide explicit context.
2. **RPC methods may be outdated** — AI training data may not include the latest Verus RPC additions. Provide current `./verus help` output.
3. **Cryptographic operations** — AI may generate insecure crypto code. Use librustzcash or established libraries for actual crypto.
4. **WASM compilation** — This is a complex build process that AI can guide but may not get right on the first try.
5. **Protocol-level understanding** — AI doesn't deeply understand Verus consensus. For daemon-level work, rely on the core developers.

---

## Contributing AI-Generated Code

When contributing code that was generated with AI assistance:

1. **Disclose it** — Note in your PR that AI was used in development
2. **Review thoroughly** — You are responsible for the code, not the AI
3. **Test comprehensively** — Add tests that cover edge cases AI may have missed
4. **Check license compliance** — Ensure AI output doesn't contain copyrighted code
5. **Document well** — AI-generated docs should be reviewed for accuracy

### PR Template Addition for AI-Assisted Work

```markdown
## AI Assistance Disclosure
- [ ] This PR includes AI-generated code
- AI tool used: [e.g., Claude, GPT-4, Copilot]
- Sections generated by AI: [list them]
- Review notes: [what you changed/verified]
```

---

## Community AI Resources

> *This section will grow as the community develops patterns and tools.*

| Resource | Description | Link |
|---|---|---|
| *Your AI workflow here* | *Submit a PR to share your approach* | — |

---

<p align="center">
  <em>AI is a tool. You're the developer. Build great things on Verus.</em>
</p>
