## ADR-004: Dedicated Object Existence Check

**Date:** February 2026
**Status:** DECIDED

### Context

`cat-file -e` only needs to verify that an object exists on disk. The initial implementation added an `opt_e` parameter to `read_object` that, when set, skipped decompression and parsing. Even with the flag, `read_object` still opened and read the file, while an existence check requires only `stat()` or `access()`. Adding a command-specific flag to a core function also made that core function aware of a UI concern. The problem became concrete when implementing `ls-tree`, which also called `read_object`: the `opt_e` parameter was irrelevant to `ls-tree` but cluttered every call site.

### Options Considered

**Option A: Keep the opt_e flag in read_object**

Simpler short term. Every new command calling `read_object` carries a meaningless parameter, and the signature accumulates command-specific flags over time.

**Option B: Check existence in the handler using stat() directly**

Keeps core clean but duplicates path-building logic. Every handler that needs an existence check must replicate the hash validation and path construction sequence.

**Option C: Standalone object_exists function in core**

Validates the hash, builds the path, and calls `access(path, F_OK)`. No file reading, no decompression, no parsing. The decision of which core primitive to call is made in the command layer.

### Decision

Option C. A standalone `object_exists` function in `core/object.c`, with `opt_e` removed from `read_object`.

### Rationale

The command layer decides which operation to perform based on what the user requested. `cat-file` calls `object_exists` for `-e` and `read_object` for all other flags. This keeps core functions single-purpose: `read_object` always reads and parses, `object_exists` always checks existence and nothing more.

Wrapping the common sequence (validate hash, build path, check) in one function avoids duplicating that logic across any handler that needs an existence check.

### Impact

`read_object` has a clean single-purpose signature. `object_exists` is a lightweight primitive available to any command that needs an existence check without I/O overhead. The core layer provides clean primitives; the command layer composes them based on what the user requested.
