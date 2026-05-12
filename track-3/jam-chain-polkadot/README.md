# JAM Chain and How It Enhances Polkadot

## Overview

JAM is the Join-Accumulate Machine, a proposed successor design for the
Polkadot relay chain. It is not simply a new parachain, a smart contract chain,
or a runtime module. It is a lower-level computation model that aims to make
Polkadot more general, more scalable, and easier to specialize for many kinds
of blockchain applications.

The current Polkadot relay chain is already optimized for one important job:
securely coordinating parachains. JAM keeps that core idea, but makes it less
opinionated. Instead of hard-coding most protocol behavior into a relay-chain
runtime, JAM moves application behavior into services that can execute work,
hold state, and communicate with other services.

This matters because Polkadot is moving from a fixed slot model toward a more
flexible blockspace market. Agile Coretime already changes how teams buy
execution resources. JAM pushes the architecture further by making those
resources usable by more than traditional parachains.

JAM should be understood as an active research and implementation effort. It is
designed for Polkadot's future architecture, but builders should still check the
latest technical material before making production assumptions.

## Polkadot Before JAM

Polkadot's current architecture has three main layers:

- the relay chain, which provides shared security and consensus,
- parachains, which use relay-chain validators for availability and validity,
- cross-chain messaging, which lets parachains exchange assets and information.

This model gives parachains strong security without each chain needing its own
validator set. The tradeoff is that the relay chain is specialized around the
parachain model. If a team wants functionality outside that model, it often has
to choose between building a parachain, writing runtime pallets, using smart
contracts on another chain, or waiting for ecosystem infrastructure to mature.

JAM is a response to that limitation. It keeps the idea of shared security for
external computation, but generalizes what the secured computation can be.

## What JAM Changes

JAM changes the mental model from "the relay chain coordinates parachains" to
"the base chain coordinates services and their work."

A service is an encapsulated unit of code, state, and balance. Services are
closer to smart contracts in the sense that they are permissionless and
application-defined. They are also closer to parachains in the sense that their
work can use Polkadot's availability, validation, and shared-security
machinery.

That combination is the important part. JAM tries to combine:

- the permissionless deployment feel of smart contracts,
- the custom execution model of appchains,
- the shared security and availability model of Polkadot,
- the resource scheduling direction introduced by Agile Coretime.

The result is a more general base for Polkadot. Parachains become one possible
service model rather than the only major abstraction.

## The Join-Accumulate Model

The name JAM comes from the operations that shape the protocol. The broad flow
is:

1. Work is collected and prepared outside the chain.
2. The work is refined into compact results.
3. Validators join those results into the chain's security process.
4. The service accumulates accepted results into its state.

The exact implementation is more technical, but this flow is enough to explain
why JAM is different from a normal transaction chain.

Most blockchains start with transactions. Users submit transactions, validators
execute them, and the block records the resulting state transition. JAM is more
work-oriented. The chain accepts structured evidence about work results, then
uses protocol rules to decide what can be accumulated into service state.

This allows the expensive computation to happen away from the main chain while
the chain still enforces correctness through guarantees, assurances, judgments,
preimages, and validator participation.

## Services

Services are the application layer of JAM. A service owns code and state, and it
can define how incoming work should be processed.

A service can represent something familiar, such as parachain logic. It can also
represent newer patterns that are awkward in the current relay-chain model:

- a rollup-style application,
- a shared verification service,
- a bridge or messaging service,
- a data-availability-heavy workload,
- a compute-heavy workload such as proof verification,
- an application-specific protocol that needs Polkadot security.

In the current relay-chain model, adding deep protocol behavior usually means
changing runtime logic or coordinating governance-controlled upgrades. In JAM,
more of that behavior can live in services. That keeps the base chain smaller
while letting application logic evolve at the service layer.

## Refine, Accumulate, and On-Transfer

JAM service code is organized around entry points that separate computation,
state updates, and service communication.

The refine step handles most of the heavy computation. It is largely stateless
and transforms work inputs into smaller work results. In a parachain-like
service, this is similar in spirit to checking a proof of validity and reducing
a large input into a compact candidate result.

The accumulate step is stateful. It takes accepted work results and folds them
into the service's state. This is where service storage changes, balances move,
new state is committed, or code upgrades become visible.

The on-transfer step handles messages and value sent from other services. This
supports asynchronous communication between services. Unlike synchronous smart
contract calls, a service should not assume that another service immediately
returns a result in the same call path.

The separation matters because it lets JAM schedule different kinds of work
more efficiently. Heavy computation, compact result handling, and stateful
updates do not all need to behave like one monolithic transaction.

## Transactionless Design

JAM is often described as transactionless. That does not mean "nothing happens
on-chain." It means the chain does not work like a normal user transaction
queue.

Instead, the chain processes specific kinds of extrinsic information:

- guarantees,
- assurances,
- judgments,
- preimages,
- tickets.

Guarantees and assurances help validators attest that a work result correctly
follows from its work item. Judgments provide a way to handle disputed or
uncertain work. Preimages support hash-linked data access. Tickets are part of
the block-production mechanism.

