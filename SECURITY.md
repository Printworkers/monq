# Security Policy

This repository is monq, the MongoDB-backed job queue for Node.js (`Printworkers/monq`).

## Supported versions

Only the current default branch, `master`, is supported. The published package version in `package.json` is `0.3.7`. Older commits, forks, local builds, and unofficial npm copies are not supported.

## Reporting a vulnerability

Do not open a public GitHub issue, pull request, or discussion for a security problem.

Report it privately through GitHub:

1. Open https://github.com/Printworkers/monq/security
2. Choose **Report a vulnerability**
3. Include the affected version or commit, steps to reproduce, and the impact

If GitHub private reporting is unavailable, contact the repository administrators through the Printworkers organization and ask for a private reporting channel. Do not include exploit details in a public message.

## What to include

- A short description of the issue
- The affected function, file, or package version
- Steps to reproduce
- Whether the issue affects job enqueueing, workers, queue storage, or a consuming application
- Any proof of concept that stays within systems you are authorized to test

Do not include real MongoDB credentials, connection strings, or production job data.

## What to expect

- We will acknowledge a complete report as soon as we can
- We will investigate and say whether we consider it a vulnerability
- We will keep the report private until a fix is available, unless disclosure is required
- Please give us a reasonable chance to fix the issue before any public disclosure

## Out of scope

- Reports that require access you do not have
- Denial-of-service tests against production
- Social engineering of Semper LLC staff or customers
- Issues caused only by an unauthenticated or publicly exposed MongoDB deployment
- Findings that exist only in a local or test MongoDB instance, unless the same issue is present when monq is used as documented
