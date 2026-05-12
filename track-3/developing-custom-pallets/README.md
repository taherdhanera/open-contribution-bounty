# Developing Custom Pallets with Substrate

## Overview

FRAME pallets are the building blocks of a Substrate runtime. A pallet owns a
specific slice of blockchain logic: storage, callable extrinsics, events,
errors, hooks, genesis configuration, benchmarking, migrations, and tests.

This guide walks through a practical approach to designing and building a
custom pallet for a Polkadot SDK-based chain. It focuses on the parts that make
a pallet production-ready:

- clear runtime configuration,
- bounded storage,
- explicit errors,
- predictable events,
- safe dispatchables,
- weights and benchmarking,
- tests before runtime integration,
- upgrade and migration planning.

The examples use a small "membership registry" pallet because it is simple
enough to understand but still exercises the core concepts.

## What a Pallet Should Own

Before writing code, define the boundary. A good pallet has one clear reason to
exist.

Good pallet responsibilities:

- balances a specific domain rule,
- records state that must be verified by consensus,
- exposes dispatchables that users or governance can call,
- emits events for indexers and interfaces,
- validates inputs before changing storage,
- integrates with other pallets through traits.

Poor pallet responsibilities:

- large off-chain business workflows,
- unbounded user content,
- logic that can be handled by a normal backend,
- unrelated features grouped because they are convenient,
- data that does not need consensus.

If the feature only needs an indexer, service, or UI flow, do not put it in the
runtime. Runtime code is expensive to execute, hard to upgrade casually, and
must remain deterministic.

## Project Layout

A typical Polkadot SDK parachain workspace keeps custom pallets under
`pallets/` and integrates them into `runtime/`.

Example layout:

```text
my-chain/
  Cargo.toml
  node/
  runtime/
    Cargo.toml
    src/
      lib.rs
      configs/
  pallets/
    membership-registry/
      Cargo.toml
      src/
        lib.rs
        mock.rs
        tests.rs
        benchmarking.rs
        weights.rs
```

Keep the pallet small at first. Add benchmarking, migrations, and runtime
adapters as the behavior becomes stable.

## Create the Pallet Crate

Inside the parachain template workspace:

```bash
cd pallets
cargo new --lib membership-registry
```

The root workspace usually includes `pallets/*` as members, so the new crate is
picked up automatically. If not, add it to the workspace members.

## Configure `Cargo.toml`

Use workspace dependencies so the pallet stays aligned with the runtime's
Polkadot SDK version.

```toml
[package]
name = "pallet-membership-registry"
version = "0.1.0"
description = "A custom FRAME pallet for managing bounded membership records."
license = "Unlicense"
edition.workspace = true
authors.workspace = true
repository.workspace = true
publish = false

[dependencies]
codec = { features = ["derive"], workspace = true }
scale-info = { features = ["derive"], workspace = true }
frame = { features = ["experimental", "runtime"], workspace = true }

[dev-dependencies]
sp-io.workspace = true

[features]
default = ["std"]
std = [
    "codec/std",
    "scale-info/std",
    "frame/std",
]
runtime-benchmarks = [
    "frame/runtime-benchmarks",
]
try-runtime = [
    "frame/try-runtime",
]
```

Exact dependency names can differ by SDK release. The principle is stable:
inherit versions from the runtime workspace instead of mixing crate versions by
hand.

## Start with a Minimal Scaffold

The pallet module contains the core pieces: configuration, storage, events,
errors, and calls.

```rust
#![cfg_attr(not(feature = "std"), no_std)]

pub use pallet::*;

#[frame::pallet]
pub mod pallet {
    use frame::prelude::*;

    #[pallet::pallet]
    pub struct Pallet<T>(_);

    #[pallet::config]
    pub trait Config: frame_system::Config {
        type RuntimeEvent: From<Event<Self>>
            + IsType<<Self as frame_system::Config>::RuntimeEvent>;

        #[pallet::constant]
        type MaxMembers: Get<u32>;

        #[pallet::constant]
        type MaxNameLength: Get<u32>;

        type WeightInfo: WeightInfo;
    }
}
```

The `Config` trait is the pallet's interface with the runtime. Put runtime-level
choices there: limits, hooks into other pallets, origin rules, currency traits,
and weight implementations.

## Design Storage Carefully

Runtime storage is expensive and permanent. Make it bounded wherever possible.

