# Implementation Checklist

Use this checklist while adding `pallet-contracts` to a Substrate-based
blockchain.

## Runtime dependencies

- [ ] Confirm the runtime uses a Polkadot SDK or Substrate version compatible
      with the chosen `pallet-contracts` version.
- [ ] Add `pallet-contracts` to runtime dependencies with
      `default-features = false`.
- [ ] Add `pallet-contracts/std` to the runtime `std` feature list.
- [ ] Confirm the runtime currency pallet is already configured and tested.
- [ ] Confirm runtime metadata builds after adding the new pallet dependency.

## Runtime configuration

- [ ] Implement `pallet_contracts::Config` for the runtime.
- [ ] Select the currency used for contract endowment, deposits, and transfers.
- [ ] Configure storage deposit constants for items and bytes.
- [ ] Configure call stack, code size, storage, and schedule limits supported by
      the SDK version.
- [ ] Configure contract address generation.
- [ ] Configure the runtime call filter used by contract execution.
- [ ] Keep chain extensions empty unless a specific extension is required.
- [ ] Disable unstable or debug-only interfaces unless the environment is
      explicitly local development.
- [ ] Wire contracts weights from generated benchmark weights where available.

## Runtime construction

- [ ] Add `Contracts: pallet_contracts` to the runtime construction macro.
- [ ] Confirm contracts events and errors appear in runtime metadata.
- [ ] Confirm contracts extrinsics appear in metadata: upload code, remove code,
      instantiate, instantiate with code, and call.
- [ ] Confirm privileged calls such as code migration or schedule updates are
      governed by the intended origin.

## Runtime APIs and tooling

- [ ] Add the contracts runtime API implementation required by the SDK version.
- [ ] Confirm dry-run or call-estimation workflows work from a UI or client
      script.
- [ ] Confirm contract storage inspection works if supported by the SDK version.
- [ ] Confirm debug output is only available in local or explicitly approved
      environments.

## Genesis and chain spec

- [ ] Fund development accounts with enough balance for upload, instantiation,
      calls, and storage deposits.
- [ ] Document contract-related constants in the local chain spec notes.
- [ ] Confirm no production chain spec accidentally uses loose local-development
      limits.
- [ ] Confirm contract pallet storage starts empty unless the chain
      intentionally preloads code.

## Local verification

- [ ] Build the node.
- [ ] Run the node in development mode.
- [ ] Connect Polkadot.js Apps, Contracts UI, or a script to the local node.
- [ ] Compile an ink! starter contract.
- [ ] Upload the contract bundle.
- [ ] Instantiate the contract.
- [ ] Call a read message.
- [ ] Call a mutating message.
- [ ] Confirm events, balances, deposits, and storage behave as expected.

## Documentation

- [ ] Document the chosen runtime constants and why they are suitable for the
      environment.
- [ ] Document the upload, instantiate, and call flow.
- [ ] Document known limitations such as maximum code size or disabled chain
      extensions.
- [ ] Document how developers should estimate gas and debug failed calls.
