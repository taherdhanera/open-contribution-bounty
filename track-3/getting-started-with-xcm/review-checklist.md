# Review Checklist

Use this checklist to review the XCM testing guide before publishing it as
OpenGuild learning material.

## Source accuracy

- The guide explains XCM as a message format/language, not the transport layer.
- The guide distinguishes UMP, DMP, HRMP, and XCMP from XCM itself.
- The guide describes `xcm-simulator` as a mock-runtime testing tool.
- The guide describes `xcm-emulator` as a production-like runtime emulator.
- The guide warns that crate versions must match the Polkadot SDK release.
- The guide includes the limitations of emulator-style tests.
- The guide points readers to primary XCM and Polkadot references.

## Practical usefulness

- The guide explains when to use simulator, emulator, Chopsticks, and Zombienet.
- The guide gives a step-by-step testing workflow.
- The guide includes relay/parachain network declaration examples.
- The guide includes simulator and emulator code shapes.
- The guide covers DMP, UMP, and sibling parachain tests.
- The guide includes debugging advice for locations, fees, origins, and assets.

## Editorial quality

- The article is readable for a developer new to XCM testing.
- Headings progress from concepts to setup to debugging.
- Code examples are clearly marked as shapes that may need SDK-version updates.
- Markdown renders cleanly on GitHub.
- Reference links resolve successfully.
