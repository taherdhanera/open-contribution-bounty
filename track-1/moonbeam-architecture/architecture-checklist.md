# Architecture Checklist

Use this checklist while studying or explaining Moonbeam's runtime architecture.

## Parachain foundation

- [ ] Identify how collators produce Moonbeam blocks.
- [ ] Explain how relay-chain validation and finality fit the parachain model.
- [ ] Distinguish Moonbeam finality from Ethereum mainnet finality.
- [ ] Identify where XCM enters and exits the Moonbeam runtime.

## Runtime composition

- [ ] Locate the runtime construction and pallet list.
- [ ] Identify standard FRAME pallets used by the chain.
- [ ] Identify Ethereum compatibility pallets and support code.
- [ ] Identify Moonbeam-specific runtime logic.
- [ ] Confirm which pallets are exposed through normal Substrate metadata.

## Ethereum compatibility

- [ ] Explain the EVM execution path.
- [ ] Explain how Ethereum-style transactions reach runtime execution.
- [ ] Identify the account mapping and H160 account model.
- [ ] Explain how Ethereum nonces, gas, logs, and contract state are represented.
- [ ] Identify how gas is mapped into Substrate resource accounting.

## Developer APIs

- [ ] List the Ethereum JSON-RPC workflows supported by Moonbeam.
- [ ] List the Substrate API workflows still available to developers.
- [ ] Explain when to use Ethereum tooling and when to use Substrate tooling.
- [ ] Confirm how transaction debugging and tracing are exposed.

## Precompiles

- [ ] Identify standard Ethereum precompiles.
- [ ] Identify Moonbeam-specific or Substrate-facing precompiles.
- [ ] Explain which runtime pallet each important precompile reaches.
- [ ] Review access checks and constructor-call limitations.
- [ ] Treat precompiles as public API surfaces with versioning risk.

## Interoperability

- [ ] Explain how XCM differs from Ethereum contract calls.
- [ ] Explain why remote EVM execution needs special handling.
- [ ] Identify which cross-chain token flows use XCM-enabled assets.
- [ ] Confirm how XCM-related runtime features are exposed to EVM developers.

## Upgrade and operations

- [ ] Identify which runtime upgrades can affect EVM behavior.
- [ ] Review whether precompile behavior changes across upgrades.
- [ ] Monitor fee, gas, and weight changes across runtime versions.
- [ ] Confirm node operators expose the intended RPC modules only.
