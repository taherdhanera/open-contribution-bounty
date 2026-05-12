# Substrate-Based Blockchain With Pallet Contracts

## Overview

This course module explains how to add Wasm smart contract support to a
Substrate-based blockchain with `pallet-contracts`. After completing the module,
a learner should understand where the contracts pallet fits in a runtime, which
runtime configuration choices matter, and how to verify the upload, instantiate,
and call flow with an ink! contract.

`pallet-contracts` lets a chain store Wasm contract code once, instantiate
contract accounts from that code, and execute calls against those contract
accounts. The pallet meters execution with weight, charges storage deposits for
contract state, and exposes host functions that ink! contracts use through the
contracts execution environment.

This module is for runtime engineers who already know basic FRAME concepts such
as pallets, runtime configuration traits, balances, origins, calls, events, and
chain specs.

## Learning goals

- Explain why `pallet-contracts` is a runtime feature, not only an
  application-layer tool.
- Add `pallet-contracts` and its runtime API dependencies to a Substrate
  runtime.
- Configure the pallet for balances, storage deposits, call filtering, weight
  pricing, schedule, address generation, and chain extensions.
- Expose contract upload, instantiate, and call extrinsics through the runtime.
- Prepare genesis and local node settings that make contract development
  practical.
- Compile a simple ink! contract and exercise it against the local chain.
- Review common safety issues before enabling contracts on a public network.

## Mental model

The contracts flow has four layers:

1. Runtime support: the chain includes `pallet-contracts` and configures how
   contracts pay for execution and storage.
2. Contract code storage: users upload Wasm code, and the chain stores it by
   code hash.
3. Contract instances: users instantiate a contract account from uploaded code
   or from new code in one transaction.
4. Contract execution: users call an existing contract account; execution may
   change contract storage, transfer balances, call other contracts, or emit
   events.

For learners, the key distinction is code versus instance. Uploading code does
not create a contract account. Instantiation creates a contract account from a
code hash or bundled code. Calling interacts with an existing contract account.

## Runtime design

A minimal contracts-enabled runtime usually includes:

- `frame-system` for accounts, origins, events, block weight, and account
  lookup.
- `pallet-balances` or another fungible balance implementation for deposits,
  endowment, and contract balance transfers.
- `pallet-timestamp` if other runtime logic or contracts depend on timestamp
  availability.
- `pallet-contracts` for Wasm contract upload, storage, instantiation, calls,
  migration, and host functions.
- `pallet-utility` if batching is useful during development or
  governance-controlled operations.

The contracts pallet should be configured after the base currency and system
types are clear. Most production mistakes come from copying defaults without
understanding storage deposits, call filtering, schedule updates, and debug
settings.

## Add dependencies

Add the contracts pallet crate to the runtime crate. The exact version should
match the Polkadot SDK or Substrate version used by the node.

```toml
[dependencies]
pallet-contracts = { version = "x.y.z", default-features = false }

[features]
std = [
  "pallet-contracts/std",
]
```

If the runtime uses workspace dependencies, declare `pallet-contracts` in the
workspace and reference it from the runtime crate instead of pinning a second
version.

## Configure runtime types

The runtime implements `pallet_contracts::Config`. The exact associated types
change across Polkadot SDK releases, so use the versioned docs for the codebase
you are working in. The following groups explain the configuration decisions
rather than prescribing a copy-paste block.

### Currency and deposits

Contracts need a currency implementation for:

- endowment transferred during instantiation,
- storage deposits charged for contract code and storage,
- balance transfers made by contracts,
- existential deposit interactions when contract accounts are created or
  removed.

Use the same currency pallet that normal accounts use unless the chain has a
strong reason to isolate contract balances.

Define deposit constants deliberately:

- `DepositPerItem` charges for each storage item.
- `DepositPerByte` charges for storage size.
- code upload deposits protect the chain from unbounded Wasm code storage.

For a local learning chain, deposits can be small. For a public chain, tune them
against the token economics and state growth risk.

### Weight and gas pricing

Every contract upload, instantiation, and call must supply a weight or gas
limit. Unused execution weight is refunded, but the caller still needs enough
balance and limit to cover the attempted execution.

Configure:

- runtime block weight limits,
- schedule and instruction weights,
- fee conversion from contract execution weight to user cost,
- maximum call depth and storage limits where supported by the SDK version.

Do not set generous limits only to make examples pass. A learning module can use
high limits locally, but production networks should benchmark and revisit limits
during runtime upgrades.

### Address generation

Contracts need deterministic account addresses. Most runtimes use the default
address generator. Custom generators should only be used when the chain has a
compatibility requirement or audited address derivation design.

### Call filtering

Contract execution can call into runtime dispatchables through pallet contracts
interfaces depending on configuration. A production runtime should decide which
calls contracts can dispatch and which calls must remain unavailable.

