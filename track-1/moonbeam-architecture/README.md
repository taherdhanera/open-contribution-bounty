# Moonbeam Parachain Architecture

## Overview

This course module breaks down Moonbeam as a Substrate-based parachain that
offers an Ethereum-like developer experience. Moonbeam is not a simple EVM
process running beside a chain. It is a Polkadot parachain runtime where
Ethereum compatibility is implemented through runtime pallets, account model
choices, JSON-RPC services, precompiles, and interoperability features.

The goal is to help learners understand how Moonbeam fits together:

- the Substrate and Polkadot parachain foundation,
- the Ethereum compatibility layer,
- the EVM execution path,
- unified Ethereum-style accounts,
- Substrate pallets exposed through Ethereum precompiles,
- the split between Ethereum APIs and Substrate APIs,
- XCM and cross-chain execution considerations.

This is a conceptual architecture module. It does not attempt to recreate the
full Moonbeam runtime locally, but it identifies the main building blocks a
runtime engineer should inspect when learning from Moonbeam.

## Learning goals

- Explain why Moonbeam can support Ethereum tools while remaining a Substrate
  parachain.
- Identify the runtime modules involved in Ethereum compatibility.
- Understand how H160 accounts and ECDSA keys change the default Substrate
  account model.
- Describe how Ethereum JSON-RPC calls map into the node and runtime.
- Explain how precompiles expose selected Substrate functionality to EVM
  contracts.
- Understand how XCM and native Substrate pallets extend Moonbeam beyond a
  standalone EVM chain.
- Review architectural risks when combining EVM compatibility with Substrate
  runtime features.

## Architecture layers

Moonbeam can be studied as five layers:

1. Polkadot parachain layer.
2. Substrate runtime layer.
3. Ethereum compatibility layer.
4. Developer API layer.
5. Interoperability layer.

Each layer is useful on its own, but Moonbeam's value comes from combining them.
Ethereum developers can use familiar tools, while runtime engineers can still
compose Substrate pallets and participate in Polkadot interoperability.

## Polkadot parachain layer

Moonbeam is a parachain in the Polkadot ecosystem. This means it has its own
runtime and block production, while relying on the relay chain for shared
security and finality.

The parachain layer provides:

- collator-based block production,
- relay-chain validation,
- Polkadot finality through GRANDPA,
- cross-chain messaging through XCM,
- access to the wider Polkadot economic and governance environment.

This differs from Ethereum mainnet's validator and finality model. Moonbeam
therefore needs to make Ethereum tooling feel familiar while preserving the
underlying finality and fee behavior of a Substrate parachain.

## Substrate runtime layer

Moonbeam's runtime is built from FRAME pallets. Runtime pallets provide the
chain's state transition logic. Some pallets are standard Substrate modules,
some are Ethereum compatibility modules, and some are Moonbeam-specific logic.

Important runtime responsibilities include:

- account and balance management,
- transaction validation and dispatch,
- EVM execution,
- staking and collator selection,
- governance,
- cross-chain asset and message handling,
- precompile dispatch into runtime functionality.

The runtime is the source of truth. JSON-RPC services and frontend tools submit
transactions or queries, but the runtime decides how those calls change state.

## Ethereum compatibility layer

Moonbeam's Ethereum compatibility is built around several coordinated pieces.

### EVM execution

Moonbeam includes an EVM execution environment so Solidity and other
EVM-compatible contracts can run with minimal modification. Contract bytecode,
gas accounting, logs, and transaction semantics are presented in a way that
Ethereum tooling understands.

The EVM layer is part of the runtime architecture. It is not a separate sidecar
that bypasses Substrate state transition rules.

### Ethereum transaction handling

Ethereum-style transactions enter through Ethereum-compatible RPC methods. The
node validates the transaction shape and signature, then routes execution into
runtime logic that understands Ethereum accounts, nonces, gas, and EVM calls.

This path is separate from ordinary Substrate extrinsics, but both paths
ultimately affect the same chain state.

### Unified accounts

Default Substrate chains usually use account IDs derived from sr25519 or
ed25519-style keys. Moonbeam instead uses Ethereum-style H160 accounts and
ECDSA keys as the default account experience.

Unified accounts are important because they let Ethereum wallets and tools work
without requiring users to manage a second Substrate-native identity for normal
EVM activity.

The tradeoff is that runtime engineers must understand which calls are made
through Ethereum-style accounts and which interactions still expose native
Substrate concepts such as reserved, locked, or frozen balances.

### Fee model bridge

Ethereum developers think in gas. Substrate runtimes think in weight and proof
size. Moonbeam maps between these models so Ethereum-style transactions can be
priced while the underlying runtime still accounts for Substrate execution
costs.

When reviewing Moonbeam architecture, do not assume gas and weight are the same
thing. Gas is the developer-facing compatibility unit; weight remains a runtime
resource accounting concept.

## Developer API layer

Moonbeam exposes two broad API surfaces.

### Ethereum JSON-RPC

Ethereum JSON-RPC compatibility lets developers use tools such as MetaMask,
ethers, web3 libraries, Hardhat, Foundry, Remix, and indexers that expect
Ethereum-like RPC methods.

This API supports common workflows:

- account and chain queries,
- sending Ethereum-style transactions,
- deploying and calling Solidity contracts,
- reading logs and events,
- debugging and tracing transactions where supported.

### Substrate API

