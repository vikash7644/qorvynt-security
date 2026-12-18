# Security Policy

## Supported project

This repository documents security review for QORVYNT. The supported source project is https://github.com/vikash7644/zenvora-lang.

## Reporting a vulnerability

Do not publish exploit details, secrets, personal data, or weaponized proof-of-concept code in a public issue.

Use GitHub's **Report a vulnerability** feature on the affected repository when available. If private vulnerability reporting is unavailable, contact the maintainers through a verified contact method listed on the official project profile. Do not send credentials, API keys, private keys, or production data.

Include:
- Affected repository, commit, version, and component
- Impact and security boundary affected
- Reproduction steps with a minimal, non-destructive example
- Expected versus actual behavior
- Suggested mitigation, if known

## Handling

Maintainers should acknowledge reports, assess severity and reproducibility, coordinate a fix, and agree on a disclosure timeline with the reporter. Do not claim a vulnerability is fixed until the fix has been tested against the reproduction.

## Scope

In-scope areas include compiler parsing, QVM runtime, bytecode handling, cloud API, smart-contract execution, dependencies, CI, and release integrity.

Out of scope: social engineering, denial-of-service against third-party infrastructure, physical attacks, and findings in unrelated services.
