# Review Checklist

Use this checklist before publishing the ink! and Solidity comparison.

## Accuracy

- [ ] The guide describes Solidity as targeting the EVM.
- [ ] The guide describes ink! as Rust-based and compiled to Wasm.
- [ ] The guide explains that ink! requires a Substrate chain with
  `pallet-contracts`.
- [ ] The guide does not claim that one language is universally better.
- [ ] The guide separates language design from runtime architecture.
- [ ] The guide distinguishes EVM gas from Substrate weight and deposits.
- [ ] The guide explains that Rust safety does not remove economic risk.

## Completeness

- [ ] Runtime model is covered.
- [ ] Language design is covered.
- [ ] Storage model is covered.
- [ ] Constructors and callable methods are covered.
- [ ] Tooling and testing workflows are covered.
- [ ] Security considerations are covered.
- [ ] Interoperability and migration concerns are covered.
- [ ] Decision guidance is included.

## Safety

- [ ] The guide avoids financial advice.
- [ ] The guide does not recommend deploying unaudited contracts.
- [ ] The guide warns that target-chain behavior must be measured.
- [ ] The guide avoids overselling Wasm performance.
- [ ] The guide encourages plain-language behavior mapping before migration.

## Formatting

- [ ] Markdown headings are ordered.
- [ ] Tables render correctly.
- [ ] Lines are wrapped for readability.
- [ ] Links resolve successfully.
- [ ] The guide can stand alone without private context.
