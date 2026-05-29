## ADR-005: Tree Parsing in Core

**Date:** February 2026
**Status:** DECIDED

### Context

Implementing `ls-tree` required a home for the binary tree format parser: the code that walks `<mode> <name>\0<20-byte-sha>` entries and produces structured data. The two candidates were the command handler, where the only current caller lives, and the core layer, alongside `read_object` and `write_object`.

### Options Considered

**Option A: Parse in the command handler**

Works for `ls-tree` alone. But `checkout`, `diff`, `merge`, and any future tree-walking command need the same parsing. Duplicating binary format knowledge across command handlers means the same logic lives in multiple places with no single authoritative version.

**Option B: Parse in core/object.c**

`parse_tree` and `free_tree_entries` live alongside the other object I/O functions. The function takes raw bytes and length, allocates an array of `tree_entry_t` structs, and returns them through output pointers with a count.

### Decision

Option B. `parse_tree` and `free_tree_entries` in `core/object.c`.

### Rationale

Tree format knowledge (mode 40000 means "tree", 100644 means "blob") is git object knowledge, not command logic. `type_from_mode` is a `static` helper inside `object.c`, visible only to the core layer.

The function signature takes only `const unsigned char *data` and `size_t len`, not the full `git_object_t`. This keeps the dependency minimal: `parse_tree` knows about raw content bytes and nothing else about how the object was obtained.

The ownership model mirrors `read_object`: `parse_tree` allocates internally, ownership transfers to the caller on success, and the caller frees with `free_tree_entries`.

### Impact

Any command that needs tree data calls `parse_tree` and gets back a clean array. No binary format knowledge appears in the command layer. Adding new object-type parsers follows the same pattern in the same location.
