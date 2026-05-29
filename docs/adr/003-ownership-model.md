## ADR-003: Explicit Ownership Model and Single-Exit Cleanup

**Date:** February 2026
**Status:** DECIDED

### Context

The original code had inconsistent resource management: `cat-file` scattered `free(); return 1;` at each error point while `hash-object` used `goto cleanup`. This inconsistency caused memory leaks in error paths because each early return had to track which resources had been allocated so far. Additionally, `inflateEnd` and `deflateEnd` were called unconditionally in cleanup even when the matching `inflateInit` had never run or had failed, which is undefined behavior per the zlib specification.

### Options Considered

**Option A: Free at each error site**

Each early return frees everything allocated up to that point. Clear in isolation but error-prone at scale: adding a new allocation to a function means auditing every return path to add the matching free.

**Option B: Single exit via goto cleanup with initialization guards**

All resources are declared at the top and zeroed. A single `goto cleanup` label at the end frees them in reverse allocation order. Conditionally initialized resources such as zlib streams use a boolean guard set after successful init, checked before teardown.

### Decision

Option B. Single exit path per function through `goto cleanup`, with boolean guards for conditionally initialized resources, and a matching free function for every resource-owning type.

### Rationale

The `goto cleanup` pattern centralizes all resource teardown in one place. Adding a new allocation to a function means declaring it at the top zeroed, adding one line to cleanup, and using it in between. No other paths change.

Three rules govern the model. Every allocation has a single clear owner: ownership transfers from callee to caller when the function returns success, and on failure the callee cleans up its own allocations so caller state is unchanged. Every resource-owning type has a matching free function that is safe to call on zeroed input. Resources that may or may not be initialized use a boolean guard to prevent calling teardown on uninitialized state.

The zlib undefined behavior is eliminated: `inflateEnd` is only called when the matching `inflateInit` actually succeeded.

### Impact

Declaring `git_object_t obj = {0};` at the top of a function means `free_object` is always safe to call in cleanup regardless of how far execution progressed. Adding a new resource to any function follows the same three-step sequence: declare zeroed at the top, free at the bottom, use in between. The pattern is uniform across all handlers and core functions. `parse_tree` follows the same model via `free_tree_entries`.
