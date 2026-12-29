# Contributing

Thank you for your interest in contributing to this project.

## Contribution Workflow

1. Fork the repository to your own GitHub account.
2. Synchronize your fork's `main` branch with the original repository's `main` branch.
3. Create a separate working branch from your fork's `main` branch.
4. Implement and test your changes in the working branch.
5. Commit and push the working branch to your fork.
6. Review and merge the tested changes into your fork's `main` branch.
7. Open a pull request from your fork's `main` branch to the original repository's `main` branch.
8. Address review feedback and wait for maintainer approval.

Do not push directly to the original repository.

## Development Guidelines

- Follow the existing architecture, coding style, and project structure.
- Keep changes focused, readable, and maintainable.
- Preserve existing functionality and security controls.
- Discuss significant changes with the maintainer before implementation.
- Avoid unnecessary dependencies, generated files, and duplicate documentation.

## Architecture and Code Quality

- Preserve the project's established architecture, module boundaries, naming conventions, and existing behavior.
- Prefer modular, reusable, testable code with clear responsibilities and readable interfaces.
- Keep public interfaces and data formats backward-compatible unless a breaking change is reviewed and approved.
- Refactor only where it improves the requested change; avoid unrelated rewrites and duplicate implementations.
- Handle errors explicitly and consider performance, reliability, accessibility, and maintainability as applicable.
- Update relevant tests and explain architectural decisions, trade-offs, and any new dependencies.

## Dependency and Licensing Guidelines

- Use only necessary, documented dependencies and review their security and compatibility.
- Follow the project's existing license and respect third-party code, media, fonts, data, and asset licensing requirements.
- Include required notices and attribution. Do not introduce incompatible or unauthorized material.
- Consider supported platforms and versions; clearly document compatibility changes.

## Data Safety and Migrations

- Follow the existing storage and migration conventions.
- Test schema or data changes against disposable fixtures or approved test data.
- Prepare and verify a backup and rollback or recovery plan before destructive or irreversible changes.
- Do not delete, overwrite, or migrate existing user data without authorization.

## Contributor Conduct

Communicate respectfully, provide constructive feedback, and respect
maintainer decisions. Keep discussions focused on the project.

## Documentation and Assets

Do not modify, rename, move, replace, or delete existing documentation,
PDFs, screenshots, images, or documentation folders without the
maintainer's explicit permission. Preserve existing links and references.

## Security and Quality Checks

- Run relevant builds, lint checks, security scans, dependency vulnerability checks, and functional tests.
- Never commit credentials, private keys, API tokens, passwords, or private user data.
- Use clearly nonfunctional dummy values for examples; never include real credentials, even if expired.
- Report suspected vulnerabilities privately as described in [SECURITY.md](SECURITY.md).
- Document failed or skipped tests and known limitations honestly.
- Do not bypass security controls or CI checks.

## Build, CI/CD and Release Guidelines

- Follow the existing build tools, dependency locks, and CI/CD workflows.
- Build from a clean checkout of the intended commit in an isolated environment.
- Keep workflows readable, scoped, and version-controlled; pin third-party actions or dependencies to reviewed versions.
- Run applicable unit, integration, functional, security, and platform checks before publishing a build.
- Do not disable tests, bypass branch protections, or mark skipped checks as passed.
- Keep credentials and private data out of workflow inputs, logs, caches, and artifacts.
- Gate deployments, tags, and releases on successful required checks and maintainer approval.
- Use consistent versioning and artifact names; include release notes, verified hashes, and known limitations.
- Publish only artifacts built from the tested commit. Verify the uploaded assets and preserve a rollback path.
- Mark incomplete or unverified builds as drafts or prereleases rather than production-ready releases.

## Preview and Production Deployment

- Keep development, preview/staging, and production environments separate.
- Deploy to preview first; verify the actual build, core user flows, responsiveness, configuration, and security checks.
- Use synthetic or approved test data in preview. Never expose production credentials or private user data there.
- Promote only the reviewed, tested commit or artifact to production after maintainer approval.
- Verify deployment health, monitoring, and rollback procedures; document changes, incidents, and limitations.
- Do not change production domains, environment settings, or deployment targets without authorization.

## Issue Guidelines

Before opening an issue, check whether it already exists. Use a meaningful
title and a clear, complete description.

### Bug Report

- **Summary:** Describe the problem and its impact.
- **Environment:** Include relevant platform, version, commit, and configuration.
- **Steps to reproduce:** Provide a minimal, repeatable example.
- **Expected behavior:** Explain what should happen.
- **Actual behavior:** Explain what happened and provide sanitized logs or attachments if helpful.
- **Additional context:** Mention related issues, workarounds, or possible causes.

### Feature Request

- **Problem:** Explain the need or limitation.
- **Proposed change:** Describe the desired behavior and benefit.
- **Impact:** Note affected components, compatibility, and alternatives considered.

Report security vulnerabilities privately rather than in public issues.

## Pull Request Guidelines

Use small, focused commits and avoid unrelated modifications. Every pull
request should include a descriptive title and the following information.

- **Summary:** What changed and why.
- **Related issues:** Link relevant issue numbers, if applicable.
- **Implementation:** Describe affected components and significant design decisions.
- **Verification:** List tests, builds, security checks, and their actual results.
- **Compatibility and risks:** Describe breaking changes, migrations, and known limitations.
- **Evidence:** Include sanitized screenshots, logs, or demonstrations when useful.
- **Documentation:** Describe any approved documentation changes or new material.

### Before Requesting Review

- [ ] Changes are focused and follow the established architecture.
- [ ] Existing documentation and assets are preserved.
- [ ] Relevant tests, builds, and security checks have been performed.
- [ ] Failed or skipped checks and limitations are accurately disclosed.
- [ ] No secrets, private data, or unnecessary generated files are included.
- [ ] The branch is synchronized and ready for review.

All applicable checks and maintainer reviews must be satisfied before merging.

## Maintenance and Branch Hygiene

- Review existing issues and pull requests before creating duplicates.
- Keep changes, dependencies, compatibility notes, and changelogs up to date.
- Avoid introducing dead code; remove obsolete code only within an approved scope.
- Document significant changes and follow established support and deprecation practices.
- Preserve the default branch. After a pull request is safely merged, clean up
  its working branch only after verifying no unmerged changes or open pull requests depend on it.
- Do not merge changes solely to clear a queue, close an alert, or delete a branch.

Thank you for contributing.
