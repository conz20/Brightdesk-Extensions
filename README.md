# Brightdesk Extensions

A controlled, permission-first extension contract for future Brightdesk integrations.

> **Status:** Initial manifest schema and static validator implemented. No extension runtime, loader, marketplace or package distribution is implemented. The example entrypoint is never executed.

## Implemented foundation

- `schemas/extension-manifest.schema.json` defines version 1 of the manifest contract.
- `scripts/verify-extension-manifest.mjs` checks required metadata, semantic version, HTTPS publisher URL, supported products, JavaScript-only entrypoints, explicit permission reasons, allowlisted permission IDs, local package metadata and safe package-contained paths.
- The validator rejects symlinked package roots and `extension.json` files, as well as symlinked entrypoint and package metadata files. Manifest reads use `O_NOFOLLOW` where supported and compare the opened file with the inspected file before parsing. It also rejects path traversal, non-regular files, Windows drive paths, and native or binary entrypoints.
- `test/extension-manifest.test.mjs` contains 25 regression tests covering valid manifests, malformed SemVer, schema-parity text lengths and path rules (including empty and dot path segments), unsupported permissions, missing reasons, duplicate permissions, unsupported products, unsafe and missing paths, native-code rejection, unexpected properties, symlink boundaries, manifest-path replacement races, whitespace-wrapped manifest tokens and the 64 KiB manifest-size limit.
- `examples/basic-extension/` contains a static example manifest, source stub and example package notice. The source stub is not loaded or executed.
- `.github/workflows/quality.yml` runs on Node.js 26.14.0 with pinned actions.

## Commands

~~~sh
npm ci --no-audit --no-fund
npm run check:node
npm run check
npm test
~~~

To verify the sample package from this repository root:

~~~sh
cd examples/basic-extension
node ../../scripts/verify-extension-manifest.mjs
~~~

## Current integration status

The repository provides manifest validation and a static example. No extension host runtime is implemented, and example extensions are not loaded or executed.

## Boundaries

Brightdesk products own their extension host integration and user experience. Brightdesk Extensions owns the shared manifest and compatibility contracts. AI-specific orchestration stays in Brightdesk-AI. The extension model must not introduce paid services, customer accounts or online dependencies into otherwise local product workflows.

The [Brightdesk developer ecosystem architecture](https://github.com/conz20/Brightdesk-suite/blob/main/docs/DEVELOPER_ECOSYSTEM_ARCHITECTURE.md) remains the source for repository ownership and dependency rules.


## Development runtime

Brightdesk Extensions uses Node.js **26.14.0 LTS** for the runtime checker, validation and GitHub-hosted quality checks. This is an internal development/build requirement only.

## Project #4 activity notifications

This repository's GitHub Actions workflow can send a minimal activity notification to the Brightdesk Project #4 monitor in `Brightdesk-Assets`. It covers approved repository activity events, including issues, pull requests, reviews, checks, releases and completed workflows. The sender runs on GitHub-hosted runners with read-only `GITHUB_TOKEN` permissions and uses the separate `BRIGHTDESK_PROJECT4_DISPATCH_TOKEN` secret only to notify `Brightdesk-Assets`. Payloads contain the approved repository name and activity category, not issue or pull-request text, commit messages, file paths, check output, artifacts or customer content.

This is maintainer-only automation, not a customer-facing feature or runtime dependency. Delivery remains inactive until the owner configures the dispatch secret and verifies an end-to-end event.
