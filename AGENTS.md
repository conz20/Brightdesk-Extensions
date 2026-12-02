# Brightdesk Extensions contributor instructions

## Repository identity and portfolio scope

Permission-first extension manifest contracts and static validation for future Brightdesk integrations. This repository is engineering infrastructure, not a customer product.

The Brightdesk customer portfolio contains exactly these ten products: Pages, Sheets, Decks, Notes, Database, Forms, Lists, Planner, To Do and Workspace. Brightdesk Office Suite is their shared desktop experience, not an additional product. Do not create new customer products or add Outlook, OneDrive, Teams or other unapproved products. Brightdesk-AI is separate private engineering tooling.

The shared written policy is under review in [Brightdesk Office Suite PR #77](https://github.com/conz20/Brightdesk-suite/pull/77). Keep these repository instructions aligned with that portfolio standard as it is reviewed and adopted.

## Approved toolchains and compatibility

The current Brightdesk-wide stable baselines, checked against official upstream release information on 2 December 2026, are:

- Node.js **26.14.0 LTS**
- Rust **1.100.1 stable**
- Electron **45.5.0 stable**
- electron-builder **26.18.1**

Use only the tools this repository actually needs. Brightdesk Extensions currently uses Node.js for development, validation, tests and CI; it does not currently use Rust, Electron or electron-builder. Do not add those tools merely to match another repository.

Before a future version update, check the official upstream release channel and security advisories. Use the latest compatible stable release, not Alpha, Beta, Release Candidate, Nightly or other prerelease builds. Update applicable manifests, lockfiles, runtime selector files, build scripts, tests, CI workflows and documentation together. Do not mix incompatible major-version APIs or use an older runtime to force a test to pass.

Do not copy older-version code, examples or API instructions into a current implementation unchanged. Check the versions they target and port useful work to the approved APIs. Where a compatibility issue is found, isolate the incompatible component, document the evidence and continue unrelated safe updates. Do not silently downgrade other components.

## Customer and service boundaries

Brightdesk is free forever. Do not introduce subscriptions, trials, paid tiers, billing, customer accounts, sign-in, passwords, profiles, activation codes, serial numbers or licence servers.

Do not add telemetry, analytics, advertising, crash reporting, customer-content uploads, cloud storage, cloud synchronisation, hosted collaboration or remote processing of customer documents or text. Internet access in customer product runtimes is limited to official Brightdesk product updates and Brightdesk-controlled language-resource discovery, download and update. Do not add third-party runtime dictionary downloads.

## Brand and third-party boundaries

Use original Brightdesk names, code, interface design, icons, SVGs, fonts and artwork. Microsoft is the primary product and workflow inspiration, not a source of copied code, logos, assets or distinctive trade dress. Adobe may be used only as a capability/workflow reference. Never install, bundle, depend on, integrate with or require an Adobe application or Adobe service. Do not imply Microsoft or Adobe affiliation.

## Development and verification

- Work on dedicated feature branches and use pull requests; do not commit routine changes directly to `main`.
- Read the README and relevant documentation before changing implementation or workflow behaviour.
- Add or update regression tests for behaviour changes where practical. Run focused checks and the full relevant test suite on the exact approved toolchain.
- Do not weaken tests, security checks, licence checks or accessibility checks to make a workflow pass.
- Keep implementation, tests, CI and documentation aligned. Update this repository's README when its implementation, status, commands, interfaces or verification claims change.
- Do not claim a check, build, integration, consumer adoption or platform is verified without exact evidence from the relevant commit and environment.
- Protect credentials, tokens, personal information and private reports from source files, logs and release artifacts.
- Do not publish releases, deploy production, change repository visibility or permissions, or enable paid services without explicit owner approval.

## Extension safety

The current boundary is a manifest schema and static validator only. Do not add an extension runtime, loader, marketplace, package-distribution service or execution of example entrypoints without explicit owner approval and a separate security review.

Keep permissions explicit, narrow and justified. Preserve safe package-contained paths, symlink protections, native/binary entrypoint rejection, local licence text checks and regression coverage. Treat all extension manifests and package contents as untrusted input. A valid manifest does not mean an extension has been approved for execution or distribution.
