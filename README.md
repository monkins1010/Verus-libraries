<p align="center">
  <img src="https://verus.io/img/verus-logo.svg" alt="Verus Logo" width="200"/>
</p>

<h1 align="center">Verus Libraries</h1>

<p align="center">
  <strong>The open-source development ecosystem for the Verus blockchain</strong>
</p>

<p align="center">
  <em>Libraries · Tools · Documentation · Extensions — Everything developers need to build on Verus</em>
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-why-verus">Why Verus</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-libraries">Libraries</a> •
  <a href="#-roadmap">Roadmap</a> •
  <a href="#-how-to-help">How to Help</a> •
  <a href="#-using-ai-to-develop-on-verus">AI Development</a>
</p>

<p align="center">
  <a href="https://verus.io"><img src="https://img.shields.io/badge/Verus-Protocol-blue?style=for-the-badge" alt="Verus Protocol"/></a>
  <a href="https://github.com/VerusCoin"><img src="https://img.shields.io/badge/GitHub-VerusCoin-181717?style=for-the-badge&logo=github" alt="GitHub"/></a>
  <a href="https://discord.gg/veruscoin"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License"/></a>
</p>

---

## 📖 What Is This Repository?

**Verus-libraries** is the central hub for organizing, documenting, and accelerating development on the [Verus blockchain](https://verus.io). It serves as:

- **A comprehensive reference** for all Verus development libraries, SDKs, and tools
- **A roadmap** showing what's built, what's in progress, and what's needed
- **A getting-started guide** for developers, contributors, and AI assistants
- **An ecosystem directory** of community-built projects, apps, and integrations
- **An investor-friendly overview** of the technology and its growth potential

> **Verus is a fundamentally different blockchain** — it is cheaper, faster, more secure, and privacy-preserving by design. This repository exists to ensure it has the developer ecosystem to match its protocol-level capabilities.

---

## ⚡ Why Verus?

| Feature | Verus Advantage |
|---|---|
| **Consensus** | Hybrid PoW/PoS — 50% proof-of-work, 50% proof-of-stake, making it one of the most secure and energy-efficient chains |
| **Self-Sovereign Identity** | VerusID — decentralized, revocable, recoverable identities with on-chain data storage |
| **Multi-Currency** | Launch currencies, tokens, and liquidity baskets natively at the protocol level — no smart contracts needed |
| **DeFi Built-In** | Protocol-level AMM (Automated Market Maker) with fractional reserve currencies and cross-chain bridges |
| **Privacy** | Optional zk-SNARK shielded transactions for full privacy |
| **Interoperability** | Ethereum bridge live, with cross-chain PBaaS (Public Blockchains as a Service) |
| **No MEV / No Front-running** | Fair consensus that eliminates MEV extraction |
| **Zero Gas Fees** | Identity and DeFi operations at the protocol level — no gas fee auctions |
| **Scalable** | PBaaS enables unlimited parallel blockchains with shared security |

> *"What if Ethereum's features were built into the protocol instead of smart contracts — making them cheaper, faster, and impossible to exploit?"* — That's Verus.

---

## 🏗 Architecture

Verus development spans multiple layers. Understanding this architecture is key to knowing where libraries fit:

```
┌─────────────────────────────────────────────────────────────────────┐
│                        APPLICATION LAYER                            │
│  Web Apps · Mobile Apps · Browser Extensions · Games · Dashboards   │
├─────────────────────────────────────────────────────────────────────┤
│                        SDK / LIBRARY LAYER                          │
│  TypeScript Primitives · RPC Clients · WASM Modules · REST APIs     │
├─────────────────────────────────────────────────────────────────────┤
│                       CLIENT LAYER                                  │
│  Verus Desktop · Verus Mobile · Light Wallet · CLI Wallet           │
├─────────────────────────────────────────────────────────────────────┤
│                       BRIDGE / INTEROP LAYER                        │
│  Ethereum Bridge · PBaaS Chains · Cross-Chain Protocols             │
├─────────────────────────────────────────────────────────────────────┤
│                       DAEMON / PROTOCOL LAYER                       │
│  verusd (C++ daemon) — Consensus · Identity · Currency · Privacy    │
└─────────────────────────────────────────────────────────────────────┘
```

> 📄 **Deep dive:** [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

---

## 📚 Libraries

### Core Official Libraries

These are maintained under the [VerusCoin GitHub organization](https://github.com/orgs/VerusCoin/repositories):

| Library | Language | Description | Status |
|---|---|---|---|
| [VerusCoin (verusd)](https://github.com/VerusCoin/VerusCoin) | C++ | The core daemon — all protocol features live here | ✅ Active |
| [verus-typescript-primitives](https://github.com/VerusCoin/verus-typescript-primitives) | TypeScript | Data classes and structures for Verus objects in JS/TS | ✅ Active |
| [verusid-ts-client](https://github.com/VerusCoin/verusid-ts-client) | TypeScript | VerusID client for login, signing, and identity operations | ✅ Active |
| [verusd-rpc-ts-client](https://github.com/VerusCoin/verusd-rpc-ts-client) | TypeScript | RPC client for communicating with verusd | ✅ Active |
| [rust_verusd_rpc_server](https://github.com/VerusCoin/rust_verusd_rpc_server) | Rust | Verus RPC server library in Rust | ✅ Active |
| [react-native-verus](https://github.com/VerusCoin/react-native-verus) | C / React Native | Native bridge for Verus crypto operations on mobile | ✅ Active |
| [verus-swift-wallet-sdk](https://github.com/VerusCoin/verus-swift-wallet-sdk) | Swift | iOS light client SDK | ✅ Active |
| [verus-android-wallet-sdk](https://github.com/VerusCoin/verus-android-wallet-sdk) | Kotlin | Android native SDK | ✅ Active |
| [librustzcash](https://github.com/VerusCoin/librustzcash) | Rust | Core Zcash cryptographic library (Verus fork) | ✅ Active |
| [verus-lightclient-ffi](https://github.com/VerusCoin/verus-lightclient-ffi) | Rust | FFI layer for light client operations | ✅ Active |
| [lightwalletd](https://github.com/VerusCoin/lightwalletd) | C++ | Backend service for bandwidth-efficient blockchain access | ✅ Active |
| [Verus-Ethereum-Contracts](https://github.com/VerusCoin/Verus-Ethereum-Contracts) | Solidity | Smart contracts for the Verus↔Ethereum bridge | ✅ Active |
| [BitGoJS](https://github.com/VerusCoin/BitGoJS) | TypeScript | BitGo SDK fork with Verus support | ✅ Active |
| [ethers.js](https://github.com/VerusCoin/ethers.js) | TypeScript | Ethers.js fork for Verus bridge interaction | ✅ Active |

### Wallet & GUI Applications

| Application | Language | Description | Status |
|---|---|---|---|
| [Verus-Desktop](https://github.com/VerusCoin/Verus-Desktop) | JavaScript | Advanced multicoin desktop wallet | ✅ Active |
| [Verus-Desktop-GUI](https://github.com/VerusCoin/Verus-Desktop-GUI) | JavaScript | GUI component for Verus Desktop | ✅ Active |
| [Verus-Mobile](https://github.com/VerusCoin/Verus-Mobile) | JavaScript (RN) | iOS/Android mobile wallet | ✅ Active |
| [verus-login-consent-client](https://github.com/VerusCoin/verus-login-consent-client) | JavaScript | Desktop plugin for VerusID login | ✅ Active |

### Infrastructure & Bridge

| Component | Language | Description | Status |
|---|---|---|---|
| [Verusbridgekeeper](https://github.com/VerusCoin/Verusbridgekeeper) | JavaScript | Verus↔Ethereum bridge operator | ✅ Active |
| [VerusBridgeWebsite](https://github.com/VerusCoin/VerusBridgeWebsite) | — | Bridge interface website | ✅ Active |
| [VerusServicesSetup](https://github.com/VerusCoin/VerusServicesSetup) | — | Pool and Electrum setup instructions | ✅ Reference |
| [insight-ui-komodo](https://github.com/VerusCoin/insight-ui-komodo) | JavaScript | Block explorer UI | ✅ Active |
| [insight-api-komodo](https://github.com/VerusCoin/insight-api-komodo) | JavaScript | Block explorer API | ✅ Active |
| [bitcore-node-komodo](https://github.com/VerusCoin/bitcore-node-komodo) | JavaScript | Bitcore node for indexing | ✅ Active |

---

## 🗺 Roadmap

A phased plan for building out the Verus developer ecosystem. Each phase can be worked on in parallel.

### Phase 1 — Foundation Libraries 🔨
> *Build the core building blocks that every developer needs*

| Deliverable | Description | Priority | Status |
|---|---|---|---|
| **WASM Crypto Library** | Compile librustzcash to WebAssembly for browser/Node.js use — enables web extensions and websites to sign transactions without a daemon | 🔴 Critical | 🔲 Needed |
| **Python RPC Client** | Pythonic wrapper around verusd RPC for scripting, bots, and data analysis | 🟡 High | 🔲 Needed |
| **Go RPC Client** | Go wrapper for verusd RPC — useful for backend services | 🟡 High | 🔲 Needed |
| **Rust SDK** | Comprehensive Rust SDK beyond the current RPC server library | 🟡 High | 🔲 Needed |
| **C# / .NET SDK** | For Unity game developers and enterprise .NET shops | 🟢 Medium | 🔲 Needed |
| **Java / Kotlin SDK** | Native Android and backend JVM support | 🟢 Medium | 🔲 Needed |

### Phase 2 — Developer Experience 📖
> *Make it so any developer can go from zero to building in 15 minutes*

| Deliverable | Description | Priority | Status |
|---|---|---|---|
| **API Documentation Portal** | Interactive docs (like Ethereum's) with code examples in multiple languages | 🔴 Critical | 🔲 Needed |
| **Getting Started Guides** | Step-by-step tutorials: "Build your first Verus app" | 🔴 Critical | 🔲 Needed |
| **RPC Reference** | Complete reference for every verusd RPC call with examples (cURL, JS, Python, Rust) | 🔴 Critical | 🔲 Needed |
| **VerusID Integration Guide** | How to add VerusID login/consent to any website or app | 🟡 High | 🔲 Needed |
| **Currency/DeFi Guide** | How to launch currencies, create baskets, and use protocol-level DeFi | 🟡 High | 🔲 Needed |
| **Privacy Guide** | How to use shielded transactions and zk-SNARK features | 🟡 High | 🔲 Needed |
| **PBaaS Developer Guide** | How to launch and manage your own blockchain on Verus | 🟢 Medium | 🔲 Needed |
| **Video Tutorials** | Walkthrough screencasts for key developer workflows | 🟢 Medium | 🔲 Needed |

### Phase 3 — Ecosystem Tools 🧰
> *The tools that make a blockchain ecosystem thrive*

| Deliverable | Description | Priority | Status |
|---|---|---|---|
| **Browser Extension Wallet** | Chrome/Firefox wallet extension (using WASM library) | 🔴 Critical | 🔲 Needed |
| **Block Explorer (Modern)** | Modern, fast, feature-rich explorer with DeFi/Identity views | 🟡 High | 🔲 Needed |
| **CLI Developer Tools** | CLI tooling for scaffolding Verus projects, testing, and deployment | 🟡 High | 🔲 Needed |
| **Testnet Faucet** | Easy-access faucet for developer testing | 🟡 High | 🔲 Needed |
| **Webhook / Event Service** | Subscribe to on-chain events for building reactive applications | 🟢 Medium | 🔲 Needed |
| **GraphQL API Layer** | GraphQL interface over verusd for flexible data queries | 🟢 Medium | 🔲 Needed |
| **NPM/Cargo/PyPI Packages** | Publish all libraries to standard package registries | 🟡 High | 🔲 Needed |

### Phase 4 — Integrations & Growth 🌍
> *Connect Verus to the broader world*

| Deliverable | Description | Priority | Status |
|---|---|---|---|
| **Payment Gateway SDK** | Easy integration for merchants (Shopify, WooCommerce, etc.) | 🟡 High | 🔲 Needed |
| **Stable Coin Toolkit** | Tools for launching and managing stablecoins on Verus | 🟡 High | 🔲 Needed |
| **Social / Messaging SDK** | Libraries for building social and messaging apps on VerusID | 🟢 Medium | 🔲 Needed |
| **Gaming SDK (Unity/Unreal)** | Plugins for integrating Verus into games | 🟢 Medium | 🔲 Needed |
| **IoT / Embedded SDK** | Lightweight library for embedded devices | 🟢 Low | 🔲 Needed |
| **Enterprise Integration Kit** | REST API wrappers, SSO via VerusID, audit logging | 🟢 Medium | 🔲 Needed |

> 📄 **Full roadmap with timeline:** [ROADMAP.md](ROADMAP.md)

---

## 🤝 How to Help

Verus is a community-driven, open-source project. **There is no company behind it** — it grows because people like you contribute. Here's how you can make an impact:

### 🛠 Developers
- **Build a library** — Pick a 🔲 Needed item from the [Roadmap](#-roadmap) and start coding
- **Write documentation** — Every RPC call, every feature, every tutorial helps
- **Create examples** — Sample apps, boilerplate repos, and code snippets
- **Review code** — Help review PRs across the [VerusCoin org](https://github.com/VerusCoin)
- **Report issues** — Found a bug? Open an issue on the relevant repo
- **Port a library** — Take an existing JS library and port it to Python, Go, Rust, etc.

### 📝 Writers & Educators
- **Write tutorials** — Blog posts, guides, how-tos
- **Create video content** — Screencasts, explainers, conference talks
- **Translate docs** — Help make Verus accessible in every language
- **Improve this repo** — PRs to improve any documentation here are always welcome

### 💰 Investors & Sponsors
- **Fund a bounty** — Put up a reward for completing a roadmap item
- **Sponsor a developer** — Support full-time contributors
- **Provide infrastructure** — Testnet nodes, CI/CD, hosting for docs
- See [docs/INVESTOR_OVERVIEW.md](docs/INVESTOR_OVERVIEW.md) for the full investment thesis

### 🎨 Designers
- **Design the docs portal** — Help create a beautiful, usable documentation site
- **UI/UX for tools** — Help design the browser extension, explorer, and other tools
- **Branding assets** — Icons, banners, and visual guides

### 🧪 Testers
- **Test libraries** — Try the SDKs, find edge cases, report issues
- **Test on different platforms** — Windows, macOS, Linux, mobile
- **Security audits** — Review code for vulnerabilities

> **Not sure where to start?** Join the [Verus Discord](https://discord.gg/veruscoin) and ask in the developer channel, or look for issues tagged `good first issue` across the VerusCoin repos.

---

## 🤖 Using AI to Develop on Verus

AI assistants (ChatGPT, Claude, Copilot, Gemini, etc.) can dramatically accelerate Verus development. This section helps you — and your AI — get productive fast.

### Pointing Your AI at Verus

Give your AI assistant this context to get started:

```
You are helping develop on the Verus blockchain. Key resources:

1. Main repo: https://github.com/VerusCoin/VerusCoin
2. Libraries hub: https://github.com/[your-org]/Verus-libraries
3. TypeScript SDK: https://github.com/VerusCoin/verus-typescript-primitives
4. RPC Client: https://github.com/VerusCoin/verusd-rpc-ts-client
5. VerusID Client: https://github.com/VerusCoin/verusid-ts-client
6. Verus Wiki: https://wiki.verus.io
7. API Documentation: https://docs.verus.io

Verus uses a daemon (verusd) with JSON-RPC. All protocol features 
(identity, currency, DeFi, privacy) are at the C++ daemon level.
Libraries wrap these RPC calls for different languages.
```

### What AI Can Help Build

| Task | AI Suitability | How to Prompt |
|---|---|---|
| **RPC Client Libraries** | ⭐⭐⭐⭐⭐ | Feed it the RPC docs + an existing client (e.g., TS client) and ask it to port to Python/Go/Rust |
| **Documentation** | ⭐⭐⭐⭐⭐ | Give it source code and ask for API docs, tutorials, and examples |
| **Code Examples** | ⭐⭐⭐⭐⭐ | Describe the use case, provide the RPC reference, and ask for working examples |
| **Test Suites** | ⭐⭐⭐⭐⭐ | Give it a library and ask for comprehensive test coverage |
| **Type Definitions** | ⭐⭐⭐⭐ | Feed it JSON-RPC responses and ask for TypeScript/Python type definitions |
| **WASM Compilation** | ⭐⭐⭐ | Provide the Rust source and ask for wasm-pack compilation guidance |
| **UI/Frontend Code** | ⭐⭐⭐⭐ | Describe the UI, provide API endpoints, and ask for React/Vue/Svelte components |
| **Smart Contract Audits** | ⭐⭐⭐ | Feed it the Solidity bridge contracts for security review |

### AI Development Workflow

```
1. Pick a task from the Roadmap
2. Gather context:
   - Read the relevant existing library source code
   - Read the verusd RPC documentation
   - Read this repository's architecture docs
3. Prompt your AI with:
   - The task description
   - Relevant source code as context
   - The target language/framework
   - Link to existing implementations for reference
4. Review, test, and iterate
5. Submit a PR to the relevant repository
```

### AI Prompt Templates

<details>
<summary><strong>🔧 Port an RPC Client to a New Language</strong></summary>

```
I need you to create a [LANGUAGE] RPC client for the Verus blockchain daemon (verusd).

Reference implementation (TypeScript): https://github.com/VerusCoin/verusd-rpc-ts-client

The client should:
- Connect to verusd via JSON-RPC (HTTP POST)
- Support all RPC methods listed in the Verus RPC documentation
- Have proper error handling and type safety
- Include documentation and examples
- Follow [LANGUAGE] best practices and conventions

Here is the existing TypeScript implementation for reference:
[paste relevant source code]

Here are the RPC methods to implement:
[paste RPC method list]
```
</details>

<details>
<summary><strong>📖 Generate API Documentation</strong></summary>

```
I need you to generate comprehensive API documentation for the Verus RPC method: [METHOD_NAME]

The documentation should include:
- Method name and description
- Parameters (name, type, required/optional, description)
- Return value structure with field descriptions
- Code examples in: cURL, JavaScript, Python, and Rust
- Common use cases
- Error scenarios

Here is the source code for this RPC method:
[paste C++ source or existing docs]
```
</details>

<details>
<summary><strong>🌐 Build a Web Integration</strong></summary>

```
I need to integrate VerusID login into a [FRAMEWORK] web application.

The flow should be:
1. User clicks "Login with VerusID"
2. App generates a login consent request
3. User signs with their VerusID (via wallet)
4. App verifies the signature and creates a session

Reference libraries:
- verusid-ts-client: https://github.com/VerusCoin/verusid-ts-client
- verus-typescript-primitives: https://github.com/VerusCoin/verus-typescript-primitives

[paste relevant library code as context]
```
</details>

> 📄 **Full AI development guide:** [docs/AI_DEVELOPMENT_GUIDE.md](docs/AI_DEVELOPMENT_GUIDE.md)

---

## 🌐 Ecosystem & Community Projects

The Verus community is actively building. This section catalogs known projects — **PRs to add your project are welcome!**

### 🏦 Wallets
<!-- Add community wallet projects here -->
| Project | Description | Link | Status |
|---|---|---|---|
| Verus Desktop | Official advanced multicoin wallet | [GitHub](https://github.com/VerusCoin/Verus-Desktop) | ✅ Live |
| Verus Mobile | Official iOS/Android wallet | [GitHub](https://github.com/VerusCoin/Verus-Mobile) | ✅ Live |
| *Your project here* | *Submit a PR to be listed* | — | — |

### 🔍 Explorers
<!-- Add community explorer projects here -->
| Project | Description | Link | Status |
|---|---|---|---|
| Insight Explorer | Block explorer for Verus | [GitHub](https://github.com/VerusCoin/insight-ui-komodo) | ✅ Live |
| *Your project here* | *Submit a PR to be listed* | — | — |

### 🌐 Websites & Web Apps
<!-- Add community web projects here -->
| Project | Description | Link | Status |
|---|---|---|---|
| Verus Bridge Website | Ethereum↔Verus bridge interface | [GitHub](https://github.com/VerusCoin/VerusBridgeWebsite) | ✅ Live |
| *Your project here* | *Submit a PR to be listed* | — | — |

### 🎮 Games
<!-- Add community game projects here -->
| Project | Description | Link | Status |
|---|---|---|---|
| *Your project here* | *Submit a PR to be listed* | — | — |

### 🔐 Identity & Login
<!-- Add community identity projects here -->
| Project | Description | Link | Status |
|---|---|---|---|
| VerusID Login Consent | Desktop plugin for VerusID login | [GitHub](https://github.com/VerusCoin/verus-login-consent-client) | ✅ Live |
| *Your project here* | *Submit a PR to be listed* | — | — |

### 💬 Social & Messaging
<!-- Add community social projects here -->
| Project | Description | Link | Status |
|---|---|---|---|
| *Your project here* | *Submit a PR to be listed* | — | — |

### 💱 Trading & DeFi
<!-- Add community trading projects here -->
| Project | Description | Link | Status |
|---|---|---|---|
| *Your project here* | *Submit a PR to be listed* | — | — |

### 🔑 Password Managers & Security
<!-- Add community security projects here -->
| Project | Description | Link | Status |
|---|---|---|---|
| *Your project here* | *Submit a PR to be listed* | — | — |

### 💳 Payments & Settlement
<!-- Add community payment projects here -->
| Project | Description | Link | Status |
|---|---|---|---|
| *Your project here* | *Submit a PR to be listed* | — | — |

### 🪙 Stablecoins
<!-- Add community stablecoin projects here -->
| Project | Description | Link | Status |
|---|---|---|---|
| *Your project here* | *Submit a PR to be listed* | — | — |

### 🧩 Browser Extensions
<!-- Add community extension projects here -->
| Project | Description | Link | Status |
|---|---|---|---|
| *Your project here* | *Submit a PR to be listed* | — | — |

### 🛠 Developer Tools
<!-- Add community dev tool projects here -->
| Project | Description | Link | Status |
|---|---|---|---|
| *Your project here* | *Submit a PR to be listed* | — | — |

### 📊 Analytics & Data
<!-- Add community analytics projects here -->
| Project | Description | Link | Status |
|---|---|---|---|
| *Your project here* | *Submit a PR to be listed* | — | — |

> **Want to add your project?** See [CONTRIBUTING.md](CONTRIBUTING.md) for how to submit a PR, or open an issue.

---

## 📁 Repository Structure

```
Verus-libraries/
├── README.md                           ← You are here
├── ROADMAP.md                          ← Detailed development roadmap with timelines
├── CONTRIBUTING.md                     ← How to contribute
├── CODE_OF_CONDUCT.md                  ← Community standards
├── LICENSE                             ← MIT License
└── docs/
    ├── ARCHITECTURE.md                 ← Technical architecture deep dive
    ├── GETTING_STARTED.md              ← Developer quick-start guide
    ├── AI_DEVELOPMENT_GUIDE.md         ← Full guide for AI-assisted development
    ├── INVESTOR_OVERVIEW.md            ← Investment thesis and opportunity
    ├── LIBRARIES_REFERENCE.md          ← Detailed library documentation
    └── ECOSYSTEM.md                    ← Full ecosystem project directory
```

---

## 📄 License

This repository is licensed under the [MIT License](LICENSE). Individual Verus libraries may have their own licenses — check each repository for details.

---

## 🔗 Key Links

| Resource | Link |
|---|---|
| **Verus Website** | [verus.io](https://verus.io) |
| **Verus Wiki** | [wiki.verus.io](https://wiki.verus.io) |
| **GitHub Organization** | [github.com/VerusCoin](https://github.com/VerusCoin) |
| **Discord** | [discord.gg/veruscoin](https://discord.gg/veruscoin) |
| **Verus Explorer** | [explorer.verus.io](https://explorer.verus.io) |
| **Verus Papers** | [verus.io/papers](https://verus.io/papers) |

---

<p align="center">
  <strong>Verus is not a company. It's a protocol. It belongs to everyone.</strong><br/>
  <em>Built by the community, for the community.</em>
</p>
