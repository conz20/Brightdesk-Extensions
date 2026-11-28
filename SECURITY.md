# Bright Desk Security Policy

## Reporting a vulnerability

- **Public repositories:** Use the repository's **Security → Report a vulnerability** option only when GitHub private vulnerability reporting is enabled.
- If that private reporting option is unavailable, do not publish exploit details in a public issue, pull request, discussion, or commit. Request a private reporting route without including technical details.
- **Private repositories:** Keep reports within the repository's existing owner-approved private channel. Do not copy source code, credentials, customer content, or private build output to an external service.
- Use a minimal synthetic example. Never attach real customer files, personal information, authentication tokens, passwords, signing keys, recovery codes, private logs, recordings, transcripts, or other sensitive data.

## Scope

This policy covers source code, dependencies, build and release workflows, installers, update/download paths, local data handling, and repository configuration.

Bright Desk software is intended to remain local-first. Security changes must not silently introduce telemetry, advertising, cloud synchronisation, remote AI processing, or customer-content uploads.

## Response and handling

- Treat reports as confidential and share details only with people explicitly approved by Bright Desk.
- Preserve the minimum non-sensitive evidence needed to investigate and reproduce the issue.
- Revoke or rotate any credential that may have been exposed.
- Record the affected component, fix, and verification without retaining unnecessary sensitive material.
- Do not claim that a vulnerability-reporting feature is enabled unless its GitHub setting has been checked.

## Repository access

A report, issue, pull request, fork, or contribution does not grant repository access. Collaboration permissions remain repository-specific and require explicit Bright Desk owner approval.


## Extension permission contract and release controls

## Permission contract

A manifest must request each permission explicitly and provide a reason for that request. The current allowlist is deliberately narrow: workspace read/write, document read/write, clipboard read/write and local notifications. No network permission is available to extensions; customer network access remains restricted to official Brightdesk product updates and approved language resources. Unrecognised permissions are rejected. Empty permission arrays are valid and grant no access.

Permission names are declarations, not enforcement. No extension is loaded, executed or granted these capabilities by this repository. A future host runtime must implement user consent, capability enforcement, isolation, resource limits, lifecycle handling and revocation before any extension code can run.

## Security and release gates

- No broad filesystem, shell, process, native-module or unrestricted system access is accepted by this manifest contract.
- No untrusted native code is loaded in-process.
- Publisher URL and name are declarative metadata only; they do not establish identity or trust.
- Signature/provenance verification, package isolation, host compatibility enforcement and a runtime permission broker remain unimplemented.
- The example is test data, not an approved distributable extension.
- Do not publish or integrate extensions until manifest validation, package-integrity review, signature verification, runtime isolation and end-to-end permission-denial tests are complete.
