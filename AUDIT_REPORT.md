# QORVYNT Security Audit Report

**Report status:** Preliminary repository-level review plan  
**Independent audit:** Not completed / not claimed  
**Assessment date:** 2026-12-19

## Executive status

This repository has been initialized to organize QORVYNT security work. No independent third-party audit, penetration test, or certification has been performed as part of this report. Do not describe QORVYNT as audited or security-certified on the basis of this file.

## Review areas

| Component | Review status | Evidence required |
|---|---|---|
| Lexer and parser | Pending | Source review, malformed-input tests, fuzz results |
| Compiler and code generation | Pending | Correctness and safety review, regression suite |
| QVM runtime | Pending | Memory/resource-boundary review and adversarial tests |
| Bytecode v2 | Pending | Decoder/verifier review, fuzz corpus, format specification |
| Smart-contract features | Pending | Authorization, state-transition, rollback and replay tests |
| Cloud API | Pending | Deployment review, abuse controls, secret handling, integration tests |
| Dependencies and CI | Pending | Dependency audit, workflow permissions, provenance review |

## Findings

- [QVM-001 — Unbounded nested runtime values can exhaust the host stack](findings/QVM-001-value-nesting-stack-overflow.md): Medium-severity source finding, fixed in the feature branch; standalone QVM CI passed.
- [CLOUD-001 — Public compile endpoint has no application-level rate limit](findings/CLOUD-001-public-compile-no-rate-limits.md): Medium-severity conditional deployment risk; currently mitigated by the missing compiler service binding, but must be addressed before public compiler deployment.

For each confirmed finding, record:
- Unique ID, severity, affected commit/version
- Component and attack preconditions
- Reproduction and impact
- Fix commit and regression test
- Retest result and reviewer

## Completion criteria

A review may be called complete only after the scope and exact commit are recorded, all findings are triaged, fixes are retested, and the reviewer publishes a signed final report. A third-party audit must identify the auditor and engagement scope.
