# Security policy

Report vulnerabilities privately through GitHub. Keep vulnerability details out of public issues and pull requests. If the form is unavailable, contact the maintainer and ask for a private channel before sharing details. Reports are eligible for credit. Threadline has no paid bug bounty. [Report a vulnerability](https://github.com/saood-ali/Threadline-RealTime-Collab/security/advisories/new) · [Maintainer profile](https://github.com/saood-ali)

## What to include

- The affected service or feature and the commit you tested (`git rev-parse HEAD`).
- Steps to reproduce on your own local or self-hosted instance.
- What data or permissions are affected and what you expected to happen.
- Relevant logs or screenshots with tokens, credentials, and personal data removed.

## What happens next

| Step | Target |
| --- | --- |
| Acknowledge your report | Within 72 hours |
| Share an initial assessment | Within 7 days |
| Ship a fix or explain the decision | Within 90 days of assessment |
| Publish an advisory and credit you if you agree | After the fix ships |

The maintainer will share an update if a target slips. Give the maintainer time to ship a fix before sharing details publicly. If you have a disclosure date in mind, include it in the report.

## Scope and supported versions

Fixes go to the latest commit on `main`. Older commits and forks are unsupported.

- **In scope.** Bugs in the web app, API, realtime service, or shipped container defaults that expose secrets or data, bypass authentication or permissions, accept forged room tickets or events, or allow injection or unsafe server requests.
- **Out of scope.** High-volume denial of service, load testing hosted services, social engineering, unconfirmed scanner findings, hardening suggestions without demonstrated impact, and operator misconfiguration. Findings that require an already compromised account or host qualify only if they cross a permission boundary.

## Safe harbor

Good-faith research that follows this policy is authorized, and the project will not pursue legal action for it. Test only on your own local or self-hosted instance. Stop once you have shown the issue, leave other people's data untouched, avoid disruption, and report privately. Ask through the private channel if you are unsure whether a test is in scope.

For how credentials, access checks, and room tickets work, see the [security model](docs/security.md).
