# Implementing Off-Chain Workers in Substrate

## Overview

Substrate off-chain workers let a runtime run node-local work after block
import without making that work part of block execution. They are useful when a
chain needs to observe on-chain state, fetch or compute data outside consensus,
and then optionally submit a transaction back to the chain.

The important boundary is simple:

- On-chain runtime execution must be deterministic.
- Off-chain worker execution can be nondeterministic.
- The worker cannot directly mutate chain state.
- The worker changes chain state only by submitting an extrinsic.

This makes off-chain workers a good fit for tasks such as price feeds,
index-assisted lookups, signed reports, heavy local computation, or periodic
maintenance tasks. It also makes them easy to misuse. If a result must be
trusted by every validator, the result must still be verified on-chain.

## Where Off-Chain Workers Sit

A Substrate node and runtime communicate through runtime APIs and host
functions. An off-chain worker is exposed through the runtime's off-chain worker
API, and the node can call it after importing a block.

That call is not a normal state transition. Any direct storage change made
inside the off-chain worker context is discarded from consensus state. The
worker has access to additional host functions, including HTTP requests, local
off-chain storage, random seed generation, timestamps, validator checks, and
transaction submission.

The usual flow is:

1. A block is imported.
2. The node calls the runtime's `offchain_worker` hook.
3. The worker reads chain state or local off-chain storage.
4. The worker performs local work such as an HTTP request or computation.
5. The worker submits a signed or unsigned transaction if the chain should
   record the result.
6. The transaction pool validates and propagates that extrinsic like any other
   transaction.

Different nodes may run the worker at different times, or may not run it at
all. Do not design protocol-critical logic that depends on every node running an
off-chain worker.

## When to Use an Off-Chain Worker

Use an off-chain worker when the runtime needs logic that is closely coupled to
runtime types and storage, but the actual work should not happen during block
execution.

Good use cases include:

- Fetching external data and submitting a bounded report on-chain.
- Computing a derived value from on-chain state and submitting a result.
- Preparing signed validator or authority reports.
- Running local maintenance that depends on runtime storage layout.
- Coordinating node-local state across forks with off-chain storage.

Consider a separate off-chain service instead when:

- The logic does not need runtime types.
- The code changes independently from runtime upgrades.
- The task needs richer networking, scheduling, or observability.
- Many independent operators should run the same service.
- You can use a normal indexer, backend worker, or bot safely.

The strongest reason to embed the logic in the runtime is version coupling. The
worker is compiled with the runtime, so it stays aligned with runtime storage
types and dispatchable calls after upgrades.

## Basic Pallet Hook

FRAME exposes off-chain workers through pallet hooks. A minimal pallet shape
looks like this:

```rust
use frame_support::pallet_prelude::*;
use frame_system::pallet_prelude::*;

#[frame_support::pallet]
pub mod pallet {
    use super::*;

    #[pallet::config]
    pub trait Config: frame_system::Config {}

    #[pallet::pallet]
    pub struct Pallet<T>(_);

    #[pallet::hooks]
    impl<T: Config> Hooks<BlockNumberFor<T>> for Pallet<T> {
        fn offchain_worker(block_number: BlockNumberFor<T>) {
            log::info!("running off-chain worker at block {:?}", block_number);
        }
    }
}
```

This function runs in the off-chain worker context. Keep it small, defensive,
and explicit about failure handling. The hook can run every block, so production
workers normally add guards to avoid repeating expensive work.

## Avoid Running Every Block

Many examples start with `offchain_worker(block_number)` and immediately do
work. That is fine for learning, but it is usually too noisy for production.

A simple cadence guard can run the worker every N blocks:

```rust
const FETCH_INTERVAL: u32 = 10;

#[pallet::hooks]
impl<T: Config> Hooks<BlockNumberFor<T>> for Pallet<T> {
    fn offchain_worker(block_number: BlockNumberFor<T>) {
        let block_number_u32: u32 = block_number.saturated_into();

        if block_number_u32 % FETCH_INTERVAL != 0 {
            return;
        }

        if let Err(error) = Self::fetch_and_submit() {
            log::warn!("off-chain worker failed: {:?}", error);
        }
    }
}
```

Cadence is only one guard. In a real pallet, also consider local locks, retry
limits, block deadlines, and transaction-pool duplicate checks.

## Making HTTP Requests

Off-chain workers can perform HTTP requests because they run outside consensus.
That does not mean the blockchain itself has deterministic HTTP access. The
request is node-local and nondeterministic.

