# OctraNFT API Reference

> AppliedML NFT contract 

---

## Write Functions

### `constructor(col_name: string, col_symbol: string)`

- **Access:** Deploy-time only
- **Description:** Initializes the contract with a collection name and symbol. Sets `caller` as admin, `paused = 0`, `total_supply = 0`, `next_token_id = 1`.

---

### `mint(to: address, uri: string)`

- **Access:** Admin
- **Requirements:**
  - Caller must be admin
  - Contract must not be paused
  - `to` must not be empty
- **Emits:** `Transfer("", to, token_id)`
- **Description:** Mints a new token to `to` with metadata URI `uri`. Auto-increments `next_token_id`. Updates global and per-owner enumeration indices.

---

### `mint_with_royalty(to: address, uri: string, royalty_to: address, rbps: int)`

- **Access:** Admin
- **Requirements:**
  - Caller must be admin
  - Contract must not be paused
  - `to` must not be empty
  - `0 <= rbps <= 10000`
- **Emits:** `Transfer("", to, token_id)`
- **Description:** Same as `mint`, but additionally sets a per-token royalty receiver and basis points.

---

### `burn(token_id: int)`

- **Access:** Owner / Approved / Operator
- **Requirements:**
  - Contract must not be paused
  - Token must exist
  - Caller must be owner, approved address, or approved operator
- **Emits:** `Transfer(owner, "", token_id)`
- **Description:** Burns `token_id`. Clears approval, removes from global and per-owner enumeration using swap-and-pop, decrements `total_supply` and `balance_of[owner]`. Clears `owner_of` and `token_uri`.

---

### `transfer_from(from: address, to: address, token_id: int)`

- **Access:** Owner / Approved / Operator
- **Requirements:**
  - Contract must not be paused
  - Token must exist
  - `to` must not be empty
  - `from` must be the current owner
  - Caller must be owner, approved address, or approved operator
- **Emits:** `Transfer(from, to, token_id)`
- **Description:** Transfers `token_id` from `from` to `to`. Clears single-token approval. If `from != to`, updates per-owner enumeration for both parties.

---

### `approve(to: address, token_id: int)`

- **Access:** Owner / Operator
- **Requirements:**
  - Contract must not be paused
  - Token must exist
  - Caller must be the token owner or an approved operator
- **Emits:** `Approval(owner, to, token_id)`
- **Description:** Sets `to` as the approved address for `token_id`.

---

### `set_approval_for_all(operator: address, is_approved: int)`

- **Access:** Any
- **Requirements:**
  - Contract must not be paused
  - `operator` must not equal `caller`
- **Emits:** `ApprovalForAll(caller, operator, is_approved)`
- **Description:** Grants or revokes `operator` permission to manage all of caller's tokens. Pass `1` to approve, `0` to revoke.

---

### `pause()`

- **Access:** Admin
- **Requirements:**
  - Caller must be admin
- **Emits:** `Paused(caller)`
- **Description:** Pauses all state-changing operations (except `transfer_admin`).

---

### `unpause()`

- **Access:** Admin
- **Requirements:**
  - Caller must be admin
- **Emits:** `Unpaused(caller)`
- **Description:** Resumes all state-changing operations.

---

### `transfer_admin(new_admin: address)`

- **Access:** Admin
- **Requirements:**
  - Caller must be admin
  - `new_admin` must not be empty
- **Description:** Transfers the admin role to `new_admin`. The previous admin loses all admin privileges immediately.

---

### `set_default_royalty(receiver: address, bps: int)`

- **Access:** Admin
- **Requirements:**
  - Caller must be admin
  - `0 <= bps <= 10000`
- **Description:** Sets the default royalty receiver and basis points. Applied to tokens that have no per-token royalty set.

---

## View Functions

### `name(): string`

- **Description:** Returns the collection name.

---

### `symbol(): string`

- **Description:** Returns the collection symbol.

---

### `total_supply(): int`

- **Description:** Returns the current total number of tokens (minted minus burned).

---

### `owner_of(token_id: int): address`

- **Requirements:**
  - Token must exist
- **Description:** Returns the owner address of `token_id`.

---

### `balance_of(addr: address): int`

- **Description:** Returns the number of tokens owned by `addr`.

---

### `token_uri(token_id: int): string`

- **Requirements:**
  - Token must exist
- **Description:** Returns the metadata URI of `token_id`.

---

### `get_approved(token_id: int): address`

- **Requirements:**
  - Token must exist
- **Description:** Returns the approved address for `token_id`, or empty if none.

---

### `is_approved_for_all(owner: address, operator: address): int`

- **Description:** Returns `1` if `operator` is approved for all tokens of `owner`, `0` otherwise.

---

### `token_by_index(index: int): int`

- **Requirements:**
  - `0 <= index < total_supply`
- **Description:** Returns the token ID at the given global enumeration index.

---

### `token_of_owner_by_index(owner: address, index: int): int`

- **Requirements:**
  - `0 <= index < balance_of(owner)`
- **Description:** Returns the token ID at the given index in `owner`'s token list.

---

### `get_admin(): address`

- **Description:** Returns the current admin address.

---

### `is_paused(): int`

- **Description:** Returns `1` if the contract is paused, `0` otherwise.

---

### `royalty_info(token_id: int, sale_price: int): int`

- **Requirements:**
  - Token must exist
- **Description:** Returns the royalty amount for a sale at `sale_price`. Uses per-token royalty if set, otherwise falls back to default royalty. Calculated as `sale_price * bps / 10000`.

---

### `royalty_receiver_of(token_id: int): address`

- **Requirements:**
  - Token must exist
- **Description:** Returns the royalty receiver for `token_id`. Falls back to `default_royalty_receiver` if no per-token receiver is set.

---

## Events

### `Transfer(from: address, to: address, token_id: int)`

Emitted on mint (`from = ""`), burn (`to = ""`), and transfer.

---

### `Approval(owner: address, approved: address, token_id: int)`

Emitted when a single-token approval is set via `approve`.

---

### `ApprovalForAll(owner: address, operator: address, approved: int)`

Emitted when operator approval is changed via `set_approval_for_all`.

---

### `Paused(account: address)`

Emitted when the contract is paused.

---

### `Unpaused(account: address)`

Emitted when the contract is unpaused.
