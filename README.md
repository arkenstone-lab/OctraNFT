# OctraNFT

> **Warning**: This is an experimental project for personal testing purposes only. Not audited, not intended for production use.

NFT contract for the **Octra**, written in AppliedML (`.aml`).
This contract is currently under verification.

## Features

| Category | Capabilities |
|---|---|
| **Core** | `mint`, `burn`, `transfer_from`, `approve`, `set_approval_for_all` |
| **Metadata** | `name`, `symbol`, `token_uri` |
| **Enumeration** | `token_by_index`, `token_of_owner_by_index` |
| **Royalty** | Per-token + default royalty |
| **Admin** | `pause` / `unpause`, `transfer_admin` |

## Quick Start

### Compile

```bash
curl -X POST https://devnet-rpc.octra.net/compile \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"compile","params":{"code":"<.aml source>"},"id":1}'
```

### Deploy

Use the Octra webcli Dev Tools to deploy with constructor parameters:

| Parameter | Type | Description |
|---|---|---|
| `col_name` | `string` | Collection name |
| `col_symbol` | `string` | Collection symbol |

### Usage Examples

**Mint a token**
```json
{
  "method": "call",
  "params": {
    "function": "mint",
    "args": ["<recipient_address>", "ipfs://Qm.../metadata.json"]
  }
}
```

**Transfer a token**
```json
{
  "method": "call",
  "params": {
    "function": "transfer_from",
    "args": ["<from>", "<to>", 1]
  }
}
```

**Query token owner (view call)**
```json
{
  "method": "view",
  "params": {
    "function": "owner_of",
    "args": [1]
  }
}
```

## Contract Overview

### State

| Field | Type | Description |
|---|---|---|
| `name` | `string` | Collection name |
| `symbol` | `string` | Collection symbol |
| `admin` | `address` | Contract administrator |
| `paused` | `int` | 1 = paused, 0 = active |
| `owner_of` | `map[int]address` | Token ID → owner |
| `token_uri` | `map[int]string` | Token ID → metadata URI |
| `total_supply` | `int` | Current number of tokens |
| `next_token_id` | `int` | Auto-increment counter |
| `balance_of` | `map[address]int` | Address → token count |
| `approved` | `map[int]address` | Token ID → approved spender |
| `approved_all` | `map[string]int` | "owner:operator" → 1/0 |
| `token_by_index` | `map[int]int` | Global index → token ID |
| `token_index` | `map[int]int` | Token ID → global index |
| `owner_tokens` | `map[string]int` | "owner:idx" → token ID |
| `owner_token_index` | `map[int]int` | Token ID → owner index |
| `royalty_receiver` | `map[int]address` | Token ID → royalty receiver |
| `royalty_bps` | `map[int]int` | Token ID → royalty basis points |
| `default_royalty_receiver` | `address` | Fallback royalty receiver |
| `default_royalty_bps` | `int` | Fallback royalty bps |

### Functions

| Function | Access | Description |
|---|---|---|
| `mint(to, uri)` | Admin | Mint a new token |
| `mint_with_royalty(to, uri, royalty_to, rbps)` | Admin | Mint with per-token royalty |
| `burn(token_id)` | Owner / Approved | Burn a token |
| `transfer_from(from, to, token_id)` | Owner / Approved | Transfer a token |
| `approve(to, token_id)` | Owner / Operator | Set single-token approval |
| `set_approval_for_all(operator, flag)` | Any | Set operator approval |
| `pause()` | Admin | Pause all state-changing ops |
| `unpause()` | Admin | Resume operations |
| `transfer_admin(new_admin)` | Admin | Transfer admin role |
| `set_default_royalty(receiver, bps)` | Admin | Set default royalty |
| `name()` | View | Collection name |
| `symbol()` | View | Collection symbol |
| `total_supply()` | View | Total minted (minus burned) |
| `owner_of(token_id)` | View | Owner of a token |
| `balance_of(addr)` | View | Token count of an address |
| `token_uri(token_id)` | View | Metadata URI |
| `get_approved(token_id)` | View | Approved spender |
| `is_approved_for_all(owner, op)` | View | Operator approval status |
| `token_by_index(index)` | View | Token ID at global index |
| `token_of_owner_by_index(owner, idx)` | View | Token ID at owner index |
| `get_admin()` | View | Current admin address |
| `is_paused()` | View | Pause status |
| `royalty_info(token_id, sale_price)` | View | Royalty amount for a sale |
| `royalty_receiver_of(token_id)` | View | Royalty receiver address |

### Events

