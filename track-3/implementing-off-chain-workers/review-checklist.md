# Review Checklist

Use this checklist to review the off-chain workers guide before publishing it
as OpenGuild learning material.

## Source accuracy

- The guide explains that off-chain workers are node-local and nondeterministic.
- The guide states that workers cannot directly mutate consensus state.
- The guide explains that state changes must happen through submitted
  extrinsics.
- The guide distinguishes signed, unsigned, and unsigned-with-signed-payload
  transaction patterns.
- The guide warns that unsigned calls must be validated because anyone can
  submit them.
- The guide covers off-chain storage as node-local, non-consensus storage.
- The guide points readers to Polkadot SDK and protocol references.

## Practical usefulness

- The guide explains when to use an off-chain worker instead of an external
  service.
- The guide includes a minimal FRAME hook example.
- The guide includes cadence control for avoiding every-block work.
- The guide includes HTTP request, signed transaction, and unsigned validation
  code shapes.
- The guide gives an implementation order that puts validation before network
  logic.
- The guide includes testing guidance for pallet logic and off-chain behavior.

## Security and operations

- The guide includes duplicate prevention and replay-resistance guidance.
- The guide recommends bounded parsing and request deadlines.
- The guide explains that runtimes must verify off-chain data before accepting
  it.
- The guide covers missing local keys, HTTP failure, malformed responses, and
  transaction rejection.
- The guide warns that the chain must remain safe when no worker runs.

## Editorial quality

- Headings progress from concepts to implementation to testing.
- Code examples are marked as version-sensitive shapes, not guaranteed
  copy-paste snippets.
- Markdown renders cleanly on GitHub.
- Reference links resolve successfully.
