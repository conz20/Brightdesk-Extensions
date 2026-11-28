# Brightdesk Security Policy

**Repository:** Brightdesk-Extensions  
**Owner model:** Owner-controlled; repository access requires explicit approval for this repository and task.

## Supported versions

The Brightdesk 0.1.0 release is in preparation. Security fixes are assessed against the default `main` branch and the exact affected commit. Any extension interface or package release must identify its source revision and compatibility version.

## Reporting a vulnerability

Do not publish vulnerability details, exploit steps, credentials, private data or unreleased security information in public issues, pull requests, discussions or commits.

- **Public repositories:** Use GitHub's **Security → Report a vulnerability** option only when it is visible and enabled. A `SECURITY.md` file alone does not enable private vulnerability reporting.
- **If private reporting is unavailable:** Request a private reporting route without technical details, exploit code, secrets or sensitive material.
- **Private repositories:** Use an owner-approved private channel. Do not copy private source or package contents to an unapproved external service.

No bug bounty or fixed response-time commitment is offered. Use synthetic examples and never attach personal information, tokens, signing keys or recovery codes.

## Scope and extension safety

This policy covers extension APIs, plugin manifests, permissions, event hooks, import/export formats, dependencies, examples, test fixtures and distributable packages.

- Treat extension-provided metadata, files and input as untrusted.
- Apply least privilege and explicit capability checks; do not expose unrestricted filesystem, process or network access by default.
- Validate paths, archive contents, payload sizes, encodings and serialized data.
- Do not introduce remote code execution, telemetry, cloud sync or customer-content uploads into customer-facing products.
- Keep extension permissions visible and understandable to the user where an extension can access local data or system resources.

## Response and handling

- Treat reports as confidential and share details only with people explicitly approved by the project owner.
- Preserve the minimum non-sensitive evidence needed to reproduce the issue.
- Revoke or rotate exposed credentials; removing them from a later commit is not sufficient.
- Record the affected API/capability, input boundary, fix commit and verification.
- Coordinate public disclosure only after the issue and fix have been assessed.

## Repository access

A report, issue, pull request, fork or contribution does not grant repository access. CODEOWNERS requests review but does not enforce it unless a matching branch rule requires code-owner approval.

## Release security

Extensions must be traceable to a reviewed source revision and dependency set. Preserve third-party notices and keep signing credentials outside Git. Do not claim a package has been security-reviewed until its permission surface and bundled dependencies have been checked.