| Event | Fields |
|---|---|
| `Transfer` | `from: address`, `to: address`, `token_id: int` |
| `Approval` | `owner: address`, `approved: address`, `token_id: int` |
| `ApprovalForAll` | `owner: address`, `operator: address`, `approved: int` |
| `Paused` | `account: address` |
| `Unpaused` | `account: address` |

## How It Works

### Token Lifecycle

```
mint(to, uri)          →  token created, assigned to `to`
transfer_from(A, B, id) →  ownership moves from A to B
approve(spender, id)    →  spender gains transfer right for one token
burn(id)               →  token permanently destroyed
```

Every state-changing function checks `_require_not_paused()` first. If the admin has called `pause()`, all writes are blocked until `unpause()` is called.

### Ownership & Authorization

When `transfer_from` or `burn` is called, the contract checks three levels of permission via `_is_authorized()`:

1. **caller == owner** — the token owner themselves
2. **caller == approved[token_id]** — single-token approval (set via `approve`)
3. **approved_all["owner:caller"] == 1** — operator approval (set via `set_approval_for_all`)

If any of these is true, the action proceeds.

### Enumeration (Swap-and-Pop)

The contract maintains two parallel index structures so tokens can be listed without scanning the entire state:

**Global index** — `token_by_index[i] → token_id`
```
 index:  0   1   2
 token: [5] [3] [8]    ← total_supply = 3
```

**Per-owner index** — `owner_tokens["addr:i"] → token_id`
```
 Alice:0 → 5
 Alice:1 → 8
 Bob:0   → 3
```

When a token is burned or transferred, the last element swaps into the removed slot. This avoids gaps and keeps indices dense:

```
burn(token 3):
  before: [5] [3] [8]    ← index 1 = token 3
  swap:   [5] [8] [8]    ← last token (8) fills the gap
  pop:    [5] [8]         ← total_supply = 2
```

### Royalty

Each token can have its own royalty setting, or fall back to a contract-wide default:

```
royalty_info(token_id, sale_price):
  if royalty_receiver[token_id] exists → use per-token bps
  else                                → use default_royalty_bps
  return sale_price * bps / 10000
```

`bps` = basis points. 500 bps = 5%, 1000 bps = 10%.

---

## AppliedML Syntax Guide

This contract is written in **AppliedML** (`.aml`), a smart contract language for Octra.

### Contract Structure

```
contract OctraNFT {
  state { ... }         // persistent storage declarations
  event Transfer(...)   // event definitions
  constructor(...) { }  // runs once at deploy
  fn mint(...) { }      // write functions (state-changing)
  view fn name() { }    // read-only functions
}
```

### Types

| Type | Description | Example |
|---|---|---|
| `int` | Integer | `0`, `10000` |
| `string` | UTF-8 string | `"hello"` |
| `address` | Octra address | `caller`, `self.admin` |
| `map[K]V` | Key-value map | `map[int]address` |

### Keywords

| Keyword | Meaning |
|---|---|
| `self.x` | Read/write state variable `x` |
| `caller` | Address that sent the current transaction |
| `require(cond, msg)` | Revert with `msg` if `cond` is false |
| `emit Event(...)` | Emit an on-chain event |
| `let x = ...` | Local variable binding |
| `concat(a, b)` | String concatenation |
| `to_string(x)` | Convert to string |
| `fn` | State-changing function |
| `view fn` | Read-only function (no state mutation) |

### Map Access Pattern

Maps use bracket syntax. Composite keys are built with `concat`:

```
// simple key
self.owner_of[token_id]

// composite key: "owner_address:operator_address"
let key = concat(to_string(owner), concat(":", to_string(operator)))
self.approved_all[key]
```

### Constructor

Runs exactly once at deployment. Sets initial state:

```
constructor(col_name: string, col_symbol: string) {
  self.admin = caller      // deployer becomes admin
  self.name = col_name
  self.symbol = col_symbol
  self.paused = 0
  self.total_supply = 0
  self.next_token_id = 1
}
```

---

## Security

### Access Control

| Role | Allowed Operations |
|---|---|
| **Admin** | `mint`, `mint_with_royalty`, `pause`, `unpause`, `transfer_admin`, `set_default_royalty` |
| **Token Owner** | `burn`, `transfer_from`, `approve` |
| **Approved Address** | `burn`, `transfer_from` |
| **Approved Operator** | `burn`, `transfer_from`, `approve` |
| **Anyone** | `set_approval_for_all`, all view functions |

- Enumeration state is maintained inline (swap-and-pop pattern) — no exposed state-mutating helpers.
- `pause` halts all write operations except admin functions (`transfer_admin`).

## License

[MIT](LICENSE)
