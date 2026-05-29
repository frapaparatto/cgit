## ADR-001: Command Dispatch Table Over If/Else Chains

**Date:** February 2026
**Status:** DECIDED

### Context

The original `main.c` used an `if/else if` chain to route commands to their implementation code. All command logic lived inline within these branches, creating a 486-line monolithic function. Adding a command meant modifying `main()` directly, with risk of breaking existing branches.

### Options Considered

**Option A: Switch statement**

Marginally cleaner than `if/else if` but still requires modifying the switch body for each new command. The same fundamental problem remains: any addition touches existing code.

**Option B: Function pointer array without struct**

Would work for dispatch but loses the metadata. Name matching, usage strings, and per-command configuration flags have no natural home. Behavior is separated from its identity.

**Option C: Static array of command structs with a lookup loop**

Each command is registered as a `command_t` struct grouping name, function pointer, and usage string. A null sentinel terminates the array. The dispatch loop iterates by name and calls the matching handler. Each command's implementation lives in a separate file under `commands/`.

### Decision

Option C. Static array of `command_t` structs, iterated with a generic lookup loop.

### Rationale

Studying git's `git.c` validated the pattern. Git uses the same approach with a two-step split: `get_builtin` finds the command in the table and `run_builtin` handles pre-execution setup before calling the handler. This separation exists because different commands need different pre-execution configuration, and centralizing that logic avoids duplicating it in every handler.

Git also uses bitwise flags per command: each entry carries an `option` field where each bit represents a requirement (`RUN_SETUP`, `NEED_WORK_TREE`). Flags are combined with `|` and tested with `&`, the standard C pattern for packing multiple booleans into one integer.

The struct groups identity, behavior, and documentation together. The null sentinel enables safe iteration without a separate count variable.

### Impact

`main()` is now closed to modification. The dispatch loop does not change as commands are added. Adding a command requires writing a new `.c` file, adding one line to the array, and declaring the handler in `commands.h`. No existing code changes.
