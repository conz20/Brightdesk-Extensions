# Extension boundaries and local processing review

**Reviewed source:** `storytold/artcraft`, tag `artcraft-v0.41.1`, commit `07ebde1454d4bc99f0d9add90618fb4d871f6b1d`.

## Brightdesk extension contract remains authoritative

Brightdesk-Extensions currently owns a versioned manifest schema and static package validator. It does not yet provide an extension runtime, loader, marketplace or package-distribution service. The ArtCraft review does not change that status and does not authorise a plugin runtime.

## Source compatibility

The reviewed ArtCraft source is tightly coupled to its native desktop application, frontend component framework and hosted provider APIs. Its provider clients, account/session integration, remote media operations and job submission endpoints are not valid extension capabilities for Brightdesk.

No ArtCraft extension package, plugin manifest, marketplace code or customer extension runtime was transferred as part of this review. The reusable command-history idea is separate and remains in Common-Libs PR #24 for code review.

## Manifest and package safeguards

Keep the existing Brightdesk rules:
- allow only explicit, justified permissions;
- reject package path traversal, symlink escapes and non-regular entrypoints;
- reject native or binary entrypoints unless a future platform-specific security decision explicitly allows them;
- keep extension examples static and non-executable until a reviewed runtime exists;
- validate publisher and compatibility metadata without requiring a customer account;
- keep local packages usable offline and do not fetch code or assets from a third-party runtime host.

## Prohibited integrations

Do not make ArtCraft provider IDs, API keys, remote job endpoints, customer sessions, cookies, CDN paths or hosted storage part of Brightdesk extension manifests. An extension must never be able to bypass the product's local file permissions or send customer documents, notes, spreadsheet cells, form responses or audio to a remote service.

## Status

No ArtCraft extension code or runtime dependency has been imported. Any future extension feature must be proposed against the current Brightdesk manifest schema and pass its security regression suite before a runtime can be considered.