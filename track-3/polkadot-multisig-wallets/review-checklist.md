# Review Checklist

Use this checklist before publishing the Polkadot multisig wallet guide.

## Accuracy

- [ ] The guide defines signatories and threshold correctly.
- [ ] The guide explains that the multisig address is deterministic.
- [ ] The guide warns that low-level `other_signatories` order matters.
- [ ] The guide distinguishes `asMulti`, `approveAsMulti`, and
  `cancelAsMulti`.
- [ ] The guide explains why the first signer reserves a deposit.
- [ ] The guide states that deposits are released after execution or
  cancellation.
- [ ] The guide tells signers to decode full call data before approval.
- [ ] The guide recommends testing on Westend before mainnet use.

## Completeness

- [ ] The guide covers signer selection and threshold patterns.
- [ ] The guide includes a practical 2 of 3 transfer flow.
- [ ] The guide includes operational security practices.
- [ ] The guide includes common mistakes and mitigations.
- [ ] The guide includes developer notes for multisig tooling.
- [ ] The guide includes maintained Polkadot or Polkadot-JS references.

## Safety

- [ ] The guide does not encourage storing all signer keys together.
- [ ] The guide warns against blindly approving hashes.
- [ ] The guide warns about wrong-network approvals.
- [ ] The guide warns about abandoned pending calls.
- [ ] The guide avoids giving financial advice.

## Formatting

- [ ] Markdown headings are ordered.
- [ ] Tables render correctly.
- [ ] Code blocks have language markers where useful.
- [ ] Links resolve successfully.
- [ ] The guide can stand alone without private context.
