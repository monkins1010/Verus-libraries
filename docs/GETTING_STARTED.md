# Getting Started with Verus Development

> Go from zero to building on Verus in 15 minutes.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Option 1: Quick Start (No Daemon)](#option-1-quick-start-no-daemon)
- [Option 2: Full Node Setup](#option-2-full-node-setup)
- [Your First RPC Call](#your-first-rpc-call)
- [Working with VerusID](#working-with-verusid)
- [Working with Currencies](#working-with-currencies)
- [Using the TypeScript Libraries](#using-the-typescript-libraries)
- [Next Steps](#next-steps)

---

## Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| Node.js | v18+ | For JavaScript/TypeScript development |
| npm or yarn | Latest | Package management |
| Git | Latest | Version control |
| verusd | Latest | Verus daemon (for full node development) |

---

## Option 1: Quick Start (No Daemon)

If you want to start exploring Verus without running a full node, you can connect to a public API endpoint.

### Install the TypeScript RPC Client

```bash
mkdir my-verus-app && cd my-verus-app
npm init -y
npm install verusd-rpc-ts-client verus-typescript-primitives
```

### Make Your First Query

```typescript
// index.ts
import { VerusdRpcInterface } from 'verusd-rpc-ts-client';

// Connect to a public Verus API endpoint
const verus = new VerusdRpcInterface("https://api.verus.io");

async function main() {
  // Get blockchain info
  const info = await verus.getInfo();
  console.log("Verus blockchain info:", info);

  // Get a VerusID
  const identity = await verus.getIdentity("Verus Coin Foundation@");
  console.log("Identity:", identity);
}

main().catch(console.error);
```

> **Note:** Public API endpoints may have rate limits. For production development, run your own node.

---

## Option 2: Full Node Setup

### 1. Download and Install verusd

- **Desktop wallet (includes daemon):** [verus.io/wallet](https://verus.io/wallet)
- **CLI daemon only:** [github.com/VerusCoin/VerusCoin/releases](https://github.com/VerusCoin/VerusCoin/releases)

### 2. Start the Daemon

```bash
# Linux/macOS
./verusd -daemon

# Windows
verusd.exe -daemon
```

### 3. Wait for Sync

The first sync may take several hours. Check progress:

```bash
./verus getinfo
```

Look for `"blocks"` approaching `"longestchain"`.

### 4. Configure RPC Access

The daemon creates a config file with RPC credentials:

- **Linux:** `~/.komodo/VRSC/VRSC.conf`
- **macOS:** `~/Library/Application Support/Komodo/VRSC/VRSC.conf`  
- **Windows:** `%APPDATA%\Komodo\VRSC\VRSC.conf`

Relevant settings:
```
rpcuser=your_rpc_username
rpcpassword=your_rpc_password
rpcport=27486
rpcallowip=127.0.0.1
```

---

## Your First RPC Call

### Using cURL

```bash
curl -X POST http://127.0.0.1:27486 \
  -u "rpcuser:rpcpassword" \
  -H "Content-Type: application/json" \
  -d '{"method": "getinfo", "params": [], "id": 1}'
```

### Using JavaScript

```javascript
const axios = require('axios');

async function rpcCall(method, params = []) {
  const response = await axios.post('http://127.0.0.1:27486', {
    method,
    params,
    id: 1
  }, {
    auth: {
      username: 'rpcuser',
      password: 'rpcpassword'
    }
  });
  return response.data.result;
}

// Get blockchain info
const info = await rpcCall('getinfo');
console.log(`Block height: ${info.blocks}`);

// Get a VerusID
const identity = await rpcCall('getidentity', ['YourName@']);
console.log(identity);

// Get currency info
const currency = await rpcCall('getcurrency', ['VRSC']);
console.log(currency);
```

### Using Python

```python
import requests

def rpc_call(method, params=None):
    response = requests.post(
        'http://127.0.0.1:27486',
        json={'method': method, 'params': params or [], 'id': 1},
        auth=('rpcuser', 'rpcpassword')
    )
    return response.json()['result']

# Get blockchain info
info = rpc_call('getinfo')
print(f"Block height: {info['blocks']}")

# Get a VerusID
identity = rpc_call('getidentity', ['YourName@'])
print(identity)
```

---

## Working with VerusID

VerusID is Verus's decentralized identity system. Here are common operations:

### Get an Identity

```bash
# CLI
./verus getidentity "YourName@"
```

```javascript
// JavaScript
const id = await rpcCall('getidentity', ['YourName@']);
console.log(id.identity.name);           // "YourName"
console.log(id.identity.identityaddress); // i-address
console.log(id.identity.primaryaddresses); // associated addresses
```

### Register a New Identity

```bash
# CLI (requires VRSC for registration)
./verus registeridentity '{
  "txid": "commitment_txid",
  "namereservation": {
    "name": "myname",
    "salt": "hex_salt",
    "referral": ""
  },
  "identity": {
    "name": "myname",
    "primaryaddresses": ["RPrimaryAddress"],
    "minimumsignatures": 1
  }
}'
```

### Store Data in an Identity

```javascript
// Update identity with content map data
await rpcCall('updateidentity', [{
  "name": "myname",
  "contentmap": {
    "key_hash": "value_hash"
  }
}]);
```

---

## Working with Currencies

### Get Currency Information

```bash
./verus getcurrency "Bridge.vETH"
```

```javascript
const currency = await rpcCall('getcurrency', ['Bridge.vETH']);
console.log(currency.name);
console.log(currency.currencyid);
console.log(currency.bestcurrencystate); // current supply, reserves, etc.
```

### Send Currency

```javascript
// Send VRSC
await rpcCall('sendcurrency', ['*', [
  {
    "address": "RecipientAddress@",
    "amount": 1.0,
    "currency": "VRSC"
  }
]]);

// Convert between currencies
await rpcCall('sendcurrency', ['*', [
  {
    "address": "YourAddress@",
    "amount": 10.0,
    "currency": "VRSC",
    "convertto": "Bridge.vETH"
  }
]]);
```

---

## Using the TypeScript Libraries

### verus-typescript-primitives

Provides typed data structures for Verus objects:

```typescript
import { 
  IdentityDefinition, 
  CurrencyDefinition,
  TransactionBuilder 
} from 'verus-typescript-primitives';

// Work with structured, typed Verus data
const identity = new IdentityDefinition({
  name: "myname",
  primaryaddresses: ["RPrimaryAddress"],
  minimumsignatures: 1
});
```

### verusid-ts-client

For VerusID login and consent flows:

```typescript
import { VerusIdInterface } from 'verusid-ts-client';

// Create a login request
const loginRequest = await verusId.createLoginConsentRequest({
  challenge: {
    // VerusID challenge parameters
  }
});

// Verify a login response
const isValid = await verusId.verifyLoginConsentResponse(signedResponse);
```

### verusd-rpc-ts-client

Full RPC client:

```typescript
import { VerusdRpcInterface } from 'verusd-rpc-ts-client';

const client = new VerusdRpcInterface("http://127.0.0.1:27486", {
  auth: { user: "rpcuser", pass: "rpcpassword" }
});

const blockCount = await client.getBlockCount();
const identity = await client.getIdentity("myname@");
const currency = await client.getCurrency("VRSC");
```

---

## Next Steps

| What to do | Resource |
|---|---|
| **Learn the architecture** | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **Browse all RPC methods** | [LIBRARIES_REFERENCE.md](LIBRARIES_REFERENCE.md) |
| **Add VerusID login to your app** | *Guide coming soon — see Roadmap* |
| **Build a web extension** | *Depends on WASM library — see Roadmap* |
| **Explore the ecosystem** | [README.md Ecosystem Section](../README.md#-ecosystem--community-projects) |
| **Contribute** | [CONTRIBUTING.md](../CONTRIBUTING.md) |
| **Use AI to help you build** | [AI_DEVELOPMENT_GUIDE.md](AI_DEVELOPMENT_GUIDE.md) |
| **Join the community** | [Discord](https://discord.gg/veruscoin) |

---

> **Tip:** If you're using an AI assistant, feed it this getting started guide plus the [Architecture doc](ARCHITECTURE.md) and the source code of whichever library you're working with. It will be able to generate working code much faster with this context.

---

<p align="center">
  <em>Questions? Open an issue or ask in the <a href="https://discord.gg/veruscoin">Verus Discord</a> developer channel.</em>
</p>