Use a restrictive call filter first, then open only the calls that the chain
intentionally exposes to contracts. Avoid allowing broad runtime calls just
because they work in local development.

### Chain extensions

Chain extensions let runtime authors expose custom host functions to contracts.
They are powerful because they bridge contract execution to runtime-specific
logic.

For a first contracts-enabled chain:

1. Start with no custom chain extension.
2. Add a minimal extension only after the normal upload, instantiate, and call
   flow works.
3. Treat chain extensions as public runtime APIs that require versioning, tests,
   and documentation.

### Debug and unstable interfaces

Debug output helps local contract development, but it should not be enabled
casually on production networks. If the SDK version exposes unstable contract
interfaces, keep them disabled unless the chain has a documented reason and
upgrade plan.

## Add the pallet to the runtime

After dependencies and configuration are in place, include the pallet in the
runtime construction macro.

```rust
construct_runtime!(
    pub enum Runtime
    {
        System: frame_system,
        Balances: pallet_balances,
        Contracts: pallet_contracts,
    }
);
```

The final names and syntax depend on the runtime template and SDK version. The
important result is that contract extrinsics, events, errors, and storage are
part of runtime metadata.

## Expose contracts runtime APIs

Tools such as Contracts UI and contract dry-run workflows need runtime APIs to
estimate and inspect contract behavior before submitting transactions.

Add the contracts runtime API implementation for the SDK version used by the
chain. A complete local developer experience should support:

- dry-running an upload or instantiate call,
- estimating contract call weight,
- reading contract storage where supported,
- returning contract execution results and debug messages in development.

If a contracts UI can connect but cannot estimate gas or dry-run calls, inspect
the runtime API wiring before debugging the frontend.

## Genesis and local chain setup

For a development chain, prepare genesis so contract testing is not blocked by
balances or permissions:

- fund at least two development accounts,
- ensure balances are much higher than the storage deposit constants,
- keep block weight and contract limits high enough for a starter contract,
- document which accounts should be used for upload and instantiate tests.

For a public testnet or production network, document:

- contract upload deposit policy,
- maximum code size,
- schedule update process,
- governance process for runtime upgrades,
- whether debug output is disabled,
- whether chain extensions are stable.

## Build and run locally

The exact commands depend on the node template. A typical local workflow is:

```bash
cargo build --release
./target/release/node-template --dev
```

Use the node logs and metadata to confirm that the contracts pallet is present.
In Polkadot.js Apps or Contracts UI, the chain should expose contracts
extrinsics such as upload code, instantiate, instantiate with code, and call.

## Compile an ink! contract

Install the current ink! tooling recommended by the ink! documentation, then
create or use a starter contract.

```bash
cargo contract new flipper
cd flipper
cargo contract build
```

The build should produce a contract bundle that can be uploaded to a
contracts-enabled Substrate chain. Depending on the ink! version, this is
usually a `.contract` artifact containing Wasm and metadata.

## Upload, instantiate, and call

Use Contracts UI, Polkadot.js Apps, or a script using a Polkadot API client.

1. Connect the UI or script to the local node.
2. Upload the contract bundle.
3. Record the returned code hash.
4. Instantiate the contract with an endowment, gas limit, and any constructor
   arguments.
5. Record the contract account address.
6. Call a read or mutate message.
7. Confirm that events and storage changes match the contract behavior.

For the classic flipper example, the initial `get` call should return the
constructor value. Calling `flip` should mutate the stored boolean, and a second
`get` should return the opposite value.

## Troubleshooting

### Contract upload fails

Check code size limits, storage deposit balance, metadata compatibility, and
whether the runtime includes the contracts pallet in metadata.

### Instantiation fails

Check constructor arguments, endowment, storage deposit, gas limit, and whether
the account has enough balance after reserving deposits.

### Calls run out of gas

Increase the supplied gas limit for local testing, then inspect whether the
contract has an accidental loop or expensive storage pattern.

### UI cannot dry-run calls

Check the contracts runtime API implementation and metadata. A UI problem is
often a runtime API or version mismatch problem.

### Contract cannot dispatch a runtime call

Review the runtime call filter and whether the call is intentionally exposed to
contract execution.

## Production readiness notes

Before enabling contracts on a public chain:

- benchmark the runtime with contracts enabled,
- review storage deposit economics,
- disable development-only debug behavior,
- document schedule and migration upgrade policy,
- audit any chain extension,
- test contract calls across runtime upgrades,
- monitor contract-related storage growth and failed execution patterns.

## References

- [pallet-contracts crate documentation](https://docs.rs/pallet-contracts/latest/pallet_contracts/)
- [pallet-contracts Config reference](https://paritytech.github.io/substrate/master/pallet_contracts/pallet/trait.Config.html)
- [ink! documentation](https://use.ink/docs/)
- [Contracts UI](https://github.com/use-ink/contracts-ui)
