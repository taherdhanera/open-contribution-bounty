# Review Checklist

Use this checklist to review the custom pallets guide before publishing it as
OpenGuild learning material.

## Source accuracy

- The guide explains pallets as FRAME runtime modules.
- The guide covers `Config`, storage, events, errors, calls, hooks, genesis,
  weights, benchmarks, tests, and migrations.
- The guide recommends workspace dependency inheritance to keep SDK versions
  aligned.
- The guide warns that runtime storage and dispatchable work must be bounded.
- The guide explains why pallet indices must be unique and stable.
- The guide links to current Polkadot Developer Docs and SDK examples.

## Practical usefulness

- The guide provides a complete development order from design to runtime
  integration.
- The guide includes a realistic membership registry example.
- The guide includes storage, event, error, dispatchable, genesis, runtime
  integration, and test code shapes.
- The guide includes production best practices for weights, migrations, and
  pallet-to-pallet traits.
- The guide calls out common mistakes that new pallet authors make.

## Security and correctness

- The guide recommends bounded user input.
- The guide encourages explicit origins instead of unnecessary root access.
- The guide puts validation before storage mutation.
- The guide tells readers to test failure paths.
- The guide warns against unbounded map iteration in dispatchables.
- The guide recommends migration planning for storage layout changes.

## Editorial quality

- The article is readable for a developer new to FRAME pallet development.
- Headings progress from concept to implementation to production hardening.
- Code examples are clearly framed as version-sensitive shapes.
- Markdown renders cleanly on GitHub.
- Reference links resolve successfully.
