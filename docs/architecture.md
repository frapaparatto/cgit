# cgit Architecture

## Overview

cgit reimplements git's plumbing commands in C. The codebase started as a 486-line monolithic `main.c` and was refactored into a layered architecture. This document describes the resulting structure and the principles behind it.

## Layered Architecture

The codebase has three layers with dependencies pointing strictly downward. `main.c` sits at the top: it parses `argv`, looks up the command name in the dispatch table, and calls the matching handler. The command layer (`commands/*.c`) validates input, orchestrates calls into core, formats output, and manages resource cleanup. The core layer (`core/*.c`) provides the building blocks used by multiple commands: object I/O, compression, hashing, tree parsing, and shared utilities.

Dependencies only point downward. Commands call core; core never calls commands. Commands never call each other. Core modules may call other core modules at the same level. Adding a new user-facing command means adding a command handler and leaving core untouched. Changing an internal data structure means changing core and leaving commands untouched. Adding a command to the CLI means adding one line to the dispatch table and touching nothing else.

## Module Map

```
src/
├── main.c                          # Dispatch table + entry point
├── commands/
│   ├── init.c                      # Repository initialization
│   ├── cat_file.c                  # Object inspection
│   ├── hash_object.c               # Object creation from files
│   ├── ls_tree.c                   # Tree listing
│   ├── write_tree.c                # Tree creation from working directory
│   └── commit_tree.c               # Commit creation
├── core/
│   ├── object.c                    # read_object, write_object, parse_tree,
│   │                               # build_commit_content, object_exists
│   ├── compression.c               # zlib compress/decompress wrappers
│   ├── hash.c                      # SHA-1 computation (OpenSSL)
│   └── utils.c                     # Path building, file I/O, hash validation,
│                                   # header parsing, hex/byte conversion
└── include/
    ├── common.h                    # Error codes, constants, shared types
    ├── core.h                      # Core function declarations
    └── commands.h                  # Command handler declarations
```

## Conventions

### Error Handling

All core functions return `cgit_error_t`. The return value is always the status code; results are passed through output pointers. Command handlers translate core errors into user-facing messages and return 0 (success) or 1 (failure) to the dispatch table.

### Resource Ownership

Every allocation has a single, clear owner. Ownership transfers from callee to caller on success only. On failure, the callee frees its own partial allocations; the caller receives nothing. Every resource-owning type has a matching free function that is NULL-safe.

### Cleanup Pattern

Functions that allocate resources use `goto cleanup` with a single exit path. Resources are freed in reverse order of creation. This pattern is used consistently across all command handlers and core functions.

### Named Constants

All meaningful values are defined as macros in `common.h`. Buffer sizes, path components, and hash lengths are derived from base constants where possible (`CGIT_OBJ_NAME_BUF_SIZE` is derived from `CGIT_HASH_HEX_LEN`).

## Data Flow: Reading an Object

When a user runs `cgit cat-file blob abc123...`, `main.c` looks up `cat-file` in the dispatch table and calls `handle_cat_file`. The handler validates `argc`, parses the flag (`-p`, `-t`, `-s`, `-e`), and calls `read_object` with the hash and an output pointer.

`read_object` in `core/object.c` validates the hash and builds the object path via `is_valid_hash` and `build_object_path` in `utils.c`, reads the compressed file with `read_file`, decompresses with `decompress_data` in `compression.c`, and parses the object header with `parse_object_header` in `utils.c`. On success it populates a `git_object_t` and returns `CGIT_OK`. The handler verifies the type, prints the requested content, and calls `free_object` in its single cleanup label.

## Data Flow: Writing a Tree

When a user runs `cgit write-tree`, `handle_write_tree` in `commands/write_tree.c` calls `write_tree_recursive` on the current directory.

`write_tree_recursive` in `core/object.c` opens the directory and iterates its entries. For each regular file it calls `read_file` then `write_object` to produce a blob and record the resulting hash. For each subdirectory it recurses, collecting the child tree hash before the parent can be serialized. After all entries are processed it sorts them alphabetically, serializes them into git's binary tree format, calls `write_object` to store the tree object, and returns the root hash to the handler. The handler prints that hash.

## Reference: Real Git

The architecture was informed by studying git's source code. The `commands[]` array in `git.c`, with `get_builtin` and `run_builtin` separating lookup from execution, is the direct model for cgit's dispatch table. The bitwise flag convention (`RUN_SETUP`, `NEED_WORK_TREE`) for per-command configuration and the structural split between `builtin/` command handlers and core plumbing files informed the layered design.
