# Security Policy

## Supported Versions

Security fixes are normally considered for the latest maintained version.
Refer to the repository's releases and documentation for version-specific
support information.

## Reporting a Vulnerability

Report suspected vulnerabilities privately through the repository's
Security tab, if private vulnerability reporting is enabled, or using
a verified private maintainer contact channel.

Do not disclose sensitive findings in public issues, commits, discussions,
or pull requests.

Include the affected version, component or commit; a description and
potential impact; reproduction details from an authorized environment;
and suggested mitigation, if available.

## Responsible Disclosure

Allow maintainers reasonable time to investigate and address the issue.
Do not access, modify, copy, or disclose other people's data. Avoid
disrupting live services or testing systems without authorization.

## Sensitive Data and Secret Protection

- Never expose or commit real passwords, API keys, authentication tokens,
  private keys, recovery codes, connection strings, session identifiers,
  credentials, personal information, or other confidential data.
- Keep sensitive information out of source code, Git history, logs,
  screenshots, test fixtures, build artifacts, public issues, pull requests,
  and documentation.
- Store secrets through appropriate environment variables or secret managers.
  Keep local secret configuration out of version control.
- In examples, use explicit dummy placeholders such as
  `YOUR_API_KEY_HERE` or `EXPIRED_TEST_TOKEN`. Do not use real credentials,
  including expired or revoked ones.
- Check staged changes and generated artifacts for accidental secret exposure
  before publishing.
- If exposure is discovered, report it privately, revoke or rotate affected
  credentials promptly, and coordinate remediation with the maintainer.
  Deleting the visible file alone does not remove a secret from Git history.

## Security Requirements

- Apply least-privilege access and secure configuration defaults.
- Validate inputs and protect sensitive data appropriately.
- Preserve existing safeguards and avoid insecure defaults.
- Review dependencies and monitor known security advisories.
- Test security fixes and relevant functionality before merging.

## Secure Architecture and Code Quality

- Maintain clear trust boundaries, separation of responsibilities, and secure defaults.
- Validate input and authorization at the appropriate boundary; fail safely when operations cannot be verified.
- Review architectural changes for security, privacy, compatibility, and unintended data exposure.
- Preserve existing protections and document relevant security assumptions and limitations.

## Dependency and Vulnerability Management

Review automated dependency alerts and update proposals. Verify affected
versions, compatibility, and test results before approving security fixes.
Do not ignore failed checks or merge unverified changes merely to close an alert.

## CI/CD and Release Security

- Grant automation only the permissions required for its specific job.
- Never expose deployment credentials, signing keys, or secrets to untrusted pull-request jobs.
- Use approved runners, reviewed dependencies, pinned workflow actions, and isolated build environments.
- Scan source, dependencies, and release artifacts for vulnerabilities and unintended secret exposure.
- Keep release and deployment jobs behind successful required checks and maintainer approval.
- Verify artifact integrity using checksums, and signing or provenance when available.
- Preserve release records and a rollback path. Do not publish unverified binaries or reuse compromised credentials.
- Investigate failed or skipped security checks; never silence findings merely to make a pipeline pass.

## Deployment Environment Security

- Separate development, preview/staging, and production credentials, access controls, and data.
- Restrict preview access when it contains nonpublic features or data; avoid using production secrets in preview.
- Require reviewed, verified changes before production promotion. Apply secure transport and appropriate access controls.
- Monitor relevant security and health signals, redact sensitive logs, and retain an authorized rollback procedure.
- Do not bypass deployment protections, expose internal services, or modify production without authorization.

## Data Safety and Recovery

- Use approved test data or synthetic fixtures for security testing.
- Protect backups, restrict access, and verify recovery procedures.
- Before migrations or potentially destructive operations, assess impact,
  confirm authorization, and prepare a recovery or rollback plan.
- Do not deploy unreviewed changes involving user data, storage, or access controls.

## Security Maintenance and Triage

- Keep vulnerability reports complete, actionable, private, and free of unnecessary sensitive data.
- Prioritize verified impact and affected versions; coordinate fixes and document remediation.
- Recheck dependency alerts and security controls regularly. Keep security updates reviewable and validated.
- Maintain accurate security and release records without exposing secrets or private reports.

## Security Testing

Perform security testing only in authorized, isolated environments.
Document verified findings, mitigations, test coverage, and known limitations.
A passing scan does not guarantee the absence of vulnerabilities.

Thank you for reporting security concerns responsibly.
