## ADR-006: Idempotent Object Writes

**Date:** February 2026
**Status:** DECIDED

### Context

Several paths in the codebase performed unnecessary work. `write_object` unconditionally compressed and wrote to disk even when the object already existed. Content-addressed storage guarantees that identical hashes mean identical content, so re-writing is always redundant. `hash-object` without `-w` went through the full write path despite the flag indicating no persistence was requested. `cat-file -e` read and decompressed an entire object just to confirm it existed.

### Options Considered

**Option A: Always write unconditionally**

Correct but wasteful. In `write-tree`, the same blob may appear in multiple directories. Without an idempotency check, each occurrence triggers a redundant compress and write cycle.

**Option B: Targeted guards at each operation boundary**

Three separate changes: an existence check in `write_object` before the I/O path, a persistence flag in `hash-object`, and a lightweight `object_exists` primitive for `-e`. Each guard is local to the code path that benefits and changes nothing for callers.

### Decision

Option B. Three targeted guards: `write_object` checks for an existing file before writing, `hash-object` skips the write path without `-w`, and `cat-file -e` uses `object_exists` instead of `read_object`.

### Rationale

The idempotency guard in `write_object` computes the hash and builds the path as before, then calls `stat()`. If the file exists, execution jumps to cleanup. The hash is still returned via `hash_out`, so callers see no behavioral difference. This matches real git's behavior.

The optimizations are internal to each core function. The API surface is unchanged; callers see the same signatures before and after.

### Impact

Object writes are safe to call repeatedly with the same content without performance penalty. `hash-object` without `-w` is purely computational with no disk side effects. The `object_exists` function introduced for this decision is also the primitive used by ADR-004's existence-check path for `cat-file -e`.
