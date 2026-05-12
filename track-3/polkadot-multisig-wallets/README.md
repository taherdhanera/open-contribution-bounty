# Creating Multi-Signature Wallets on Polkadot

## Overview

A multi-signature account, usually called a multisig, is an account controlled
by a group of signers instead of one private key. A transaction from the
multisig account is executed only after the required number of signers approve
the same call.

Multisigs are useful for teams, DAOs, treasuries, validators, and high-value
accounts because they reduce single-key risk. A compromised signer can no
longer move funds alone if the threshold requires additional approvals.

This guide explains how multisig accounts work on Polkadot and Substrate-based
chains, how to create one with Polkadot-JS Apps, how a transaction moves from
proposal to execution, and which operational details matter before using a
multisig in production.

## Core concepts

A multisig account is defined by two inputs:

- signatories: the accounts allowed to approve the call,
- threshold: the number of approvals required before the call executes.

For example, a team can create a multisig with Alice, Bob, and Charlie as
signers and a threshold of 2. Any two of the three signers can approve and
execute a call. If one signer loses access or disagrees, the remaining two can
still act.

The multisig address is deterministic. The chain derives it from the sorted
signatory accounts and the threshold. The order used when entering signers in a
UI does not change the final multisig address, but the order used in low-level
extrinsics still matters because the `other_signatories` argument must be sorted
the way the runtime expects.

## When to use a multisig

Use a multisig when a single private key is too risky:

- team treasury management,
- protocol operations,
- validator stash or controller management,
- governance participation,
- parachain team accounts,
- shared deployment or upgrade accounts,
- cold-storage workflows where one signer prepares and others approve.

Do not treat a multisig as a replacement for operational discipline. Each
signer still needs secure key storage, recovery planning, and a clear approval
process.

## Recommended threshold patterns

The threshold should match the risk and the team size.

| Setup | Use case | Tradeoff |
| --- | --- | --- |
| 2 of 3 | Small team wallet | Good balance between safety and recovery |
| 3 of 5 | Treasury or operations | Tolerates two unavailable signers |
| 4 of 7 | DAO or larger working group | Higher safety, slower coordination |
| N of N | Emergency-only use | Highest agreement, highest lockout risk |

Avoid a threshold of 1 for production custody. It provides little benefit over a
normal single-signature account unless it is used for a specific technical
workflow.

## Before you start

Prepare the following:

- signer accounts funded enough to pay normal transaction fees,
- the list of signer addresses,
- the approval threshold,
- a test network such as Westend for the first run,
- a written policy for what each signer must verify before approving.

If the multisig will hold real funds, test the full flow with a small amount
first. Do not begin with treasury-scale transfers.

## Create a multisig in Polkadot-JS Apps

Polkadot-JS Apps can create and manage multisig accounts from the Accounts tab.
The exact UI may change, but the workflow is:

1. Open Polkadot-JS Apps and connect to the target network.
2. Create or import the individual signer accounts.
3. Go to Accounts.
4. Choose the multisig creation flow.
5. Enter the other signer addresses.
6. Set the threshold.
7. Save the generated multisig account.
8. Fund the multisig address with a small test amount.

The multisig account has its own address. That address can receive DOT or other
assets like any other account. The difference is that outgoing calls must be
approved by the required signers.

## How a multisig transaction works

A multisig transaction is not just "several people sign the same transaction."
It is a runtime workflow managed by the multisig pallet.

The high-level flow is:

1. A signer creates a call to be executed by the multisig.
2. The chain records the pending call and reserves a deposit from the first
   signer.
3. Other signers approve the same call.
4. When the threshold is reached, the call executes from the multisig account.
5. The reserved deposit is released.

The main extrinsics are:

- `multisig.asMulti`: submit the full call and approve it. This is used by the
  first signer and often by the final signer.
- `multisig.approveAsMulti`: approve by call hash without submitting the full
  call.
- `multisig.cancelAsMulti`: cancel a pending multisig call.

For simple user workflows, the Accounts tab hides many details. For developer
or power-user workflows, the Extrinsics tab exposes the raw calls.

## Deposits and fees

When a new multisig call is opened, the first signer reserves a deposit. This
deposit exists because the pending call consumes chain state until it is
executed or cancelled.

The deposit is calculated from runtime constants:

```text
deposit = depositBase + threshold * depositFactor
```

Only the first signer reserves this call deposit. Other signers still pay their
normal transaction fees for approvals. Once the call executes or is cancelled,
the reserved deposit is released.

This matters operationally:

- the first signer must have enough free balance for the deposit and fees,
- pending calls should not be abandoned,
- old pending calls should be cancelled if the team no longer wants them,
- signers should understand why some balance is temporarily locked.

## Call hash and call data

The call hash identifies the exact runtime call being approved. For example, if
the multisig is approving a balance transfer, the hash commits to the transfer
destination, amount, pallet, method, and encoded call data.

Signers should never approve a call hash blindly. They should verify the full
decoded call before approval:

- destination account,
- amount,
- asset,
- network,
- pallet and method,
- any proxy, staking, governance, or XCM parameters,
- expected fees and deposits.

If a signer only receives a call hash out of context, they should ask for the
raw call data or use a trusted UI that decodes it before signing.

