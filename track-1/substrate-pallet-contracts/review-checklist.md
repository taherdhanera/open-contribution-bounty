# Review Checklist

Use this checklist before merging or shipping a contracts-enabled runtime.

## Correctness

- [ ] `pallet-contracts` is included in the runtime and visible in metadata.
- [ ] Contract upload, instantiate, and call extrinsics execute on a local
      chain.
- [ ] Runtime APIs support dry-runs or estimation for contract calls.
- [ ] Storage deposits are charged and refunded according to the SDK behavior.
- [ ] Contract events are emitted and observable through normal tooling.
- [ ] Runtime upgrades preserve contracts pallet storage compatibility or
      include a documented migration.

## Security

- [ ] Contract execution cannot dispatch unrestricted runtime calls.
- [ ] Chain extensions are absent or audited and documented.
- [ ] Debug and unstable interfaces are disabled outside approved development
      environments.
- [ ] Maximum code size and execution limits are not copied blindly from a
      sample chain.
- [ ] Schedule changes require the intended governance or privileged origin.
- [ ] Contracts cannot bypass balance, origin, or call filter assumptions.

## Economics

- [ ] Deposit constants discourage storage spam.
- [ ] Contract fees are aligned with normal transaction fees.
- [ ] Uploading large code and creating many storage items are both economically
      bounded.
- [ ] The chain has a plan for monitoring contract-related state growth.

## Developer experience

- [ ] A learner can build the node from a clean checkout.
- [ ] A learner can compile an ink! starter contract.
- [ ] A learner can upload, instantiate, and call the contract using documented
      steps.
- [ ] Common errors include troubleshooting guidance.
- [ ] References point to maintained pallet-contracts, ink!, and tooling
      documentation.

## Production readiness

- [ ] Benchmarks are run or scheduled before production release.
- [ ] Runtime constants are reviewed against the production token economics.
- [ ] The team has documented how future Polkadot SDK upgrades affect contracts.
- [ ] Contract developers know which tooling and ink! versions are supported.
- [ ] The release plan includes a rollback or mitigation path for misconfigured
      contracts settings.