This design shifts the focus from executing every user action directly on the
base chain to verifying and accumulating work results.

## Polkadot Virtual Machine

JAM introduces the Polkadot Virtual Machine, usually called the PVM. The PVM is
based on RISC-V rather than WebAssembly.

That is significant for two reasons.

First, RISC-V is simple and widely understood. It is a real instruction set with
tooling support, which makes it attractive for a protocol that wants multiple
independent implementations.

Second, the PVM is designed for deterministic, metered execution. A blockchain
virtual machine must let validators agree on exactly what happened and how much
work was consumed. JAM needs that property because its model depends on
trustless verification of work across validators.

For existing Polkadot builders, the important point is that parachain validation
logic may eventually target the PVM instead of the current WebAssembly-oriented
flow. That does not mean parachain teams should stop building now. It means the
execution target may evolve as Polkadot moves toward JAM.

## How JAM Enhances Polkadot

### More general blockspace

Polkadot's current blockspace is mostly organized around parachains. Agile
Coretime makes blockspace allocation more flexible, but parachains are still the
dominant consumer model.

JAM makes the consumer model broader. Coretime can be used by arbitrary work
packages and services, not only by traditional parachain blocks. That opens the
door to services that combine computation, availability, messaging, and state in
ways that do not map cleanly to a standalone chain.

### Better scalability through parallel work

JAM separates work into stages. Heavy refine work can be performed away from the
main state update path. Accumulation folds accepted results into service state.
Service communication is asynchronous.

That separation gives the protocol more room to parallelize. Different services
can process independent work without forcing every application through a single
linear execution model.

### Less opinionated protocol design

The relay chain is powerful, but it is specialized. JAM reduces the number of
assumptions baked into the base protocol. Instead of every major feature needing
to become relay-chain functionality, more logic can live in services.

This can make the core protocol easier to reason about while still allowing
applications to innovate above it.

### Smart-contract-like deployment with stronger resource isolation

Smart contracts are easy to deploy, but they usually share one execution
environment and compete inside one fee market. Appchains offer customization,
but they require more infrastructure and coordination.

JAM services sit between those models. They are intended to be permissionless
and application-defined, but they can consume Polkadot-style resources through a
structured work model. That gives builders a path that is more flexible than a
normal smart contract and lighter than launching a full chain.

### Compatibility with Polkadot's existing direction

JAM is not a rejection of Polkadot's parachain thesis. It is a generalization of
it.

A parachain service can represent current Polkadot functionality inside the JAM
model. Agile Coretime remains part of the direction because JAM still needs a
way to allocate execution resources. Cross-chain communication remains central
because services and parachains still need to exchange information.

The long-term goal is to preserve what already works while widening what
Polkadot can secure.

### A stronger implementation culture

JAM is specified in a gray paper and supported by an implementation prize. That
matters because a protocol this fundamental should not depend on one client or
one team.

Multiple independent implementations can improve resilience. They also force the
specification to become precise enough that separate teams can build compatible
software.

## Example Use Cases

JAM could support several patterns that benefit from Polkadot security:

- parachain execution as a service,
- rollup settlement and verification,
- zero-knowledge proof verification,
- shared bridge infrastructure,
- cross-service asset and message routing,
- application-specific execution markets,
- decentralized compute services,
- protocol modules that need state but should not live in the base chain.

The common theme is not that every application becomes easier automatically. The
theme is that more applications can use Polkadot's validator-backed security
without becoming classic parachains.

## Risks and Open Questions

JAM is ambitious, so builders should keep several caveats in mind:

- JAM is still a future-facing architecture, not a production relay-chain
  replacement that application teams can assume is already live.
- Tooling, documentation, and migration paths will continue to evolve.
- Existing parachain teams need clear guidance before changing production
  architecture.
- The PVM, service model, and conformance rules require mature implementations.
- Economic parameters will matter because service capacity depends on resource
  allocation and deposits.

For now, JAM is best treated as the direction of travel for Polkadot's base
architecture rather than a feature that most application teams can directly use
today.

## Summary

JAM enhances Polkadot by turning the relay-chain idea into a more general
computation platform. It keeps Polkadot's strongest idea, shared security for
externally executed work, but applies it to a broader service model.

The main improvements are:

- services instead of only parachains,
- work results instead of normal transaction-first execution,
- refine and accumulate stages for more efficient scheduling,
- PVM-based deterministic execution,
- better alignment with Agile Coretime,
- more room for parallelism and application-specific protocol design.

If Polkadot 1.0 proved that shared security for parachains can work, JAM aims
to make that security useful for a wider set of decentralized applications.

## References

- [Polkadot Wiki: JAM Chain](https://wiki.polkadot.com/learn/learn-jam-chain/)
- [Polkadot Wiki: JAM FAQ](https://wiki.polkadot.com/learn/learn-jam-faq/)
- [JAM Gray Paper](https://graypaper.com/)
- [Web3 Foundation: Decentralized JAM](https://jam.web3.foundation/)
