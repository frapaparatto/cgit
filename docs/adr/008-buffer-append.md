## ADR-008: Growable Buffer with Measure-then-Write Append

**Date:** February 2026
**Status:** DECIDED

### Context

Building git object content incrementally requires a growable buffer that can be appended to repeatedly. The initial `buffer_append_fmt` implementation called `malloc` and reset `buf->size = 0` on every call. Each append leaked the previous allocation and discarded all previously written data. A commit object built with multiple calls would contain only the last line.

### Options Considered

Options not recorded at the time of the decision.

### Decision

Fix `buffer_append_fmt` with a measure-before-write contract: initialize the buffer on the first call only, compute the required byte count with `vsnprintf(NULL, 0, ...)` before writing, grow with `realloc` on demand, and write at the current size offset.

### Rationale

`vsnprintf(NULL, 0, fmt, args)` returns the exact byte count needed without writing anything. This avoids fixed intermediate buffers that could silently truncate formatted output. Capacity doubles on growth, or expands to fit if the required size exceeds double the current capacity.

The function is `static` inside `object.c`: it is only used by `build_commit_content` and has no reason to be visible externally.

The bug exposed a design principle: every function must be designed with its calling pattern in mind, not only its single-invocation behavior. `buffer_append_fmt` was written for one call but used in a loop.

### Impact

`build_commit_content` is clean: one `buffer_append_fmt` call per line of the commit format. The buffer grows automatically without caller involvement. The double-`vsnprintf` pattern (measure then write) is a standard C idiom for safe formatted output into dynamic buffers.
