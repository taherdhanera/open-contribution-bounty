# Review Checklist

Use this checklist before publishing a Moonbeam architecture lesson.

## Accuracy

- [ ] The lesson describes Moonbeam as a Substrate parachain, not a standalone
  Ethereum clone.
- [ ] The lesson separates Ethereum JSON-RPC workflows from Substrate API
  workflows.
- [ ] The lesson explains that EVM execution is part of the runtime state
  transition.
- [ ] The lesson covers unified H160 accounts and ECDSA keys.
- [ ] The lesson distinguishes Ethereum gas from Substrate weight.
- [ ] The lesson explains precompiles as native runtime code exposed through EVM
  addresses.
- [ ] The lesson includes XCM and remote EVM call caveats.

## Completeness

- [ ] Parachain, runtime, Ethereum compatibility, API, and interoperability
  layers are all covered.
- [ ] Learners can identify the main runtime areas to inspect in code.
- [ ] Common mistakes are listed.
- [ ] Suggested exercises are concrete and testable.
- [ ] Review questions check conceptual understanding.
- [ ] References point to maintained Moonbeam documentation.

## Safety

- [ ] The lesson does not imply that all Substrate pallets are automatically
  callable from Solidity.
- [ ] The lesson does not imply that XCM can directly execute arbitrary EVM calls
  without specialized handling.
- [ ] The lesson calls out precompile access checks.
- [ ] The lesson warns that runtime upgrades can affect EVM behavior.
- [ ] The lesson avoids recommending production RPC exposure without operator
  review.

## Formatting

- [ ] Markdown headings are ordered and descriptive.
- [ ] Lines are wrapped for readability.
- [ ] Links resolve successfully.
- [ ] The module can stand alone without external private context.