## Example: 2 of 3 transfer flow

Assume Alice, Bob, and Charlie control a 2 of 3 multisig. The multisig needs to
transfer 1 DOT to a vendor.

1. Alice prepares a `balances.transferKeepAlive` call from the multisig account.
2. Alice submits `multisig.asMulti` with the full transfer call.
3. Alice pays the transaction fee and reserves the multisig call deposit.
4. Bob reviews the decoded transfer.
5. Bob submits `multisig.asMulti` with the same call details.
6. The threshold is reached.
7. The transfer executes from the multisig account.
8. Alice's reserved deposit is released.

Bob could also use `approveAsMulti` if the workflow passes the call hash and
timepoint correctly. The final approval usually needs enough information for
the runtime to dispatch the underlying call.

## Sort signatories correctly

The runtime expects the `other_signatories` list to be sorted. If signers submit
low-level extrinsics with an incorrect order, the call can fail.

The Accounts tab normally handles this for users. When building scripts or
using the Extrinsics tab directly, use Polkadot-JS utilities or another trusted
library to sort and derive the multisig address instead of hand-ordering
addresses.

The relevant utility flow is:

```ts
import { createKeyMulti, encodeAddress, sortAddresses } from "@polkadot/util-crypto";

const signers = sortAddresses([
  "SIGNER_1",
  "SIGNER_2",
  "SIGNER_3",
]);

const threshold = 2;
const multisigPublicKey = createKeyMulti(signers, threshold);
const multisigAddress = encodeAddress(multisigPublicKey, 0);

console.log(multisigAddress);
```

Use the correct address prefix for the target network when encoding addresses.
The example uses `0`, which is the Polkadot address prefix.

## Security checklist

Before approving a multisig call, each signer should check:

- the network is correct,
- the multisig address is correct,
- the signer set and threshold are expected,
- the decoded call matches the team's approval record,
- the destination is expected,
- the amount and asset are expected,
- the call does not include hidden proxy, governance, staking, or XCM effects,
- the call hash matches the raw call data,
- the approval is still timely and has not been superseded,
- enough signers remain available to cancel the call if needed.

For high-value accounts, use an out-of-band approval record such as a signed
proposal, issue, or governance discussion. The on-chain call should match that
record exactly.

## Operational best practices

- Test on Westend before using Polkadot mainnet.
- Keep signer devices independent. Do not store all signer keys on one machine.
- Use hardware wallets where supported.
- Keep at least one recovery path for unavailable signers.
- Decide who opens calls and who performs final approval.
- Document how to cancel a pending call.
- Reconcile pending multisig calls periodically.
- Prefer small test transfers before large movements.
- Use proxies for recurring operational actions when appropriate.
- Keep a clear internal audit trail for every approval.

## Common mistakes

### Approving only a hash

A hash is not human-readable. Always decode the underlying call before
approval.

### Wrong network

An address can look familiar across networks. Confirm whether you are on
Polkadot, Kusama, Westend, or another Substrate-based chain.

### Wrong signer ordering

Low-level extrinsics require sorted `other_signatories`. Use tooling instead of
manual ordering.

### Insufficient balance for the first signer

The first signer pays fees and reserves the call deposit. If the first signer
has too little free balance, the call cannot be opened.

### Abandoned pending calls

Pending calls reserve state and lock the first signer's deposit. Cancel calls
that are no longer needed.

### Weak threshold

A 1 of 3 setup does not meaningfully protect a treasury. Pick a threshold that
matches the account's value and risk.

## Developer notes

If you are building multisig automation:

- derive multisig addresses deterministically from sorted signer addresses,
- show full decoded calls before signing,
- show the call hash and raw call bytes,
- track timepoints for pending calls,
- handle `asMulti`, `approveAsMulti`, and `cancelAsMulti`,
- surface deposit and fee estimates,
- warn when the call is on a different network than expected,
- keep an audit log of proposals and approvals.

Good multisig tooling is mostly about preventing humans from approving the
wrong call. The runtime provides the threshold mechanism, but the interface must
make the decision safe.

## Summary

Polkadot multisigs provide a strong custody pattern for teams and organizations.
They combine deterministic account generation, signer thresholds, runtime-level
approval tracking, deposits for pending calls, and cancellable execution.

The most important habits are simple:

- choose the right signer set and threshold,
- test on Westend,
- verify the full decoded call,
- keep signer keys independent,
- cancel stale calls,
- document every approval.

Used carefully, a multisig turns a high-risk single-key wallet into a shared
control process that is much harder to compromise accidentally or maliciously.

## References

- [Multi-signature accounts](https://wiki.polkadot.com/learn/learn-account-multisig/)
- [Polkadot-JS multisig guides](https://wiki.polkadot.com/learn/learn-guides-accounts-multisig/)
- [Polkadot support: create and use a multisig account](https://support.polkadot.network/support/solutions/articles/65000181826-how-to-create-and-use-a-multisig-account)
- [Polkadot-JS multisig extrinsics](https://polkadot.js.org/docs/polkadot/extrinsics/)
- [Generate a multisig account with Polkadot-JS utilities](https://polkadot.js.org/docs/util-crypto/examples/create-multisig)
- [Substrate application logic tutorial](https://docs.substrate.io/tutorials/build-application-logic/)
