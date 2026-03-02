# Verus Libraries — Development Roadmap

> **Last updated:** March 2026  
> **Status:** Living document — updated as milestones are completed

---

## Overview

This roadmap outlines the key deliverables needed to build a complete, production-ready developer ecosystem for the Verus blockchain. The roadmap is organized into four parallel phases, each targeting a different layer of the ecosystem.

**How to read this document:**
- 🔲 **Needed** — Not started, looking for contributors
- 🚧 **In Progress** — Actively being worked on
- ✅ **Complete** — Shipped and available
- 🔴 **Critical** — Blocking other work; highest priority
- 🟡 **High** — Important for ecosystem growth
- 🟢 **Medium/Low** — Valuable but not blocking

---

## Phase 1 — Foundation Libraries

> **Goal:** Build the core libraries developers need to interact with Verus from any language or platform.

### 1.1 WASM Crypto Library 🔴 Critical
**Status:** 🔲 Needed  
**Description:** Compile the Verus fork of librustzcash to WebAssembly (WASM) so that browser-based applications and Node.js environments can perform cryptographic operations (key generation, transaction signing, shielded transactions) without running a full daemon.

**Why it matters:** This is the single most important library for unlocking web development on Verus. Without it, browser extensions, web wallets, and web apps must rely on a backend daemon. With it, client-side-only applications become possible.

