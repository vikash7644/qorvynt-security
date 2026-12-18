# QORVYNT Threat Model

**Status:** Initial model; requires validation against the current implementation.

## Security objectives

1. Untrusted source and bytecode must not cause memory unsafety, arbitrary host access, or uncontrolled resource consumption.
2. Runtime limits and authorization checks must be enforced server-side.
3. Cloud requests must be bounded, validated, isolated, and observable.
4. Releases must be traceable to reviewed source and have verifiable integrity.
5. Security errors must not disclose secrets or sensitive environment data.

## Assets

- Source code and compiler correctness
- QVM memory, execution state, and host capabilities
- Bytecode files and verifier assumptions
- Smart-contract state, balances, and privileged operations
- Cloud service credentials, configuration, and user-submitted source
- Release artifacts, signing keys, and CI permissions

## Trust boundaries

- User source → lexer/parser/compiler
- Serialized bytecode → decoder/verifier → VM
- Cloud client → API worker → compiler service binding
- Contract caller → authorization checks → state transition
- GitHub pull request → CI workflow → release artifact

## Threats to test

| Area | Threat | Required control / test |
|---|---|---|
| Parser | Crafted nesting, malformed strings, parser hangs | Fuzzing, nesting limits, regression tests |
| Bytecode | Truncated or malicious encodings, verifier bypass | Strict decoding, bounds checks, verifier fuzzing |
| VM | Excessive allocation, arithmetic edge cases, runaway execution | Resource budgets, checked/saturating operations where appropriate, adversarial tests |
| Contracts | Unauthorized state changes, replay, invalid rollback | Explicit authorization, invariant/property tests, transaction tests |
| Cloud API | Oversized input, request floods, compiler hangs | Body limits, timeouts, rate limits, isolation |
| CI/release | Untrusted PR code accessing secrets, artifact substitution | Least privilege, no secrets for fork PRs, SHA-256 digests, signed provenance |

## Assumptions and exclusions

This document is not proof that the listed controls exist. Each control must be mapped to code and tested. The model does not yet include a complete deployment architecture, attacker capability analysis, or formal risk ratings.
