# Brightdesk Extensions

> **Portfolio contract:** This repository follows the [Brightdesk Portfolio Charter](https://github.com/conz20/Brightdesk-suite/blob/main/docs/architecture/BRIGHTDESK_PORTFOLIO_CHARTER.md) alongside its repository-specific requirements.


A controlled, permission-first extension contract for future Brightdesk integrations.

> **Status:** Initial manifest schema and static validator implemented. No extension runtime, loader, marketplace or package distribution is implemented. The example entrypoint is never executed.

## Implemented foundation

- `schemas/extension-manifest.schema.json` defines version 1 of the manifest contract.
- `scripts/verify-extension-manifest.mjs` checks required metadata, semantic version, HTTPS publisher URL, supported products, JavaScript-only entrypoints, explicit permission reasons, allowlisted permission IDs, local package metadata and safe package-contained paths.
- The validator rejects symlinked package roots and `extension.json` files, as well as symlinked entrypoint and package metadata files. Manifest reads use `O_NOFOLLOW` where supported and compare the opened file with the inspected file before parsing, including escaped-equivalent keys such as `id` and `\\u0069d`. It also rejects path traversal, non-regular files, Windows drive paths, and native or binary entrypoints.
- `test/extension-manifest.test.mjs` contains 25 regression tests covering valid manifests, malformed SemVer, schema-parity text lengths and path rules (including empty and dot path segments), unsupported permissions, missing reasons, duplicate permissions, unsupported products, unsafe and missing paths, native-code rejection, unexpected properties, symlink boundaries, manifest-path replacement races, duplicate JSON keys at multiple nesting levels, escaped duplicate keys, whitespace-wrapped manifest tokens and the 64 KiB manifest-size limit.
- `examples/basic-extension/` contains a static example manifest, source stub and example package notice. The source stub is not loaded or executed.
- `.github/workflows/quality.yml` runs on Node.js 26.15.1 with pinned actions.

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

Brightdesk Extensions uses Node.js **26.15.1 LTS** for the runtime checker, validation and GitHub-hosted quality checks. This is an internal development/build requirement only.
