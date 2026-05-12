# Getting Started with XCM Testing

## Overview

XCM means Cross-Consensus Messaging. It is the language used by Polkadot SDK
chains to express cross-chain intent: transfer an asset, execute a remote call,
buy execution, deposit assets, reserve-transfer funds, open a query, or compose
several instructions into one message.

XCM is not the transport layer. It describes what should happen after a message
arrives. Delivery can happen through UMP, DMP, HRMP, XCMP, bridges, or a mocked
test environment. That separation is why XCM testing needs more than one tool.

This guide explains how to start testing XCM with two Rust test kits:

- `xcm-simulator`: fast tests with mock relay and parachain runtimes.
- `xcm-emulator`: production-like tests with configured real runtimes.

Use the simulator first to make sure the message and executor configuration are
correct. Use the emulator next when the same behavior must be checked against
runtime code that looks closer to a live network.

## When to Use Each Tool

| Tool | Best for | Tradeoff |
| --- | --- | --- |
| `xcm-simulator` | Unit tests and playgrounds | Uses mock runtimes |
| `xcm-emulator` | Integration tests | Heavier setup |
| Chopsticks | Forked live-state debugging | Node and config overhead |
| Zombienet | Full end-to-end network tests | Slowest feedback loop |

The normal progression is:

1. Build the XCM message.
2. Test the message with `xcm-simulator`.
3. Test runtime-specific behavior with `xcm-emulator`.
4. Use Chopsticks or Zombienet for live-state or network-level checks.

Do not start with a full end-to-end network unless you need one. Most XCM bugs
are cheaper to catch in simulator or emulator tests.

## Core Concepts

Before writing tests, understand these terms.

### XCM Program

An XCM is a program for the XCVM. It is a list of instructions such as
`WithdrawAsset`, `BuyExecution`, `DepositAsset`, `Transact`, or
`UnpaidExecution`.

The order matters. For example, a transfer usually needs to withdraw or receive
an asset, buy execution, then deposit the remaining asset to the beneficiary.

### Location

A location identifies a consensus system, account, pallet, or asset relative to
the chain executing the message.

Common locations are:

- `Here`: the current consensus system.
- `Parent`: the relay chain from a parachain's point of view.
- `Parachain(1000)`: a sibling or child parachain.
- `AccountId32`: a specific account.
- `PalletInstance`: a pallet inside a chain.

Most XCM mistakes are location mistakes. Always ask: "Relative to which chain is
this location being interpreted?"

### Asset

An asset in XCM is usually a location plus an amount. Native relay-chain tokens,
foreign assets, reserve-backed assets, and teleported assets can all be
represented, but the runtime must know how to handle them.

### Origin

The origin tells the destination how to interpret authority. Common origin kinds
include a sovereign account, a native account, or a superuser-like origin for
system-level flows.

### Weight and Fees

XCM execution consumes weight. A message usually needs to buy execution with an
accepted asset unless the runtime barrier allows unpaid execution from the
origin.

In tests, unpaid execution is convenient. In production-like tests, fee buying
and weight limits should be checked because they are common failure points.

## Project Setup

XCM crates move with Polkadot SDK releases. Pin your test dependencies to the
same release family as your runtime. Do not mix random versions of
`staging-xcm`, `xcm-executor`, `xcm-builder`, and `xcm-simulator`.

A runtime crate often starts with a dev-dependency shape like this:

```toml
[dev-dependencies]
xcm-simulator = "<sdk-compatible-version>"
staging-xcm = "<same-sdk-release-family>"
staging-xcm-executor = "<same-sdk-release-family>"
staging-xcm-builder = "<same-sdk-release-family>"
frame-support = "<same-sdk-release-family>"
frame-system = "<same-sdk-release-family>"
sp-io = "<same-sdk-release-family>"
sp-runtime = "<same-sdk-release-family>"
```

For older standalone examples, the original `shaunxw/xcm-simulator` repository
contains both `xcm-simulator` and `xcm-emulator`. In modern Polkadot SDK
projects, prefer the crates and examples that match the SDK version your
runtime already uses.

## Step 1: Define the Test Network

The simulator needs three pieces:

- a relay-chain runtime,
- one or more parachain runtimes,
- a network declaration that connects them.

The high-level structure looks like this:

```rust
use xcm_simulator::{
    decl_test_network,
    decl_test_parachain,
    decl_test_relay_chain,
    TestExt,
};

decl_test_relay_chain! {
    pub struct Relay {
        Runtime = relay_runtime::Runtime,
        XcmConfig = relay_runtime::xcm_config::XcmConfig,
        new_ext = relay_ext(),
    }
}

decl_test_parachain! {
    pub struct ParaA {
        Runtime = para_runtime::Runtime,
        new_ext = para_ext(1000),
    }
}

decl_test_parachain! {
    pub struct ParaB {
        Runtime = para_runtime::Runtime,
        new_ext = para_ext(2000),
    }
}

decl_test_network! {
    pub struct TestNet {
        relay_chain = Relay,
        parachains = vec![
            (1000, ParaA),
            (2000, ParaB),
        ],
    }
}
```