A typical request flow is:

1. Create a request.
2. Set headers if needed.
3. Send the request with a deadline.
4. Read the response body.
5. Parse the body into a bounded type.
6. Submit a transaction containing the result.

Example shape:

```rust
use sp_runtime::offchain::http;
use sp_runtime::offchain::Duration;

fn fetch_price() -> Result<u64, &'static str> {
    let deadline = sp_io::offchain::timestamp()
        .add(Duration::from_millis(3_000));

    let request = http::Request::get("https://example.com/price");
    let pending = request
        .deadline(deadline)
        .send()
        .map_err(|_| "failed to start request")?;

    let response = pending
        .try_wait(deadline)
        .map_err(|_| "request timed out")?
        .map_err(|_| "request failed")?;

    if response.code != 200 {
        return Err("unexpected status code");
    }

    let body = response.body().collect::<Vec<u8>>();
    parse_price(&body)
}
```

Treat this as a pattern, not a drop-in snippet. Exact imports and helper APIs
can differ between Polkadot SDK versions.

## Submitting Signed Transactions

A signed transaction is the safest default when the worker has an account that
can pay fees and sign payloads. It gives the chain a normal account origin and
lets existing transaction validation rules apply.

The pallet configuration needs an authority ID and signed transaction support:

```rust
use frame_system::offchain::CreateSignedTransaction;

#[pallet::config]
pub trait Config:
    frame_system::Config + CreateSignedTransaction<Call<Self>>
{
    type RuntimeEvent: From<Event<Self>>
        + IsType<<Self as frame_system::Config>::RuntimeEvent>;

    type AuthorityId: AppCrypto<Self::Public, Self::Signature>;
}
```

Then the worker can use `Signer`:

```rust
use frame_system::offchain::Signer;

fn submit_signed(value: u64) -> Result<(), &'static str> {
    let signer = Signer::<T, T::AuthorityId>::any_account();

    if !signer.can_sign() {
        return Err("no local account available");
    }

    let results = signer.send_signed_transaction(|_account| {
        Call::submit_value { value }
    });

    for (_account, result) in &results {
        if result.is_err() {
            return Err("signed transaction failed");
        }
    }

    Ok(())
}
```

Use signed transactions when accountability, fees, and replay protection should
come from normal account mechanics.

## Submitting Unsigned Transactions

Unsigned transactions are useful when the result should not be tied to a normal
fee-paying account. They require careful validation because anyone can submit
the same call from outside the worker.

The pallet must implement unsigned validation:

```rust
use sp_runtime::transaction_validity::{
    InvalidTransaction, TransactionSource, TransactionValidity, ValidTransaction,
};

#[pallet::validate_unsigned]
impl<T: Config> ValidateUnsigned for Pallet<T> {
    type Call = Call<T>;

    fn validate_unsigned(
        source: TransactionSource,
        call: &Self::Call,
    ) -> TransactionValidity {
        match call {
            Call::submit_value { value } => {
                Self::validate_submitted_value(source, *value)
            }
            _ => InvalidTransaction::Call.into(),
        }
    }
}
```

Validation should be strict. Include checks such as:

- Is the value bounded and well-formed?
- Is the block number or round fresh?
- Is the payload signed by an expected authority?
- Does the transaction have a useful `provides` tag to prevent duplicates?
- Is the transaction priority appropriate?
- Does the transaction expire with a reasonable `longevity`?

Never assume that an unsigned call came from your off-chain worker. The
transaction pool only sees an unsigned extrinsic.

## Signed Payloads

A common compromise is an unsigned extrinsic carrying a signed payload. The
extrinsic itself is unsigned, but the payload proves it came from an authorized
key.

Conceptually:

1. The worker reads or fetches data.
2. The worker signs a payload with an off-chain authority key.
3. The worker submits an unsigned transaction containing the payload and
   signature.
4. `validate_unsigned` verifies the signature, freshness, and duplicate tags.
5. The dispatchable stores the result if the checks pass.

This pattern works well for oracle-style reports where the reporter set is not
the same as normal user accounts.

## Off-Chain Storage

Off-chain workers have access to node-local storage. This storage is not part of
consensus and is not visible to other nodes.

Use it for:

- remembering the last processed block,
- avoiding duplicate HTTP requests,
- caching small node-local data,
- coordinating retry attempts,
- handling fork-aware or persistent local state.