For the membership registry, we need:

- a record for each account,
- a bounded list of all members,
- maybe a count for cheap reads.

```rust
#[derive(
    Encode,
    Decode,
    Clone,
    PartialEq,
    Eq,
    RuntimeDebug,
    TypeInfo,
    MaxEncodedLen,
)]
pub struct MemberInfo<BoundedName> {
    pub name: BoundedName,
    pub joined_at: u32,
}

#[pallet::storage]
pub type Members<T: Config> = StorageMap<
    _,
    Blake2_128Concat,
    T::AccountId,
    MemberInfo<BoundedVec<u8, T::MaxNameLength>>,
    OptionQuery,
>;

#[pallet::storage]
pub type MemberList<T: Config> = StorageValue<
    _,
    BoundedVec<T::AccountId, T::MaxMembers>,
    ValueQuery,
>;
```

Use `BoundedVec` instead of `Vec` for user-provided data. Avoid unbounded
iteration over large maps inside dispatchables. If the pallet must iterate,
bound the collection or move the work into a migration, off-chain process, or
batched extrinsic.

## Events

Events are the public timeline of your pallet. UIs, indexers, and tests depend
on them.

```rust
#[pallet::event]
#[pallet::generate_deposit(pub(super) fn deposit_event)]
pub enum Event<T: Config> {
    MemberRegistered { who: T::AccountId },
    MemberUpdated { who: T::AccountId },
    MemberRemoved { who: T::AccountId },
}
```

Prefer events that describe domain outcomes instead of implementation details.
Emit events only after storage changes succeed.

## Errors

Errors should be specific enough to debug without reading the source.

```rust
#[pallet::error]
pub enum Error<T> {
    AlreadyMember,
    NotMember,
    NameTooLong,
    TooManyMembers,
}
```

Avoid generic errors like `BadInput` unless the failure really cannot be more
specific.

## Dispatchables

Dispatchables are the extrinsics users call. They should validate first, mutate
storage second, and emit events last.

```rust
#[pallet::call]
impl<T: Config> Pallet<T> {
    #[pallet::call_index(0)]
    #[pallet::weight(T::WeightInfo::register())]
    pub fn register(origin: OriginFor<T>, name: Vec<u8>) -> DispatchResult {
        let who = ensure_signed(origin)?;

        ensure!(!Members::<T>::contains_key(&who), Error::<T>::AlreadyMember);

        let bounded_name: BoundedVec<_, T::MaxNameLength> =
            name.try_into().map_err(|_| Error::<T>::NameTooLong)?;

        MemberList::<T>::try_mutate(|members| {
            members
                .try_push(who.clone())
                .map_err(|_| Error::<T>::TooManyMembers)
        })?;

        let now = frame_system::Pallet::<T>::block_number()
            .saturated_into::<u32>();

        Members::<T>::insert(
            &who,
            MemberInfo {
                name: bounded_name,
                joined_at: now,
            },
        );

        Self::deposit_event(Event::MemberRegistered { who });
        Ok(())
    }

    #[pallet::call_index(1)]
    #[pallet::weight(T::WeightInfo::update_name())]
    pub fn update_name(origin: OriginFor<T>, name: Vec<u8>) -> DispatchResult {
        let who = ensure_signed(origin)?;

        let bounded_name: BoundedVec<_, T::MaxNameLength> =
            name.try_into().map_err(|_| Error::<T>::NameTooLong)?;

        Members::<T>::try_mutate(&who, |maybe_member| {
            let member = maybe_member.as_mut().ok_or(Error::<T>::NotMember)?;
            member.name = bounded_name;
            Ok::<(), DispatchError>(())
        })?;

        Self::deposit_event(Event::MemberUpdated { who });
        Ok(())
    }
}
```

The pattern is deliberate:

1. Authenticate the origin.
2. Check preconditions.
3. Convert unbounded input into bounded types.
4. Mutate storage with `try_mutate` where failure is possible.
5. Emit a domain event.

## Origin Design

Not every call should be `ensure_signed`. Choose the origin based on who should
be allowed to act.

Common patterns:

- user-owned action: `ensure_signed(origin)?`,
- governance/admin action: `T::AdminOrigin::ensure_origin(origin)?`,
- root-only action: `ensure_root(origin)?`,
- pallet-to-pallet internal action: private helper function, not a dispatchable.

