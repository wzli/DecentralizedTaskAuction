# DecentralizedTaskAuction

Experimental, work-in-progress prototype exploring decentralized reverse-auction task allocation with an [ink!](https://use.ink/) smart contract, a `subxt` Rust client targeting a companion Substrate pallet, a greedy bid-optimization library, and a standalone `pygame` Vehicle Routing Problem (VRP) auction simulator.

> **Status:** Early research prototype (WIP). No `LICENSE` file is present in this repository. Several components contain unpinned dependencies, stubs, or known prototype bugs documented in the sections below.

## Overview & Auction Lifecycle

The core contract (`task_auction/lib.rs`) implements a single-task **reverse auction** with escrowed stake and third-party dispute arbitration:

1. **Creation (`new`)** — A `client` instantiates the contract with an endowment, task `description`, `pay_multiplier`, `jury` account, bidding `duration`, and anti-sniping `extension`. Initially, `contractor` is set to the contract's own account ID and `current_bid = balance / (pay_multiplier + 1)`.
2. **Bidding (`bid`)** — Before `deadline`, competing contractors stake a strictly lower bid in the open interval `(50%, 99%)` of `current_bid` (`bid * 2 > current_bid` and `bid * 100 < current_bid * 99`). Neither `jury` nor the current `contractor` may bid. Each valid bid refunds the previous `contractor`'s `current_bid`, clears `contractor_confirm`, emits `Bid`, and pushes `deadline` to `block_timestamp + extension` if that exceeds the current deadline.
3. **Extension (`extend`)** — The `client` can extend `deadline` while bidding is open, or after the deadline if no bidder holds the task (`contractor == contract account`), in which case `current_bid` is recomputed from the contract balance so added funds raise the starting bid.
4. **Cancellation (`cancel`)** — Allowed only when not in dispute:
   - **Contractor** resets the auction back to the contract account and recomputes `current_bid` from the balance; the previous stake is refunded before the deadline (soft cancel) or forfeited after the deadline (hard cancel).
   - **Client** pays `current_bid` (pre-deadline) or `current_bid * (pay_multiplier + 1)` (post-deadline) to `contractor` and terminates the contract, returning any remaining balance to `client`.
5. **Confirmation & Dispute Resolution (`confirm`)** — Once bidding closes (`block_timestamp >= deadline`), `client` and `contractor` call `confirm(value)`:
   - If there is no bidder, `client` calling `confirm(true)` terminates the contract and reclaims the endowment.
   - Mutual `confirm(true)` pays `contractor` `current_bid * (pay_multiplier + 1)` (refunding their stake plus `current_pay`) and terminates the contract with remaining funds returned to `client`.
   - When `contractor_confirm == Some(true)` and `client_confirm == Some(false)`, `in_dispute()` is `true`. Only `jury` (any verdict), `client` (`true`, conceding), or `contractor` (`false`, conceding) may resolve it. `jury` receives `current_bid` as commission in either outcome; if `value` is `true`, `contractor` also receives `current_bid * (pay_multiplier + 1)`, and the contract terminates returning the remainder to `client`.

```mermaid
flowchart TD
    Start(["Deploy: new(...)"]) --> Open["Accepting Bids (before deadline)"]

    Open -->|"bid() payable, 50% to 99% exclusive"| Open
    Open -->|"extend() payable (client)"| Open
    Open -->|"cancel() (contractor: refund and reset)"| Open
    Open -->|"cancel() (client: refund contractor)"| Terminated(["Terminated (remainder to client)"])

    Open -->|"deadline reached"| Closed["Bidding Closed (at or after deadline)"]

    Closed -->|"extend() payable (client, no bidder)"| Open
    Closed -->|"cancel() (contractor: forfeit and reset)"| Closed
    Closed -->|"cancel() (client: pay contractor)"| Terminated
    Closed -->|"confirm(true) (client, no bidder)"| Terminated
    Closed -->|"confirm(true) (both client and contractor)"| Settled(["Paid Contractor and Terminated"])
    Closed -->|"contractor confirm(true) and client confirm(false)"| Dispute["In Dispute"]

    Dispute -->|"confirm(true) (jury verdict or client concession)"| JuryPaidContractor(["Paid Jury + Contractor and Terminated"])
    Dispute -->|"confirm(false) (jury verdict or contractor concession)"| JuryRefundClient(["Paid Jury and Terminated"])
```

*Note:* If `contractor` calls `confirm(true)` while `client_confirm` is still `None`, the contract already emits a `Dispute` event, even though `in_dispute()` only becomes `true` once `client_confirm` is `Some(false)`. Likewise, calling `extend()` after the deadline with no bidder only reopens bidding if `deadline + extension` exceeds the current block timestamp.

## Contract API (`task_auction/lib.rs`)

Built with `ink_*` `3.0.0-rc2`, `parity-scale-codec` `1.3`, and `scale-info` `0.4.1` (Rust 2018 edition).

### Storage Fields (`TaskAuction`)

| Field | Type | Description |
| --- | --- | --- |
| `description` | `String` | Task description |
| `pay_multiplier` | `u8` | Ratio of task payout to bidder stake (`pay_multiplier + 1` overflows `u8` when set to `255`; release builds set `overflow-checks = false`) |
| `current_bid` | `Balance` | Current lowest bid / required stake (`balance / (pay_multiplier + 1)` initially and on reset) |
| `contractor` | `AccountId` | Current winning bidder, or the contract's own `AccountId` when unbid |
| `client` | `AccountId` | Account that instantiated the auction |
| `jury` | `AccountId` | Arbiter account eligible to resolve disputes for a `current_bid` commission |
| `deadline` | `Timestamp` | Cutoff timestamp; bidding is open while `block_timestamp < deadline` |
| `extension` | `Timestamp` | Anti-sniping window added to `block_timestamp` when `update_bid` runs |
| `contractor_confirm` | `Option<bool>` | Contractor confirmation state (reset to `None` on `update_bid`) |
| `client_confirm` | `Option<bool>` | Client confirmation state |

### Constructor & Messages

| Signature | Attributes | Notes |
| --- | --- | --- |
| `new(description: String, pay_multiplier: u8, jury: AccountId, duration: Timestamp, extension: Timestamp) -> Self` | `#[ink(constructor)]` | Sets `client` to caller, `contractor` to contract account, `current_bid` from initial endowment, and `deadline = block_timestamp + duration`. |
| `extend(&mut self, extension: Timestamp) -> Timestamp` | `payable` | Client-only. Allowed while `accepting_bids()` or unbid (when unbid, recomputes `current_bid` from current balance). Emits `Extend`. |
| `bid(&mut self)` | `payable`, `selector = "0xCAFEBABE"` | Open-auction only. Enforces `bid * 2 > current_bid`, `bid * 100 < current_bid * 99`, caller != `jury`, caller != `contractor`. Refunds previous contractor and calls `update_bid`. |
| `cancel(&mut self)` | — | Blocked while `in_dispute()`. Contractor resets bid (refunded pre-deadline, forfeited post-deadline); client refunds/pays contractor and terminates. Panics `"unrelated caller"` otherwise. |
| `confirm(&mut self, value: bool)` | — | Closed-auction only. Handles no-bidder termination, mutual confirmation payout, `Dispute` event emission, and dispute verdicts/concessions. Panics `"unresolved dispute"` or `"unrelated caller"` on invalid calls. |
| `accepting_bids(&self) -> bool` | read-only | Returns `block_timestamp < deadline`. |
| `in_dispute(&self) -> bool` | read-only | Returns `(contractor_confirm, client_confirm) == (Some(true), Some(false))`. |
| `get_description(&self) -> String` | read-only | Returns cloned `description`. |
| `get_pay_multiplier(&self) -> u8` | read-only | Returns `pay_multiplier`. |
| `get_current_bid(&self) -> Balance` | read-only | Returns `current_bid`. |
| `get_current_pay(&self) -> Balance` | read-only | Returns `current_bid * Balance::from(pay_multiplier)`. |
| `get_contractor(&self) -> AccountId` | read-only | Returns `contractor`. |
| `get_client(&self) -> AccountId` | read-only | Returns `client`. |
| `get_jury(&self) -> AccountId` | read-only | Returns `jury`. |
| `get_deadline(&self) -> Timestamp` | read-only | Returns `deadline`. |
| `get_extension(&self) -> Timestamp` | read-only | Returns `extension`. |
| `get_contractor_confirm(&self) -> Option<bool>` | read-only | Returns `contractor_confirm`. |
| `get_client_confirm(&self) -> Option<bool>` | read-only | Returns `client_confirm`. |

Internal helpers: `update_bid` updates `current_bid`/`contractor`, clears `contractor_confirm`, emits `Bid`, and extends `deadline` (emitting `Extend`) if `block_timestamp + extension > deadline`. `transfer_or_terminate` calls `env().transfer`, falls back to `env().terminate_contract` on error, and emits `Transfer`.

### Events

| Event | Indexed (`#[ink(topic)]`) Fields | Emitted When |
| --- | --- | --- |
| `Bid` | `bid: Balance`, `contractor: AccountId` | A new bid is accepted or a contractor cancels (resetting to the contract account). |
| `Confirm` | `value: bool`, `source: AccountId` | `client`, `contractor`, or `jury` calls `confirm`. |
| `Dispute` | `commission: Balance`, `jury: AccountId` | `contractor_confirm == Some(true)` and `client_confirm != Some(true)` after a non-dispute `confirm`. |
| `Extend` | `deadline: Timestamp` | `extend` is called, or `update_bid` pushes the deadline past `deadline`. |
| `Transfer` | `balance: Balance`, `account: AccountId` | `transfer_or_terminate` executes a transfer or termination fallback. |

## Project Structure

| Path | Description |
| --- | --- |
| `task_auction/` | ink! `3.0.0-rc2` smart contract crate (`Cargo.toml`, `lib.rs`, `.gitignore`) containing `TaskAuction` and 19 `#[ink::test]` off-chain unit tests. |
| `dta_agent/` | Rust 2021 `subxt` `0.17` binary (`Cargo.toml`, `Cargo.lock`, `src/main.rs`) that connects to `ws://localhost:9944` and submits `task_auction` **pallet** extrinsics (`create`, `auctions`, `auctions_iter`) — not the ink! contract. Missing `dta_agent/metadata.scale`. |
| `bid_optimization/` | Python tooling (`requirements.txt`, `bid_optimizer.py`, `task_auction.py`, `substrate_test.py`): greedy `BidOptimizer` choosing the highest-utility auction priced against the second-best option, an empty `TaskAuction` stub class (`pass` bodies), and a WIP `substrateinterface` deploy script. |
| `vrp_sim/` | Standalone `pygame` 2D VRP reverse-auction simulator (`requirements.txt`, `vrp_sim.py`, and an identical copy of `bid_optimizer.py`). Uses an in-memory mock `TaskAuction` (omits `cancel()` and dispute arbitration; `bid()` uses `>=` on the 50% lower bound; `get_current_bid()` returns `current_bid * pay_multiplier`). |
| `docker/` | Legacy `Dockerfile` (`ubuntu:18.04`) installing Rust `stable`/`nightly`, `wasm32-unknown-unknown`, `rust-src`, `canvas-node`, and `cargo-contract`. |

## Requirements & Setup

- **Smart contract (`task_auction/`)**: Rust toolchain compatible with `ink_*` `3.0.0-rc2` (edition 2018) and `parity-scale-codec` `1.3`. For Wasm builds and metadata generation, install `cargo-contract` and the `nightly` `wasm32-unknown-unknown` target + `rust-src` component (see `docker/Dockerfile` for the original environment, noting `ubuntu:18.04` is EOL and `canvas-node` / `cargo-contract` installs are unpinned).
- **Pallet client (`dta_agent/`)**: Rust 2021 toolchain (uses `format`-style captured identifier `"{blocknum}"`, requiring Rust 1.58+) and a running Substrate node at `ws://localhost:9944` exposing a `task_auction` pallet.
  - **Missing artifact:** `dta_agent/src/main.rs` declares `#[subxt::subxt(runtime_metadata_path = "metadata.scale")]`. In `subxt` `0.17`, this path resolves relative to `CARGO_MANIFEST_DIR` (`dta_agent/metadata.scale`), and no `.scale` file is committed to the repository, so `dta_agent` will not compile until you supply runtime metadata from the target node.
  - **WIP state:** Only `AccountKeyring::Alice` creates an auction and iterates `auctions_iter`; the `Bob` bidding loop is commented out.
- **Python scripts (`bid_optimization/`, `vrp_sim/`)**: Python 3 with dependencies installed from each directory's `requirements.txt` (`substrateinterface` for `bid_optimization/`, `pygame` for `vrp_sim/`).
  - **`bid_optimization/substrate_test.py` caveats:** Connects to `ws://127.0.0.1:9944` (`ss58_format=42`, `type_registry_preset='substrate-node-template'`), expects `metadata.json` and `task_auction.wasm` in the current working directory, contains a `receipt.is_succes` attribute typo, and passes integer `1` for both `description` and `jury`.
- **Docker (`docker/Dockerfile`)**: Docker CLI if reproducing the legacy `canvas-node` / `cargo-contract` image.

## Build, Test & Run

### Contract (`task_auction/`)

```bash
cd task_auction

# Run the 19 off-chain ink! unit tests
cargo test

# Build Wasm contract artifact and metadata.json (requires nightly + cargo-contract)
cargo +nightly contract build
```

### VRP Simulator (`vrp_sim/`)

```bash
cd vrp_sim
pip install -r requirements.txt
python3 vrp_sim.py
```

Runs an `800x800` `pygame` window at 30 Hz with 6 agents, `item_limit=30`, `price_variance=1`, and `duration=2` s (`Space` toggles pause, `Esc` or closing the window exits). Run from inside `vrp_sim/` so `import bid_optimizer` resolves to `vrp_sim/bid_optimizer.py`.

### Substrate Contract Deploy Script (`bid_optimization/`)

```bash
cd bid_optimization
pip install -r requirements.txt
# Requires a node at ws://127.0.0.1:9944 plus metadata.json and task_auction.wasm in cwd
python3 substrate_test.py
```

See the WIP caveats under [Requirements & Setup](#requirements--setup) before running against a live node.

### Substrate Pallet Agent (`dta_agent/`)

```bash
cd dta_agent
# First export SCALE runtime metadata from the target node to dta_agent/metadata.scale
cargo run
```

### Docker Environment (`docker/`)

```bash
docker build -t dta-dev -f docker/Dockerfile docker
```

## Related Repos

- [`wzli/SubstrateTaskAuction`](https://github.com/wzli/SubstrateTaskAuction) — Blockchain for auction based distributed task allocation.
- [`wzli/DecentralizedPathAuction`](https://github.com/wzli/DecentralizedPathAuction)
