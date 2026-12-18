# QORVYNT Security

Security documentation and review workspace for the QORVYNT programming language and its ecosystem.

> **Status:** This repository is a security-review workspace. It is not evidence of an independent audit, certification, or a production security guarantee.

## Scope

The review is intended to cover:

- Source lexer, parser, and compiler front end
- QVM execution, memory/resource limits, and error handling
- Bytecode v2 decoding, verification, serialization, and compatibility
- Smart-contract execution, authorization, state changes, and rollback
- Cloud API input validation, isolation, rate limiting, secrets, and abuse controls
- Dependencies, build workflows, release artifacts, and supply-chain integrity

## Git object format and file checksums

This repository uses Git's SHA-256 object format. This is separate from the SHA-256 checksums generated for files and release artifacts. Some Git clients and GitHub Actions checkout versions still assume SHA-1 object IDs; the integrity workflow therefore uses Git's explicit `--object-format=sha256` clone mode instead of `actions/checkout`.

## Hash policy

Use **SHA-256** for file-integrity checksums and release artifact digests. Do not use SHA-1 for new integrity workflows. A checksum alone does not prove who produced an artifact; releases should also be authenticated with a trusted signing mechanism.

Do not store passwords as plain SHA-256 hashes. Password storage requires a password-hashing scheme such as Argon2id.

## Repository map

- [THREAT_MODEL.md](THREAT_MODEL.md) — assets, trust boundaries, and threats
- [AUDIT_REPORT.md](AUDIT_REPORT.md) — findings and current audit status
- [SECURITY.md](SECURITY.md) — reporting security vulnerabilities
- [VULNERABILITY_DISCLOSURE.md](VULNERABILITY_DISCLOSURE.md) — coordinated disclosure process
- [.github/workflows/sha256-integrity.yml](.github/workflows/sha256-integrity.yml) — SHA-256 integrity manifest workflow

## Related project

Main source repository: https://github.com/vikash7644/zenvora-lang

## Audit status

No independent third-party security audit is claimed by this repository. Findings must be reproduced, tracked, fixed, and retested before being marked resolved. Automated CI, fuzzing, and static analysis are useful controls but are not substitutes for a security audit.