**Technical approach:**
- Start from the existing [librustzcash](https://github.com/VerusCoin/librustzcash) fork
- Use `wasm-pack` to compile to WebAssembly
- Create JS/TS bindings with full type definitions
- Publish to npm as `@verus/crypto-wasm` or similar
- Reference: There are community experiments with WASM compilation of Zcash libraries that can serve as a starting point

**Deliverables:**
- [ ] WASM-compiled librustzcash with JS bindings
- [ ] npm package published
- [ ] Documentation and usage examples
- [ ] Integration tests in browser and Node.js
- [ ] Example: signing a transaction in a Chrome extension

---

### 1.2 Python RPC Client 🟡 High
**Status:** 🔲 Needed  
**Description:** A Pythonic client library for interacting with verusd via JSON-RPC.

**Deliverables:**
- [ ] Full RPC method coverage
- [ ] Type hints and dataclass responses
- [ ] Async support (asyncio / httpx)
- [ ] Published to PyPI
- [ ] Documentation with examples
- [ ] CLI utility for quick RPC calls

---

### 1.3 Go RPC Client 🟡 High
**Status:** 🔲 Needed  
**Description:** A Go client for verusd RPC — ideal for building backend services, microservices, and infrastructure.

**Deliverables:**
- [ ] Full RPC method coverage
- [ ] Strongly typed request/response structs
- [ ] Context-aware with cancellation support
- [ ] Published Go module
- [ ] Documentation with examples

---

### 1.4 Rust SDK 🟡 High
**Status:** 🔲 Needed  
**Description:** Comprehensive Rust SDK that goes beyond the existing RPC server library to include full client capabilities.

**Deliverables:**
- [ ] RPC client with all methods
- [ ] Transaction building and signing
- [ ] Identity operations
- [ ] Currency operations
- [ ] Published to crates.io
- [ ] Documentation and examples

---

### 1.5 C# / .NET SDK 🟢 Medium
**Status:** 🔲 Needed  
**Description:** For Unity game developers and enterprise .NET applications.

**Deliverables:**
- [ ] RPC client for verusd
- [ ] NuGet package
- [ ] Unity integration example
- [ ] Documentation

---

### 1.6 Java / Kotlin SDK 🟢 Medium
**Status:** 🔲 Needed  
**Description:** JVM-based SDK for Android native development and enterprise Java backends.

**Deliverables:**
- [ ] RPC client for verusd
- [ ] Maven/Gradle packages
- [ ] Android example app
- [ ] Documentation

---

## Phase 2 — Developer Experience

> **Goal:** Make Verus the easiest blockchain to start building on.

### 2.1 API Documentation Portal 🔴 Critical
**Status:** 🔲 Needed  
**Description:** A modern, interactive documentation site (comparable to Ethereum's docs.ethers.org or Solana's docs.solana.com) that covers every aspect of Verus development.

**Key sections:**
- [ ] Complete RPC Reference (every method, every parameter)
- [ ] Code examples in cURL, JavaScript, Python, Rust, Go
- [ ] Interactive "try it" sandbox
- [ ] Search functionality
- [ ] Version history

**Tech suggestions:** Docusaurus, Nextra, or MkDocs Material

---

### 2.2 Getting Started Guides 🔴 Critical
**Status:** 🔲 Needed  

**Guides needed:**
- [ ] "Your First Verus Transaction" (send VRSC in < 10 minutes)
- [ ] "Create a VerusID"
- [ ] "Launch a Currency on Verus"
- [ ] "Add VerusID Login to Your Website"
- [ ] "Build a Verus Wallet in the Browser"
- [ ] "Query the Blockchain with RPC"
- [ ] "Setup a Verus Development Environment"

---

### 2.3 Complete RPC Reference 🔴 Critical
**Status:** 🔲 Needed  
**Description:** Exhaustive documentation for every verusd RPC call.

**Format per method:**
```
## methodname

**Description:** What it does

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| param1 | string | Yes | ... |

**Returns:**
{ documented JSON structure }

**Examples:**
- cURL
- JavaScript (verusd-rpc-ts-client)
- Python
- Rust

**Notes:** Edge cases, common errors
```

---

### 2.4 Feature Integration Guides 🟡 High
**Status:** 🔲 Needed  

| Guide | Description |
|---|---|
| **VerusID Integration** | Login, data storage, recovery, consent flows |
| **Currency & DeFi** | Launch tokens, create baskets, liquidity, conversions |
| **Privacy (zk-SNARKs)** | Shielded transactions, z-addresses, viewing keys |
| **PBaaS** | Launch your own blockchain with shared Verus security |
| **Ethereum Bridge** | Cross-chain transfers, bridge contracts, bridgekeeper |
| **Data Storage** | Storing and retrieving data in VerusID |

---

### 2.5 Video Tutorials 🟢 Medium
**Status:** 🔲 Needed  

- [ ] "What is Verus?" (5 min explainer)
- [ ] "Building on Verus" (developer overview)
- [ ] "VerusID in 10 Minutes"
- [ ] Per-library quickstart screencasts

---

## Phase 3 — Ecosystem Tools

> **Goal:** Build the tools that make a blockchain ecosystem self-sustaining.

### 3.1 Browser Extension Wallet 🔴 Critical
**Status:** 🔲 Needed  
**Description:** A MetaMask-equivalent for Verus — a Chrome/Firefox extension that manages keys, signs transactions, and injects a provider API for dApps.

**Dependencies:** Phase 1.1 (WASM Crypto Library)

**Deliverables:**
- [ ] Key management (generate, import, backup)
- [ ] Transaction signing
- [ ] VerusID operations
- [ ] dApp connection API (similar to window.ethereum)
- [ ] Currency management and conversions
- [ ] Chrome Web Store / Firefox Add-ons listing

---

### 3.2 Modern Block Explorer 🟡 High
**Status:** 🔲 Needed  
**Description:** A modern, fast block explorer with first-class support for Verus-specific features.

**Features:**
- [ ] Blocks, transactions, addresses (standard)
- [ ] VerusID browser (view identity data, history)
- [ ] Currency/token explorer (baskets, supply, conversions)
- [ ] DeFi dashboard (liquidity, volumes)
- [ ] PBaaS chain explorer
- [ ] Rich search (by ID, currency, address, tx hash)

---

### 3.3 CLI Developer Tools 🟡 High
**Status:** 🔲 Needed  

```bash
# Example usage
verus-cli init my-project        # Scaffold a new Verus project
verus-cli identity create        # Create a VerusID
verus-cli currency launch        # Launch a currency
verus-cli test                   # Run integration tests against testnet
```

---

### 3.4 Package Publishing 🟡 High
**Status:** 🔲 Needed  

Publish all libraries to their standard registries:
- [ ] npm (JavaScript/TypeScript)
- [ ] PyPI (Python)
- [ ] crates.io (Rust)
- [ ] pkg.go.dev (Go)
- [ ] NuGet (.NET)
- [ ] Maven Central (Java/Kotlin)

---

### 3.5 Testnet Faucet 🟡 High
**Status:** 🔲 Needed  

- [ ] Web interface for requesting testnet VRSC
- [ ] Rate limiting and abuse prevention
- [ ] API for automated testing

---

### 3.6 Event / Webhook Service 🟢 Medium
**Status:** 🔲 Needed  

- [ ] Subscribe to address activity, block confirmation, ID changes
- [ ] WebSocket and webhook delivery
- [ ] Dashboard for managing subscriptions

---

### 3.7 GraphQL API Layer 🟢 Medium
**Status:** 🔲 Needed  

- [ ] GraphQL schema for Verus data
- [ ] Query blocks, transactions, identities, currencies
- [ ] Subscriptions for real-time updates

---

## Phase 4 — Integrations & Growth

> **Goal:** Connect Verus to the broader world and drive adoption.

### 4.1 Payment Gateway SDK 🟡 High
**Status:** 🔲 Needed  

- [ ] Merchant integration libraries
- [ ] Shopify, WooCommerce, WordPress plugins
- [ ] Payment button components (React, Vue, vanilla JS)
- [ ] Invoice generation and tracking
- [ ] Multi-currency support (VRSC, bridge tokens, stablecoins)

---

### 4.2 Stablecoin Toolkit 🟡 High
**Status:** 🔲 Needed  

- [ ] Tools for launching and managing stablecoins on Verus
- [ ] Basket configuration for pegged currencies
- [ ] Monitoring and analytics dashboards
- [ ] Integration with payment gateway

---

### 4.3 Social & Messaging SDK 🟢 Medium
**Status:** 🔲 Needed  

- [ ] Encrypted messaging via VerusID
- [ ] Social profile management
- [ ] Content publication and verification
- [ ] Follow/connection graph

---

### 4.4 Gaming SDK 🟢 Medium
**Status:** 🔲 Needed  

- [ ] Unity plugin (C# SDK)
- [ ] Unreal Engine plugin
- [ ] In-game currency integration
- [ ] NFT/digital asset management
- [ ] Player identity via VerusID

---

### 4.5 Enterprise Integration Kit 🟢 Medium
**Status:** 🔲 Needed  

- [ ] REST API gateway
- [ ] SSO via VerusID (SAML/OIDC bridge)
- [ ] Audit logging and compliance tools
- [ ] High-availability deployment guides

---

### 4.6 IoT / Embedded SDK 🟢 Low
**Status:** 🔲 Needed  

- [ ] Lightweight C library for embedded devices
- [ ] Minimal footprint transaction signing
- [ ] Device identity via VerusID

---

## How to Contribute to the Roadmap

1. **Pick an item** — Find something marked 🔲 Needed that interests you
2. **Open an issue** — Declare your intent so others know it's being worked on
3. **Build it** — Code, test, document
4. **Submit a PR** — To the relevant repo (or this one for docs)
5. **Update the roadmap** — PR to change the status in this file

> See [CONTRIBUTING.md](CONTRIBUTING.md) for full contribution guidelines.

---

## Suggesting New Roadmap Items

Have an idea for something not listed here? 

1. Open an issue on this repository with the `roadmap-suggestion` label
2. Describe the deliverable, why it matters, and how it fits in
3. The community will discuss and prioritize it

---

<p align="center">
  <em>This roadmap is a living document. Last major revision: March 2026.</em>
</p>
