## ADR-002: Typed Error Codes and Output Parameters

**Date:** February 2026
**Status:** DECIDED

### Context

The original code had inconsistent error handling: mixed use of `fprintf(stderr, ...)` and `perror()`, no centralized error vocabulary, and callers could not distinguish between failure reasons such as file not found versus invalid hash versus out of memory.

### Options Considered

**Option A: Raw integer or boolean return values**

Functions return 0 on success and -1 on failure, following standard C library conventions. Callers cannot distinguish failure types without inspecting side-channel state.

**Option B: Global errno-style error state**

A global variable holds the last error code. Functions return a boolean. Callers inspect the global for the specific reason. This creates implicit shared state between layers.

**Option C: Typed enum return with output parameters**

All core functions return a `cgit_error_t` enum with specific codes. Results are delivered through output pointer parameters, never through return values. The command layer translates codes into user-facing messages.

### Decision

Option C. `cgit_error_t` as the universal return type for core functions, with results delivered through output pointers.

### Rationale

Typed codes give callers the specific failure reason without global state. `CGIT_ERROR_FILE_NOT_FOUND` and `CGIT_ERROR_INVALID_OBJECT` produce different user messages; a boolean return cannot express that distinction without a side channel.

Output parameters enforce the separation: core communicates what went wrong, the command layer decides how to tell the user. This keeps error message formatting out of core entirely.

For user-facing messages, `fprintf` with `strerror` is preferred over `perror` because it allows embedding specific context such as filenames, hashes, and paths in the output. `perror` accepts only a static prefix string.

### Impact

Every core function has the same shape: returns `cgit_error_t`, writes results through pointers. The `goto cleanup` pattern works naturally with this convention because the error code can be set at any failure point and checked at the single exit label. Operations are transactional: on failure, caller state is untouched.