For configurable admin origin:

```rust
#[pallet::config]
pub trait Config: frame_system::Config {
    type AdminOrigin: EnsureOrigin<Self::RuntimeOrigin>;
}
```

Use the narrowest origin that matches the domain rule. Do not use root for
routine operations if a custom admin origin or collective origin is more
appropriate.

## Weights

Every dispatchable needs a weight. During early development, simple placeholder
weights are common, but production pallets should benchmark their calls.

```rust
pub trait WeightInfo {
    fn register() -> Weight;
    fn update_name() -> Weight;
    fn remove() -> Weight;
}

impl WeightInfo for () {
    fn register() -> Weight {
        Weight::from_parts(10_000, 0)
    }

    fn update_name() -> Weight {
        Weight::from_parts(10_000, 0)
    }

    fn remove() -> Weight {
        Weight::from_parts(10_000, 0)
    }
}
```

This is only a development shape. Final weights should come from benchmarks and
include database reads and writes.

## Hooks

Hooks let a pallet run logic around block production or runtime lifecycle
events.

Use hooks for:

- scheduled cleanup,
- periodic accounting,
- lazy migrations,
- invariant checks,
- off-chain workers.

Example:

```rust
#[pallet::hooks]
impl<T: Config> Hooks<BlockNumberFor<T>> for Pallet<T> {
    fn on_initialize(_n: BlockNumberFor<T>) -> Weight {
        Weight::zero()
    }
}
```

Be conservative with hooks. Logic in `on_initialize` runs automatically and can
affect every block. It must be bounded and accurately weighted.

## Genesis Configuration

Genesis configuration lets a chain start with initial pallet state.

```rust
#[pallet::genesis_config]
#[derive(DefaultNoBound)]
pub struct GenesisConfig<T: Config> {
    pub initial_members: Vec<(T::AccountId, Vec<u8>)>,
}

#[pallet::genesis_build]
impl<T: Config> BuildGenesisConfig for GenesisConfig<T> {
    fn build(&self) {
        for (account, name) in &self.initial_members {
            let bounded_name: BoundedVec<_, T::MaxNameLength> =
                name.clone().try_into().expect("genesis name too long");

            Members::<T>::insert(
                account,
                MemberInfo {
                    name: bounded_name,
                    joined_at: 0,
                },
            );

            MemberList::<T>::try_append(account)
                .expect("too many genesis members");
        }
    }
}
```

Keep genesis validation strict. It is better to fail chain-spec generation than
to launch with invalid state.

## Unit Testing

Test the pallet before integrating it into a full runtime. A mock runtime keeps
feedback fast.

Typical test files:

- `mock.rs`: mock runtime and genesis builder,
- `tests.rs`: dispatchable and storage tests,
- `benchmarking.rs`: benchmark cases,
- `weights.rs`: generated or placeholder weights.

Useful tests for the registry pallet:

```rust
#[test]
fn register_adds_member() {
    new_test_ext().execute_with(|| {
        assert_ok!(MembershipRegistry::register(
            RuntimeOrigin::signed(1),
            b"Alice".to_vec(),
        ));

        assert!(Members::<Test>::contains_key(1));
        System::assert_last_event(
            Event::MemberRegistered { who: 1 }.into(),
        );
    });
}

#[test]
fn duplicate_register_fails() {
    new_test_ext().execute_with(|| {
        assert_ok!(MembershipRegistry::register(
            RuntimeOrigin::signed(1),
            b"Alice".to_vec(),
        ));

        assert_noop!(
            MembershipRegistry::register(
                RuntimeOrigin::signed(1),
                b"Alice".to_vec(),
            ),
            Error::<Test>::AlreadyMember,
        );
    });
}
```

Test failures and edge cases, not only the happy path.

## Benchmarking

Benchmarks prove how much block weight a call consumes. They should exercise the
worst realistic case for each dispatchable.

For `register`, benchmark:

- maximum name length,
- member list near capacity,
- database read/write behavior.

For `remove`, benchmark:

- removing from the end of the list,
- removing from the middle if the implementation scans,
- cleanup of all related storage items.

After benchmarks are generated, wire the generated `WeightInfo` into the
runtime:

