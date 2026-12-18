# QVM-001 — Unbounded nested runtime values can exhaust the host stack

- **Severity:** Medium (preliminary; denial-of-service impact)
- **Component:** Standalone QVM core and embedded QVM core
- **Affected review baseline:** `feat/qorvynt-free-cloud-foundation` at the pre-fix source reviewed on 2026-12-19
- **Status:** Fix committed; standalone QVM CI passed

## Summary

The runtime estimated the size of `Value` objects by recursively walking nested arrays and maps. The `MakeArray` instruction allowed a program to wrap a value in another array repeatedly, but the runtime had no maximum nesting-depth limit. An attacker-controlled program could therefore cause increasingly deep recursive accounting and eventually exhaust the native call stack, potentially terminating the process instead of returning a VM resource-limit error.

## Evidence

- `qvm-core/src/value.rs`: the previous `estimated_size` implementation recursively called itself for array elements and map values.
- `qvm-core/src/stack.rs`: every pushed value invoked that recursive size estimator.
- `qvm-core/src/vm.rs`: `MakeArray` constructed nested arrays, with an item-count bound but no nesting-depth bound.
- The same runtime modules are embedded under `src/qvm_core_embedded/`.

This is a source-level finding. No live service exploitation or production impact is claimed.

## Remediation committed

The feature branch now:
1. Computes estimated size and nesting depth iteratively, avoiding recursive traversal during accounting.
2. Enforces a maximum runtime value depth of 128 at operand-stack insertion.
3. Applies the same depth and size checks after indexed array/map mutation.
4. Adds regression tests for deep iterative accounting, the exact depth boundary, and rejection of indexed mutation that would exceed the limit.
5. Applies the fix to both standalone and embedded QVM implementations.

**Fix branch:** https://github.com/vikash7644/zenvora-lang/tree/feat/qorvynt-free-cloud-foundation

**Validation:** The standalone QVM Core workflow passed on the updated feature branch, including Rust check, unit tests, WebAssembly check, and formatting check: https://github.com/vikash7644/zenvora-lang/actions/runs/50363171502. Broader compiler CI, CodeQL, and fuzz runs were still in progress at the time of this update.

## Residual considerations

The maximum depth is a runtime guard, not a proof of memory safety. Continue reviewing aggregate allocation accounting, map/array growth, serialization limits, and host-facing builtins.