`relay_ext()` and `para_ext()` build genesis storage for each mock chain. They
usually fund test accounts, set the parachain ID, configure balances, and set
block number `1` before the test begins.

## Step 2: Configure XCM Execution

Every runtime that executes XCM needs an executor configuration. The exact
types differ across SDK versions, but the configuration usually answers these
questions:

- Which type represents runtime calls?
- Which router sends outgoing XCM?
- Which asset transactor can move assets?
- Which origin converter maps XCM origins into runtime origins?
- Which barrier decides whether execution is allowed?
- Which weigher estimates message cost?
- Which trader charges fees for execution?

For fast local tests, it is common to allow broad execution and use simple fixed
weight rules. That is acceptable for unit tests, but production-like tests
should tighten the barrier, fee trader, asset filters, and origin conversion.

## Step 3: Write a Simulator Test

The simulator resets the network, executes code inside a chain context, then
lets you inspect state on another chain.

The pattern is:

1. Reset the network.
2. Execute a send operation on the origin chain.
3. Execute assertions on the destination chain.
4. Inspect balances, events, queues, and errors.

Example structure:

```rust
#[test]
fn reserve_transfer_from_relay_to_para() {
    TestNet::reset();

    Relay::execute_with(|| {
        assert_ok!(relay_runtime::XcmPallet::reserve_transfer_assets(
            relay_runtime::RuntimeOrigin::signed(ALICE),
            Box::new(Parachain(1000).into()),
            Box::new(AccountId32 {
                network: None,
                id: ALICE.into(),
            }.into()),
            Box::new((Here, 1_000_000_000u128).into()),
            0,
        ));
    });

    ParaA::execute_with(|| {
        let balance = para_runtime::Balances::free_balance(ALICE);
        assert!(balance >= 1_000_000_000);
    });
}
```

Treat this as a test shape, not a copy-paste guarantee. XCM call signatures
change between SDK releases, so update imports, `Box` usage, and versioned types
to match the runtime you are testing.

## Step 4: Test Message Directions

A useful XCM test suite covers each direction the runtime supports.

### Downward Message Passing

DMP sends a message from the relay chain to a parachain.

Use it to test:

- relay-chain control messages,
- system parachain flows,
- messages that should be interpreted by a parachain as coming from `Parent`.

The destination in the relay-chain context is usually `Parachain(id)`.

### Upward Message Passing

UMP sends a message from a parachain to the relay chain.

Use it to test:

- parachain requests to the relay chain,
- relay-chain `Transact` calls,
- reserve transfers back to the relay chain.

The destination in the parachain context is usually `Parent`.

### Horizontal Message Passing

HRMP or XCMP-style tests send messages between parachains.

Use it to test:

- sibling parachain transfers,
- cross-chain remote calls,
- asset reserve flows,
- origin conversion between sibling sovereign accounts.

The destination from a parachain is commonly expressed as
`(Parent, Parachain(destination_id))`.

## Step 5: Add Assertions That Catch Real Bugs

Do not stop at `assert_ok!`. XCM can appear to send successfully while the
destination behavior is wrong.

Add assertions for:

- destination balance changes,
- source balance changes and fees,
- trapped assets,
- emitted events,
- expected XCM version,
- expected origin conversion,
- sovereign account balance,
- message queues being consumed,
- failed instructions and error indexes.

For asset movement, assert both sides. A test that only checks the recipient
balance can miss reserve-account or fee-account mistakes.

## Step 6: Move to xcm-emulator

Use `xcm-emulator` when the simulator test passes but you need more confidence
against real runtime code.

The emulator follows a similar declaration pattern, but the runtime types are
closer to production. A relay chain might use a Kusama or Polkadot runtime, and
parachains can use runtime crates from the project under test.

High-level structure:

```rust
use xcm_emulator::{
    decl_test_network,
    decl_test_parachain,
    decl_test_relay_chain,
    TestExt,
};

decl_test_relay_chain! {
    pub struct RelayNet {
        Runtime = relay_runtime::Runtime,
        XcmConfig = relay_runtime::xcm_config::XcmConfig,
        new_ext = relay_ext(),
    }
}

decl_test_parachain! {
    pub struct AssetHubLike {
        Runtime = asset_hub_runtime::Runtime,
        RuntimeOrigin = asset_hub_runtime::RuntimeOrigin,
        XcmpMessageHandler = asset_hub_runtime::XcmpQueue,
        DmpMessageHandler = asset_hub_runtime::DmpQueue,
        new_ext = asset_hub_ext(1000),
    }
}
```