Substrate exposes local storage operations such as get, set, clear, and
compare-and-set. Use compare-and-set style locking when multiple worker runs
could race.

Example shape:

```rust
use sp_runtime::offchain::storage::StorageValueRef;

fn should_run(block_number: u32) -> bool {
    let key = b"my-pallet::last-run";
    let storage = StorageValueRef::persistent(key);

    if let Ok(Some(last)) = storage.get::<u32>() {
        if block_number <= last + 10 {
            return false;
        }
    }

    storage.set(&block_number);
    true
}
```

Because this data is local, it must never be the only source of truth for
consensus decisions.

## On-Chain Verification

An off-chain worker can produce data, but the runtime must decide whether to
accept it. The runtime cannot trust a response just because it came from an
off-chain worker.

Good verification strategies include:

- require signatures from known authority keys,
- require multiple independent reports,
- bound values and reject impossible changes,
- attach block numbers or rounds to prevent replay,
- use unsigned transaction validation to reject duplicates early,
- store only compact outputs instead of raw unbounded responses,
- emit events for accepted and rejected submissions.

For oracle data, consider median or quorum-based aggregation rather than
accepting a single node's value.

## Error Handling

Off-chain workers should fail quietly and recover on the next eligible block.
They should not panic for normal network failures.

Handle at least these cases:

- no local signing account is configured,
- HTTP timeout,
- non-200 response,
- malformed response body,
- stale or duplicate payload,
- transaction submission failure,
- transaction rejected by the pool,
- storage lock already held.

Log enough context to debug the issue, but avoid logging secrets, raw private
keys, or large response bodies.

## Testing Strategy

Testing off-chain workers usually needs two layers.

### Pallet unit tests

Use mock runtime tests for dispatchables and unsigned validation. These tests
should verify:

- valid submissions are accepted,
- malformed submissions are rejected,
- duplicate `provides` tags prevent repeated transactions,
- stale rounds or block numbers are rejected,
- events and storage updates are correct.

### Off-chain worker tests

Use off-chain testing utilities to mock HTTP responses, local storage, and
transaction submission. These tests should verify:

- the worker skips blocks outside the cadence,
- the worker handles request failures,
- successful fetches produce the expected transaction,
- local locks prevent duplicate work,
- signed payloads are generated and verified.

Do not rely only on manual node testing. Most off-chain worker bugs are logic
bugs around validation, duplicate prevention, and stale data.

## Security Checklist

Before shipping an off-chain worker, review these points:

- Can anyone submit the same unsigned extrinsic?
- Does `validate_unsigned` reject bad, stale, and duplicate payloads?
- Are response sizes bounded before decoding?
- Are deadlines used for HTTP requests?
- Is there a retry strategy that avoids spamming the network?
- Does the worker run less often than every block unless necessary?
- Can the runtime verify the data without trusting one node?
- Are errors logged without leaking sensitive data?
- Does the pallet behave safely when no off-chain worker runs?
- Does a runtime upgrade keep worker code aligned with storage and call types?

The last point is the main design principle: off-chain workers improve
integration between node-local work and runtime logic, but they do not remove
the need for on-chain verification.

## Minimal Implementation Plan

For a new pallet, implement the feature in this order:

1. Define the dispatchable that records a bounded result.
2. Add strict validation for the result.
3. Add events for accepted and rejected updates.
4. Add the off-chain worker hook with cadence control.
5. Add HTTP or computation logic with deadlines and bounded parsing.
6. Submit a signed transaction or an unsigned transaction with signed payload.
7. Add unit tests for validation.
8. Add off-chain tests for request and transaction behavior.
9. Run a local node with off-chain workers enabled and inspect logs.
10. Document how operators configure keys and worker settings.

This order keeps consensus-critical validation ahead of node-local networking
code.

## References

- [Polkadot SDK reference: FRAME offchain workers](https://paritytech.github.io/polkadot-sdk/master/polkadot_sdk_docs/reference_docs/frame_offchain_workers/index.html)
- [Polkadot SDK API: `sp_io::offchain`](https://paritytech.github.io/polkadot-sdk/master/sp_io/offchain/index.html)
- [Substrate off-chain worker example](https://github.com/paritytech/polkadot-sdk/tree/master/substrate/frame/examples/offchain-worker)
- [FRAME unsigned transaction validation](https://paritytech.github.io/polkadot-sdk/master/frame_support/attr.pallet.html#validate-unsigned-palletvalidate_unsigned-optional)