Moonbeam also remains a Substrate chain. Developers and operators can use
Substrate APIs for runtime features that are not naturally represented as
Ethereum calls.

Examples include:

- querying pallet storage,
- submitting Substrate-native extrinsics,
- inspecting runtime metadata,
- interacting with governance or staking pallets,
- working with XCM and chain-specific runtime functions.

The dual API model is central to Moonbeam. Ethereum tools handle familiar dApp
workflows, while Substrate tooling exposes native runtime capabilities.

## Precompiles

Precompiles are one of the most important Moonbeam architecture concepts. A
precompile appears to EVM contracts as an address that can be called like a
smart contract, but the implementation is native runtime code.

Moonbeam uses precompiles for two purposes:

1. Ethereum compatibility with standard Ethereum precompiles.
2. Access to selected Substrate runtime features from EVM contracts.

This bridge lets Solidity contracts interact with functionality that would
normally be reachable only through Substrate pallets. Examples can include
governance, staking, identity, or XCM-related features depending on the runtime
and precompile set.

Precompiles must be reviewed like public APIs. A precompile defines which
runtime functionality the EVM side can reach, how parameters are encoded, who
can call it, and what failures look like to a contract.

## Interoperability layer

Moonbeam's parachain architecture lets it participate in Polkadot
interoperability while remaining friendly to Ethereum developers.

### XCM

XCM is the cross-consensus message format used across the Polkadot ecosystem.
Moonbeam can use XCM for cross-chain asset and message flows. Runtime engineers
need to understand which actions are native XCM actions and which actions
involve EVM execution.

### Remote EVM calls

Calling Moonbeam's EVM from another chain is not the same as dispatching a
normal Substrate pallet call. The EVM is reached through Ethereum transaction
handling logic, and the caller identity, signature expectations, and execution
context must be considered carefully.

Moonbeam documentation highlights this distinction in its remote EVM call
material. A learner should treat remote EVM execution as a specialized
architecture topic, not as a generic XCM `Transact` call.

## Runtime architecture map

The following map summarizes the major relationships:

```text
Ethereum tools
  -> Ethereum JSON-RPC
  -> Ethereum transaction validation
  -> EVM execution pallet path
  -> EVM storage, logs, and contract state

Substrate tools
  -> Substrate RPC / metadata
  -> Runtime dispatchables
  -> FRAME pallets
  -> Native runtime storage and events

EVM contracts
  -> Precompile address
  -> Native runtime precompile implementation
  -> Selected Substrate pallet functionality

Other parachains
  -> XCM
  -> Moonbeam runtime XCM handlers
  -> Assets, dispatch, or specialized EVM interaction paths
```

## What to inspect in the Moonbeam codebase

When reading Moonbeam's runtime, focus on:

- runtime construction and pallet list,
- EVM and Ethereum pallet configuration,
- account ID and address mapping types,
- transaction conversion and validation logic,
- precompile set and access checks,
- staking and collator selection pallets,
- governance pallets,
- XCM configuration,
- runtime API implementations,
- benchmark and weight files.

The exact file locations can change as Moonbeam and Polkadot SDK versions
evolve. Use generated Rust docs and the runtime crate as the current source of
truth.

## Common learner mistakes

- Treating Moonbeam as "just Ethereum with a different RPC URL".
- Treating Moonbeam as "just Substrate with an EVM pallet".
- Assuming Ethereum gas and Substrate weight are identical.
- Ignoring balance locks, reserved balances, and other Substrate balance types.
- Assuming every Substrate pallet is automatically callable from Solidity.
- Assuming every XCM action can directly execute EVM bytecode.
- Ignoring precompile access checks and constructor-call limitations.
- Forgetting that runtime upgrades can change the execution environment.

## Suggested exercises

1. Connect MetaMask and a Substrate API client to a Moonbeam development or test
   endpoint and compare the visible account information.
2. Deploy a simple Solidity contract with an Ethereum tool.
3. Query the same transaction through Ethereum-style and Substrate-style tools.
4. Inspect a Moonbeam precompile and identify the runtime pallet it exposes.
5. Compare an Ethereum transfer with a Substrate balance transfer.
6. Read the XCM remote EVM call guide and write down why a normal XCM `Transact`
   is not enough for EVM execution.

## Review questions

- Which parts of Moonbeam are inherited from Substrate and which are added for
  Ethereum compatibility?
- Why does Moonbeam use Ethereum-style H160 accounts?
- How do precompiles connect Solidity contracts to runtime functionality?
- What is the difference between an Ethereum JSON-RPC call and a Substrate
  extrinsic?
- Why does finality differ from Ethereum mainnet finality?
- What risks appear when exposing runtime features to EVM contracts?

## References

- [Moonbeam Ethereum Compatibility](https://docs.moonbeam.network/learn/features/eth-compatibility/)
- [Moonbeam Core Concepts](https://docs.moonbeam.network/learn/core-concepts/)
- [Moonbeam Quick Start](https://docs.moonbeam.network/builders/get-started/quick-start/)
- [Moonbeam Precompiled Contracts](https://docs.moonbeam.network/builders/ethereum/precompiles/overview/)
- [Moonbeam Remote EVM Calls Through XCM](https://docs.moonbeam.network/builders/interoperability/xcm/remote-execution/remote-evm-calls/)
- [Moonbeam GitHub repository](https://github.com/moonbeam-foundation/moonbeam)
