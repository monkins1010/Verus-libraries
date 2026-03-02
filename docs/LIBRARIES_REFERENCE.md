# Verus Libraries Reference

> Complete reference for all Verus development libraries and their APIs.

---

## Table of Contents

- [Overview](#overview)
- [Library Dependency Map](#library-dependency-map)
- [TypeScript / JavaScript Libraries](#typescript--javascript-libraries)
- [Rust Libraries](#rust-libraries)
- [Mobile SDKs](#mobile-sdks)
- [Solidity / Ethereum Bridge](#solidity--ethereum-bridge)
- [Infrastructure Services](#infrastructure-services)
- [Needed Libraries](#needed-libraries)
- [RPC Method Quick Reference](#rpc-method-quick-reference)

---

## Overview

Verus libraries are organized by language and purpose. All libraries ultimately communicate with `verusd` via JSON-RPC or interact with the Verus protocol through cryptographic operations.

| Language | Libraries Available | Primary Use Case |
|---|---|---|
| **TypeScript/JS** | 5+ libraries | Web apps, mobile apps, browser extensions |
| **Rust** | 3+ libraries | Performance-critical, cross-platform, mobile FFI |
| **Swift** | 1 library | iOS native development |
| **Kotlin** | 1 library | Android native development |
| **C++** | verusd itself | Core protocol, daemon |
| **Solidity** | 1 library | Ethereum bridge contracts |
| **Python** | 🔲 Needed | Scripting, data analysis, backends |
| **Go** | 🔲 Needed | Backend services, infrastructure |
| **C# / .NET** | 🔲 Needed | Unity games, enterprise apps |

---

## Library Dependency Map

```
Application Code (Your App)
    │
    ├── verus-typescript-primitives (data structures)
    │       └── Used by: verusid-ts-client, verusd-rpc-ts-client, Verus Mobile
    │
    ├── verusd-rpc-ts-client (RPC communication)
    │       └── Used by: Application code, backend services
    │
    ├── verusid-ts-client (VerusID operations)
    │       ├── Uses: verus-typescript-primitives
    │       └── Used by: Login/consent flows, identity management
    │
    ├── react-native-verus (mobile native bridge)
    │       ├── Uses: verus-android-wallet-sdk OR verus-swift-wallet-sdk
    │       └── Used by: Verus Mobile
    │
    └── [WASM Crypto Library] (🔲 NEEDED)
            ├── Uses: librustzcash (compiled to WASM)
            └── Would be used by: Browser extensions, web apps
```

---

## TypeScript / JavaScript Libraries

### verus-typescript-primitives

> A collection of classes to organize Verus-related data in JS/TS.

| Detail | Value |
|---|---|
| **Repository** | [github.com/VerusCoin/verus-typescript-primitives](https://github.com/VerusCoin/verus-typescript-primitives) |
| **npm** | `verus-typescript-primitives` |
| **License** | MIT |
| **Language** | TypeScript |

**What it provides:**
- Typed classes for Verus data structures (identities, currencies, transactions)
- Serialization/deserialization of Verus protocol objects
- Shared types used by other Verus TS libraries

**Key classes:**
- `IdentityDefinition` — VerusID structure
- `CurrencyDefinition` — Currency/token structure
- `TransactionBuilder` — Transaction construction helpers
- Various address and key utilities

**Installation:**
```bash
npm install verus-typescript-primitives
```

---

### verusd-rpc-ts-client

> TypeScript implementation of a verusd RPC client.

| Detail | Value |
|---|---|
| **Repository** | [github.com/VerusCoin/verusd-rpc-ts-client](https://github.com/VerusCoin/verusd-rpc-ts-client) |
| **npm** | `verusd-rpc-ts-client` |
| **License** | MIT |
| **Language** | TypeScript |

**What it provides:**
- Full RPC client for communicating with verusd
- Typed method calls and responses
- Connection management

**Usage:**
```typescript
import { VerusdRpcInterface } from 'verusd-rpc-ts-client';

const client = new VerusdRpcInterface("http://127.0.0.1:27486", {
  auth: { user: "rpcuser", pass: "rpcpassword" }
});

// Typed RPC calls
const info = await client.getInfo();
const identity = await client.getIdentity("myname@");
const currency = await client.getCurrency("VRSC");
```

---

### verusid-ts-client

> VerusID client for login, signing, and identity operations.

| Detail | Value |
|---|---|
| **Repository** | [github.com/VerusCoin/verusid-ts-client](https://github.com/VerusCoin/verusid-ts-client) |
| **npm** | `verusid-ts-client` |
| **License** | MIT |
| **Language** | TypeScript |

**What it provides:**
- VerusID login consent request creation
- Signature verification
- Identity operation helpers

**Key use case:** Adding "Login with VerusID" to websites and applications.

---

### verus-login-consent-client

> Client-side Verus Desktop plugin for login with VerusID.

| Detail | Value |
|---|---|
| **Repository** | [github.com/VerusCoin/verus-login-consent-client](https://github.com/VerusCoin/verus-login-consent-client) |
| **License** | MIT |
| **Language** | JavaScript |

**What it provides:**
- Desktop-side implementation of VerusID login consent
- Packages and sends data to the Verus API cloud server
- Handles the wallet-side of the login flow

---

## Rust Libraries

### rust_verusd_rpc_server

> A library to create a Verus RPC server in Rust.

| Detail | Value |
|---|---|
| **Repository** | [github.com/VerusCoin/rust_verusd_rpc_server](https://github.com/VerusCoin/rust_verusd_rpc_server) |
| **License** | MIT |
| **Language** | Rust |

---

### librustzcash (Verus Fork)

> Core cryptographic library for Zcash/Verus Sapling operations.

| Detail | Value |
|---|---|
| **Repository** | [github.com/VerusCoin/librustzcash](https://github.com/VerusCoin/librustzcash) |
| **License** | Other (see repo) |
| **Language** | Rust |

**What it provides:**
- Key derivation and management
- Transaction proving and verification (zk-SNARKs)
- Sapling note encryption/decryption
- Payment address generation

**Critical importance:** This is the library that needs to be compiled to WASM to enable browser-based development.

---

### verus-lightclient-ffi

> FFI (Foreign Function Interface) layer for light client operations.

| Detail | Value |
|---|---|
| **Repository** | [github.com/VerusCoin/verus-lightclient-ffi](https://github.com/VerusCoin/verus-lightclient-ffi) |
| **License** | MIT |
| **Language** | Rust |

**What it provides:**
- C-compatible FFI layer over librustzcash
- Used by mobile SDKs (Swift and Kotlin) to access Rust crypto functions

---

## Mobile SDKs

### verus-swift-wallet-sdk (iOS)

| Detail | Value |
|---|---|
| **Repository** | [github.com/VerusCoin/verus-swift-wallet-sdk](https://github.com/VerusCoin/verus-swift-wallet-sdk) |
| **License** | MIT |
| **Language** | Swift |

### verus-android-wallet-sdk (Android)

| Detail | Value |
|---|---|
| **Repository** | [github.com/VerusCoin/verus-android-wallet-sdk](https://github.com/VerusCoin/verus-android-wallet-sdk) |
| **License** | MIT |
| **Language** | Kotlin |

### react-native-verus (Cross-Platform Bridge)

| Detail | Value |
|---|---|
| **Repository** | [github.com/VerusCoin/react-native-verus](https://github.com/VerusCoin/react-native-verus) |
| **License** | MIT |
| **Language** | C (with React Native bindings) |

**How they fit together:**
```
React Native App
    └── react-native-verus
            ├── (Android) → verus-android-wallet-sdk → verus-lightclient-ffi → librustzcash
            └── (iOS)     → verus-swift-wallet-sdk   → verus-lightclient-ffi → librustzcash
```

---

## Solidity / Ethereum Bridge

### Verus-Ethereum-Contracts

| Detail | Value |
|---|---|
| **Repository** | [github.com/VerusCoin/Verus-Ethereum-Contracts](https://github.com/VerusCoin/Verus-Ethereum-Contracts) |
| **Language** | Solidity |

**What it provides:**
- Smart contracts deployed on Ethereum for the Verus↔Ethereum bridge
- Handles cross-chain proof verification
- Manages bridged token minting/burning

---

## Infrastructure Services

### lightwalletd

| Detail | Value |
|---|---|
| **Repository** | [github.com/VerusCoin/lightwalletd](https://github.com/VerusCoin/lightwalletd) |
| **License** | MIT |
| **Language** | C++ |

**What it provides:**
- Bandwidth-efficient interface to the Verus blockchain
- Compact block streaming for light wallets
- Used by mobile wallets for efficient syncing

### Verusbridgekeeper

| Detail | Value |
|---|---|
| **Repository** | [github.com/VerusCoin/Verusbridgekeeper](https://github.com/VerusCoin/Verusbridgekeeper) |
| **Language** | JavaScript |

**What it provides:**
- Bridge operator service between Verus and Ethereum
- Relays proofs between chains
- Anyone can run a bridgekeeper node

---

## Needed Libraries

These libraries don't exist yet and are needed for ecosystem growth. See the [Roadmap](../ROADMAP.md) for full details.

| Library | Language | Priority | Description |
|---|---|---|---|
| **WASM Crypto** | Rust → WASM | 🔴 Critical | librustzcash compiled to WebAssembly |
| **Python RPC Client** | Python | 🟡 High | Pythonic verusd RPC wrapper |
| **Go RPC Client** | Go | 🟡 High | Go verusd RPC wrapper |
| **Comprehensive Rust SDK** | Rust | 🟡 High | Full Rust client SDK |
| **C# / .NET SDK** | C# | 🟢 Medium | For Unity and enterprise |
| **Java SDK** | Java / Kotlin | 🟢 Medium | For JVM backends |
| **Node.js WASM bindings** | JS/TS | 🟡 High | JS wrapper around WASM crypto |
| **React Components** | TypeScript | 🟢 Medium | Ready-made UI components for Verus |

---

## RPC Method Quick Reference

> *This section will be expanded into a full reference. For now, here are the key method categories.*

### Blockchain
| Method | Description |
|---|---|
| `getinfo` | General blockchain information |
| `getblock` | Get block data by hash or height |
| `getblockcount` | Current block height |
| `getblockhash` | Get hash for a block height |
| `getbestblockhash` | Hash of the current chain tip |
| `getblockchaininfo` | Detailed chain state |

### Identity
| Method | Description |
|---|---|
| `getidentity` | Get identity data by name or i-address |
| `listidentities` | List identities in wallet |
| `registeridentity` | Register a new VerusID |
| `updateidentity` | Update identity data |
| `revokeidentity` | Revoke an identity |
| `recoveridentity` | Recover a revoked identity |
| `signmessage` | Sign a message with an identity |
| `verifymessage` | Verify a signed message |

### Currency
| Method | Description |
|---|---|
| `getcurrency` | Get currency information |
| `listcurrencies` | List all currencies |
| `definecurrency` | Define a new currency |
| `sendcurrency` | Send or convert currencies |
| `getcurrencyconverters` | Get available conversion paths |
| `estimateconversion` | Estimate conversion amounts |

### Wallet
| Method | Description |
|---|---|
| `getbalance` | Get wallet balance |
| `sendtoaddress` | Send VRSC to an address |
| `z_sendmany` | Send with optional shielding |
| `getnewaddress` | Generate a new address |
| `z_getnewaddress` | Generate a new shielded address |
| `dumpprivkey` | Export private key |
| `importprivkey` | Import private key |

### Raw Transactions
| Method | Description |
|---|---|
| `createrawtransaction` | Create an unsigned transaction |
| `signrawtransaction` | Sign a raw transaction |
| `sendrawtransaction` | Broadcast a signed transaction |
| `decoderawtransaction` | Decode transaction hex |

### Mining / Staking
| Method | Description |
|---|---|
| `setgenerate` | Start/stop mining or staking |
| `getmininginfo` | Mining/staking status |
| `getblocktemplate` | Get block template for mining |

### Network
| Method | Description |
|---|---|
| `getpeerinfo` | Connected peer information |
| `getnetworkinfo` | Network status |
| `addnode` | Add a peer node |

> **Full RPC documentation with examples in multiple languages is needed — see [Roadmap](../ROADMAP.md) Phase 2.**

---

<p align="center">
  <em>This reference will grow as more libraries are built. <a href="../CONTRIBUTING.md">Contribute</a> to help expand it.</em>
</p>