The extra handler types matter. The emulator uses the runtime's XCM queue
pallets instead of the lighter mock setup used by the simulator.

## Step 7: Configure Emulator Genesis

Production-like runtime tests need richer genesis state.

Common setup includes:

- funded sender and recipient accounts,
- parachain IDs,
- host configuration on the relay chain,
- XCM version defaults,
- HRMP channel configuration if sibling messages are tested,
- reserve accounts funded enough to buy execution,
- asset metadata and foreign-asset registration,
- existential deposits high enough to keep accounts alive.

Most emulator failures come from missing setup, not from the XCM instruction
list itself. If the same message works in the simulator but fails in the
emulator, inspect genesis and runtime configuration first.

## Step 8: Debug Failures Systematically

Use this order when an XCM test fails.

### 1. Check the location

Confirm every `Location` is correct from the sender's point of view and from
the destination's point of view. A `Parent` on one chain is not the same as a
`Parent` on another chain.

### 2. Check the asset reserve

For reserve transfers, confirm which chain is the reserve for the asset. The
reserve location must match the runtime's asset transactor and reserve filters.

### 3. Check fees

If the barrier does not allow unpaid execution, the message needs
`BuyExecution` with an asset the destination accepts for fees.

### 4. Check origin conversion

If a `Transact` instruction fails, confirm that the XCM origin can become the
runtime origin required by the destination call.

### 5. Check channel assumptions

The emulator can mock parts of delivery. Live chains still need valid channels,
queue capacity, and enough reserved weight. Do not assume an emulator pass means
the live network can deliver every message.

### 6. Check events

Events usually reveal whether the message was sent, received, attempted,
executed, trapped, or failed at a specific instruction.

## Practical Example: Sibling Remark

A small starter test is a sibling parachain `Transact` that dispatches a system
remark on another parachain.

Why it is useful:

- it tests sibling routing,
- it tests origin conversion,
- it avoids asset registration complexity,
- it produces a simple event on success.

Flow:

1. Reset the test network.
2. From `ParaA`, send XCM to `(Parent, Parachain(2000))`.
3. Include a `Transact` instruction for a harmless remark call on `ParaB`.
4. Execute the destination context.
5. Assert that `ParaB` emitted the remark event.

After that works, replace the remark with the real call you want to test.

## Practical Example: Reserve Transfer

A reserve transfer is the next useful test because it covers assets and fees.

Flow:

1. Fund the sender on the reserve chain.
2. Send a reserve-transfer XCM to the destination parachain.
3. Buy execution on the destination.
4. Deposit the remaining asset to the beneficiary.
5. Assert the beneficiary balance.
6. Assert reserve-side accounting and fees.

If this fails, inspect:

- the reserve location,
- the asset transactor,
- the beneficiary location,
- the destination fee asset,
- the XCM version used by both runtimes.

## Common Mistakes

- Mixing crates from different Polkadot SDK releases.
- Testing only the happy path with `AllowUnpaidExecutionFrom<Everything>`.
- Forgetting to set the parachain ID in genesis.
- Using the right location from the wrong chain's point of view.
- Assuming XCM sends messages by itself.
- Ignoring `BuyExecution` and destination fee rules.
- Forgetting HRMP or queue-capacity constraints.
- Checking only `assert_ok!` on the sender.
- Not inspecting destination events.
- Treating emulator tests as full live-network tests.

## Recommended Testing Strategy

For a production parachain, keep three layers of XCM tests.

### Fast simulator tests

Use these in normal CI. They should cover message construction, local executor
configuration, and simple cross-chain flows.

### Emulator integration tests

Use these for runtime upgrade work and release branches. They should cover real
runtime configuration, asset setup, origin conversion, and queue behavior.

### Forked or network tests

Use Chopsticks or Zombienet when you need live-state replay, RPC behavior,
collator behavior, channel setup, or complete network delivery.

The goal is not to replace one tool with another. The goal is to catch the
cheap mistakes early and reserve slow tools for the risks only they can test.

## References

- [Original xcm-simulator repository](https://github.com/shaunxw/xcm-simulator)
- [xcm-simulator crate docs](https://docs.rs/xcm-simulator/latest/xcm_simulator/)
- [XCM testing docs](https://paritytech.github.io/xcm-docs/testing/index.html)
- [Polkadot Wiki: XCM](https://wiki.polkadot.com/learn/learn-xcm/)
- [Polkadot Wiki: XCVM](https://wiki.polkadot.com/learn/learn-xcvm/)
- [Polkadot Developer Docs: XCM tools](https://docs.polkadot.com/reference/tools/xcm-tools/)
- [Polkadot Developer Docs: debug and preview XCMs](https://docs.polkadot.com/chain-interactions/send-transactions/interoperability/debug-and-preview-xcms/)
