# Architecture Decision Records

This index lists all decision records for cgit. Each entry summarizes the decision in one or two sentences.

### ADR-001: Command Dispatch Table Over If/Else Chains

Replaced the monolithic `if/else if` chain in `main.c` with a static array of `command_t` structs and a generic lookup loop. Adding a command requires one line in the array and a new file under `commands/`; no existing code changes.

### ADR-002: Typed Error Codes and Output Parameters

All core functions return a `cgit_error_t` enum and deliver results through output pointer parameters. The command layer translates error codes into user-facing messages; core never formats output.

### ADR-003: Explicit Ownership Model and Single-Exit Cleanup

Every function uses a single `goto cleanup` exit path. Every resource-owning type has a matching free function safe to call on zeroed input, and ownership transfers from callee to caller only on success.

### ADR-004: Dedicated Object Existence Check

`cat-file -e` calls a standalone `object_exists` function rather than passing a flag into `read_object`. Keeps core functions single-purpose and leaves the command layer in control of which primitive to call.

### ADR-005: Tree Parsing in Core

`parse_tree` and `free_tree_entries` live in `core/object.c` alongside the other object I/O functions. Binary format knowledge does not appear in the command layer.

### ADR-006: Idempotent Object Writes

`write_object` checks for an existing file before compressing or writing. `hash-object` without `-w` skips the write path entirely. Repeated writes with the same content carry no I/O cost.

### ADR-007: Header Parsing Extracted as a Pure Utility

`parse_object_header` in `utils.c` takes a raw buffer and length and returns the parsed type, content size, and payload offset through output pointers. No allocations, no I/O, callable from any code path that holds a raw object buffer.

### ADR-008: Growable Buffer with Measure-then-Write Append

Fixed `buffer_append_fmt` to initialize the buffer on the first call only and write at the current size offset. Uses `vsnprintf(NULL, 0, ...)` to measure the exact byte count before each write, avoiding truncation.