```rust
impl pallet_membership_registry::Config for Runtime {
    type RuntimeEvent = RuntimeEvent;
    type MaxMembers = ConstU32<10_000>;
    type MaxNameLength = ConstU32<64>;
    type WeightInfo = pallet_membership_registry::weights::SubstrateWeight<Runtime>;
}
```

## Runtime Integration

To add the pallet to a runtime:

1. Add the pallet dependency to `runtime/Cargo.toml`.
2. Enable the pallet's `std` feature in runtime features.
3. Implement the pallet `Config` trait for `Runtime`.
4. Add the pallet to the runtime construct with a unique pallet index.
5. Configure genesis state if needed.
6. Compile the runtime.
7. Run a local node and submit test extrinsics.

Example dependency:

```toml
pallet-membership-registry = {
    path = "../pallets/membership-registry",
    default-features = false
}
```

Example runtime construct entry:

```rust
#[runtime::pallet_index(51)]
pub type MembershipRegistry = pallet_membership_registry;
```

Pallet indices are part of runtime metadata and call encoding. Do not reuse or
change indices casually after a chain is live.

## Migrations

Storage layout changes require migrations. Plan for them before the first
production release.

Migration checklist:

- add a `StorageVersion`,
- write an idempotent migration,
- bound migration work or make it multi-block,
- test old storage to new storage,
- run `try-runtime` where available,
- include rollback and monitoring notes in the release plan.

Example shape:

```rust
#[pallet::storage_version]
pub const STORAGE_VERSION: StorageVersion = StorageVersion::new(1);
```

When storage changes later, bump the version and implement a migration from the
old version to the new one.

## Best Practices

### Keep storage bounded

Bound user input and collections with `BoundedVec`, limits in `Config`, or
pagination. Unbounded runtime work can halt block production.

### Use explicit domain errors

Good errors improve UI messages and test clarity. They also make audits easier.

### Avoid hidden side effects

Dispatchables should make their storage writes clear. If a call mutates several
items, keep that logic in one internal helper and test it directly through the
dispatchable.

### Design events for indexers

Events should include enough context for downstream consumers. For example,
include `who` in membership events.

### Benchmark before production

Placeholder weights are acceptable during exploration, not in production.

### Test the failure path

Every `ensure!` and `try_mutate` failure should have a test.

### Prefer traits for pallet-to-pallet coupling

If another pallet needs membership checks, expose a small trait instead of
forcing direct storage access.

```rust
pub trait MembershipProvider<AccountId> {
    fn is_member(who: &AccountId) -> bool;
}
```

Then implement it for the pallet. This keeps integration points clean.

## Common Mistakes

- Leaving user input as unbounded `Vec`.
- Iterating over large maps in dispatchables.
- Using root origin for routine user actions.
- Forgetting `RuntimeEvent` in the `Config` trait.
- Emitting events before all storage changes succeed.
- Not testing duplicate or missing-state errors.
- Reusing a pallet index already used by another pallet.
- Changing storage layout without a migration.
- Shipping placeholder weights.
- Mixing Polkadot SDK crate versions.

## Practical Build Order

Use this order for a new pallet:

1. Write the pallet boundary and storage model in plain language.
2. Define `Config` constants and origin types.
3. Add bounded storage.
4. Add events and errors.
5. Implement one dispatchable end to end.
6. Add mock runtime tests.
7. Add the remaining dispatchables.
8. Add benchmarks and weights.
9. Integrate into the runtime.
10. Run the chain locally and test extrinsics.
11. Add migration planning before changing live storage.

This order keeps the pallet testable while it is still small.

## References

- [Polkadot Developer Docs: Create a Custom Pallet](https://docs.polkadot.com/parachains/customize-runtime/pallet-development/create-a-pallet/)
- [Polkadot Developer Docs: Mock Your Runtime](https://docs.polkadot.com/parachains/customize-runtime/pallet-development/mock-runtime/)
- [Polkadot Developer Docs: Unit Test Pallets](https://docs.polkadot.com/parachains/customize-runtime/pallet-development/pallet-testing/)
- [Polkadot Developer Docs: Benchmark a Custom Pallet](https://docs.polkadot.com/parachains/customize-runtime/pallet-development/benchmark-pallet/)
- [Polkadot SDK example pallet](https://paritytech.github.io/polkadot-sdk/master/pallet_example_basic/index.html)
- [OpenGuild pallet cookbook](https://github.com/openguild-labs/pallet-cookbook)
