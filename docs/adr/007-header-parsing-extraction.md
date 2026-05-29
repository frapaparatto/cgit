## ADR-007: Header Parsing Extracted as a Pure Utility

**Date:** February 2026
**Status:** DECIDED

### Context

`read_object` was doing two distinct things: I/O operations (reading the file, decompressing) and parsing the object header (`type SP size NUL`). The parsing logic was embedded in the I/O flow, making it unavailable for cases where a raw buffer exists but was not read from disk, such as objects received in a packfile stream.

### Options Considered

**Option A: Keep parsing inline in read_object**

Works until header parsing is needed elsewhere. The packfile parsing stage of a `clone` implementation will need to inspect object headers without going through `read_object`'s file I/O path, at which point the logic would have to be duplicated.

**Option B: Return a parsed struct from a separate function**

Requires allocating the struct or having the caller declare it. A function returning three independent scalar values (type string, content size, payload offset) is more naturally expressed through output pointers.

**Option C: Pure parsing function with output pointers in utils.c**

Takes a raw buffer and length, returns the parsed type string, content size, and payload offset through output pointers. No allocations, no I/O, safe bounds checking via the length parameter.

### Decision

Option C. `parse_object_header` in `utils.c` as a pure parsing function operating on a buffer it receives.

### Rationale

A pure function with no allocations and no I/O is callable from any context: from `read_object`, from a future packfile reader, or from tests. The length parameter prevents reads beyond the buffer even on malformed input. Using `const unsigned char *buf` matches the `buffer_t.data` type for natural composition.

`CGIT_MAX_TYPE_LEN` set to 16 replaces the magic number 32 that was used for the type buffer. It covers all standard git types (blob, tree, commit, tag) with margin.

`read_object` is simplified to a clean orchestrator: read, decompress, parse header, validate size, populate struct. It uses `strdup` for the type string instead of manual `malloc` and `memcpy`, which follows from delegating the parse step.

### Impact

`parse_object_header` is available to any code path that holds a raw object buffer, independent of how that buffer was obtained. The allocation-free design means callers need no cleanup logic for the parsing step itself.
