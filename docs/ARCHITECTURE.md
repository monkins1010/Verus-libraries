# Verus Technical Architecture

> A deep dive into how Verus works and where libraries fit into the stack.

---

## Table of Contents

- [Protocol Overview](#protocol-overview)
- [The Verus Daemon (verusd)](#the-verus-daemon-verusd)
- [Client Architecture Patterns](#client-architecture-patterns)
- [Library Stack Map](#library-stack-map)
- [Mobile Architecture](#mobile-architecture)
- [Web Architecture](#web-architecture)
- [Browser Extension Architecture](#browser-extension-architecture)
- [Cross-Chain Bridge Architecture](#cross-chain-bridge-architecture)
- [Light Client Architecture](#light-client-architecture)
- [Key Technical Concepts](#key-technical-concepts)

---

## Protocol Overview

Verus is a UTXO-based blockchain forked from Zcash/Komodo with massive protocol-level extensions. Unlike Ethereum-style blockchains, Verus implements its advanced features (identity, currencies, DeFi, privacy) at the **consensus layer in C++**, not via smart contracts.

```
┌─────────────────────────────────────────────────────────────┐
│                     VERUS PROTOCOL                          │
├──────────┬──────────┬──────────┬──────────┬────────────────┤
│ Identity │ Currency │   DeFi   │ Privacy  │    PBaaS       │
│ (VerusID)│ (Tokens) │  (AMM)   │(zk-SNARK)│ (Blockchains)  │
├──────────┴──────────┴──────────┴──────────┴────────────────┤
│              UTXO Model + Hybrid PoW/PoS Consensus          │
├─────────────────────────────────────────────────────────────┤
│                    Networking (P2P)                          │
└─────────────────────────────────────────────────────────────┘
```

### Key Protocol Features

| Feature | Implementation | How It Works |
|---|---|---|
| **VerusID** | Consensus-level identity | Named identities on-chain with revocation, recovery, and data storage |
| **Multi-Currency** | Protocol-level token system | Define and launch currencies/tokens without smart contracts |
| **Basket Currencies** | Fractional reserve AMM | Protocol-level liquidity pools with deterministic pricing |
| **Privacy** | zk-SNARK shielded transactions | Transparent and shielded value pools (like Zcash Sapling) |
| **PBaaS** | Public Blockchains as a Service | Launch independent blockchains that share Verus security |
| **Ethereum Bridge** | Cross-chain proof protocol | Trustless bridge to Ethereum via notarization proofs |

---

## The Verus Daemon (verusd)

`verusd` is the core node software, written in C++. It:

- Validates and relays transactions
- Maintains the UTXO set and blockchain state
- Implements all protocol features  
- Exposes a **JSON-RPC API** for external interaction
- Manages wallet functionality (optional)

### JSON-RPC Interface

All interaction with Verus goes through the daemon's RPC interface:

```
Application → HTTP POST (JSON-RPC) → verusd:27486 → Response
```

**Example RPC call:**
```bash
curl -X POST http://127.0.0.1:27486 \
  -u "rpcuser:rpcpassword" \
  -H "Content-Type: application/json" \
  -d '{
    "method": "getidentity",
    "params": ["MyIdentity@"],
    "id": 1
  }'
```

**Key RPC categories:**
- **Blockchain:** `getblock`, `getblockcount`, `getinfo`
- **Identity:** `getidentity`, `registeridentity`, `updateidentity`
- **Currency:** `getcurrency`, `definecurrency`, `sendcurrency`
- **Wallet:** `sendtoaddress`, `z_sendmany`, `signrawtransaction`
- **Mining/Staking:** `setgenerate`, `getmininginfo`
- **Network:** `getpeerinfo`, `addnode`
- **Raw Transactions:** `createrawtransaction`, `signrawtransaction`, `sendrawtransaction`

---

## Client Architecture Patterns

There are three main patterns for how applications interact with Verus:

### Pattern 1: Direct RPC (Full Node)
```
Application → JSON-RPC → verusd (local/remote)
```
- **Used by:** Desktop wallets, backend services, infrastructure
- **Pros:** Full feature access, no intermediaries
- **Cons:** Requires running a full node (or trusting a remote one)

### Pattern 2: Light Client via API Server
```
Mobile App → HTTPS → API Cloud Server → JSON-RPC → verusd
```
- **Used by:** Verus Mobile
- **Pros:** No blockchain sync, works on mobile
- **Cons:** Depends on API server availability
- **How Verus does it:** The mobile app creates and signs transactions locally, then sends raw signed transactions to the API server for broadcast. The API server runs verusd without wallet functionality.

### Pattern 3: Client-Side WASM (Future)
```
Browser App → WASM Module (in-browser) → Raw TX → API Server → verusd
```
- **Used by:** Browser extensions, web apps (when WASM library is built)
- **Pros:** Fully client-side crypto, no daemon needed, works everywhere
- **Cons:** WASM library needs to be built (see Roadmap Phase 1.1)

---

## Library Stack Map

```
┌─────────────────────────────────────────────────────────────────┐
│                     YOUR APPLICATION                            │
│          (Web App / Mobile App / Extension / Game / Bot)        │
└─────────────────────┬───────────────────────────────────────────┘
                      │ imports
┌─────────────────────▼───────────────────────────────────────────┐
│                  SDK LIBRARIES                                   │
│                                                                  │
│  ┌──────────────────────┐  ┌──────────────────────────────────┐ │
│  │  verus-typescript-   │  │  verusd-rpc-ts-client            │ │
│  │  primitives           │  │  (RPC communication)             │ │
│  │  (data structures)    │  │                                  │ │
│  └──────────┬───────────┘  └──────────────┬───────────────────┘ │
│             │                              │                     │
│  ┌──────────▼───────────┐                  │                     │
│  │  verusid-ts-client   │                  │                     │
│  │  (identity ops)       │                  │                     │
│  └──────────────────────┘                  │                     │
└─────────────────────────────────┬──────────┘─────────────────────┘
                                  │ JSON-RPC
┌─────────────────────────────────▼───────────────────────────────┐
│                      verusd (daemon)                             │
│  Consensus · Identity · Currency · DeFi · Privacy · Bridge      │
└─────────────────────────────────────────────────────────────────┘
```

---

## Mobile Architecture

The Verus Mobile app (React Native) uses a layered architecture:

```
┌──────────────────────────────────────────────────────┐
│              Verus Mobile (React Native)              │
├──────────────────────────────────────────────────────┤
│          verus-typescript-primitives                   │
│          verusid-ts-client                            │
│          verusd-rpc-ts-client                         │
├──────────────────────────────────────────────────────┤
│          react-native-verus (native bridge)           │
├──────────────┬───────────────────────┬───────────────┤
│   Android    │                       │     iOS       │
│ verus-android│                       │ verus-swift-  │
│ -wallet-sdk  │                       │ wallet-sdk    │
│  (Kotlin)    │                       │  (Swift)      │
├──────────────┤                       ├───────────────┤
│ verus-light- │                       │ verus-light-  │
│ client-ffi   │                       │ client-ffi    │
│   (Rust)     │                       │   (Rust)      │
├──────────────┴───────────────────────┴───────────────┤
│              librustzcash (Rust)                       │
│         (Cryptographic operations)                     │
└──────────────────────────────────────────────────────┘
                         │
                    HTTPS API
                         │
┌────────────────────────▼─────────────────────────────┐
│           Verus API Cloud Server                      │
│           (verusd, no wallet, relay only)              │
└──────────────────────────────────────────────────────┘
```

**Key insight:** The mobile app signs everything locally. The API server is just a relay — it never has access to private keys.

---

## Web Architecture

### Current (requires backend daemon):
```
Website (JS) → fetch() → Your Server (verusd running) → Blockchain
```

### Future (with WASM library):
```
Website (JS) → WASM module (in browser) → signed TX → API relay → Blockchain
```

The WASM library will enable:
- **Web extensions** (Chrome/Firefox wallets)
- **Static websites** that can sign transactions
- **Serverless apps** that interact with Verus
- **Any JavaScript environment** (Node.js, Deno, Bun, browsers)

---

## Browser Extension Architecture

> *Depends on the WASM Crypto Library (Roadmap Phase 1.1)*

```
┌──────────────────────────────────────────────┐
│            Browser Extension                  │
│  ┌────────────────────────────────────────┐  │
│  │  Popup UI (React/Vue/Svelte)           │  │
│  │  - Account management                  │  │
│  │  - Transaction signing                 │  │
│  │  - Currency management                 │  │
│  └────────────────┬───────────────────────┘  │
│                   │                           │
│  ┌────────────────▼───────────────────────┐  │
│  │  Background Service Worker             │  │
│  │  - Key storage (encrypted)             │  │
│  │  - WASM crypto module                  │  │
│  │  - RPC communication                   │  │
│  │  - Content script injection            │  │
│  └────────────────┬───────────────────────┘  │
│                   │                           │
│  ┌────────────────▼───────────────────────┐  │
│  │  Content Script (injected into pages)  │  │
│  │  - window.verus provider API           │  │
│  │  - dApp connection requests            │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
```

---

## Cross-Chain Bridge Architecture

The Verus↔Ethereum bridge enables trustless cross-chain transfers:

```
┌─────────────┐                          ┌──────────────┐
│   Verus      │                          │   Ethereum   │
│  Blockchain  │◄──── Notarization ──────►│  Blockchain  │
│              │         Proofs           │              │
│  verusd      │                          │  Bridge      │
│              │                          │  Contracts   │
└──────┬──────┘                          └──────┬───────┘
       │                                        │
       │        ┌──────────────────┐            │
       └────────┤  Bridgekeeper    ├────────────┘
                │  (relay service) │
                └──────────────────┘
```

**Components:**
- **Verus-Ethereum-Contracts** — Solidity contracts on Ethereum
- **Verusbridgekeeper** — Node.js service that relays proofs between chains
- **verusd** — Native bridge support at the protocol level

---

## Light Client Architecture

For bandwidth-efficient blockchain access:

```
Light Wallet ──► lightwalletd ──► verusd (full node)
  (app)          (proxy server)    (blockchain)
```

**lightwalletd** provides:
- Compact block streaming
- Transaction detection without full chain download
- Bandwidth-efficient sync for mobile and embedded devices

---

## Key Technical Concepts

### UTXO Model
Verus uses the Unspent Transaction Output (UTXO) model (like Bitcoin), not an account model (like Ethereum). This affects how transactions are constructed and how libraries interact with the chain.

### VerusID
VerusIDs are named, on-chain identities that can:
- Hold funds at a human-readable address (e.g., `MyName@`)
- Store arbitrary data
- Be revoked and recovered
- Define multi-signature authorities
- Act as decentralized login credentials

### Currencies & Baskets
Verus supports protocol-level token creation and fractional reserve "basket" currencies that function as automatic market makers with deterministic pricing.

### zk-SNARK Privacy
Built on Zcash's Sapling protocol, Verus supports fully shielded transactions where sender, receiver, and amount are all hidden.

### PBaaS (Public Blockchains as a Service)
Any Verus currency can optionally launch its own blockchain that inherits Verus's security through merge-mining and cross-chain notarization.

---

<p align="center">
  <em>For questions about architecture, open an issue or visit the <a href="https://discord.gg/veruscoin">Verus Discord</a>.</em>
</p>
