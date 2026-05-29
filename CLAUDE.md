# CLAUDE.md (cgit Documentation Pass)

## Purpose

This file guides Claude Code during a documentation-only session on the
cgit project. The goal is to restructure all documentation to match the
quality and style of the poliz (CRM) project documentation.

## Rules

Do NOT modify any source code files (.c, .h, or any other source).
Do NOT modify build files (Makefile, CMakeLists.txt).
Do NOT modify .gitignore or config files.
Only create or modify: README.md (root), docs/ directory files, and
.md files explicitly requested.
Before writing any file: confirm the target path and whether to create
or append. Wait for approval.

## Formatting Rules (apply to every markdown file)

No hyphens as list bullets. Use numbered lists only when order matters.
Convert bullet lists to prose where possible.

No horizontal rules (lines of dashes, underscores, or asterisks as
separators). Headings provide visual separation.

No em dashes, en dashes, or double dashes in any form. Use commas,
colons, or rewrite the sentence.

No bold text used as a substitute for a heading. Use the appropriate
heading level.

No trailing whitespace.

No empty lines used solely for vertical spacing between sections.

## Writing Style

Write like a human engineer explaining their work to another engineer.
Direct, declarative sentences. Active voice. No hedging.

Do not use self-deprecating language about the project. Never call it
a "toy project," "simple exercise," "just a learning project," or
use phrases like "I just built this thing." The project was built
deliberately to understand how Git works internally. Present it with
the same confidence as any engineering work.

Do not use filler openers: "It is worth noting," "It should be
mentioned," "Note that," "Please note," "As can be seen."

Do not restate the heading in the first sentence of a section.

Do not end sections with summary sentences restating what was said.

Refer to the project as "cgit," not "this project," "the
implementation," or "our implementation."

## AI Patterns to Eliminate

Remove every instance of these words and phrases:
"leverage," "utilize," "facilitate," "robust," "seamlessly,"
"efficiently" (as standalone qualifier), "powerful," "comprehensive,"
"straightforward," "intuitive," "out of the box," "under the hood,"
"at its core," "notably," "importantly" (as sentence opener),
"in conclusion," "in summary," "as mentioned above," "building upon"
(non-literal), "dive into," "deep dive," "delve into," "streamline,"
"empower," "cutting-edge," "state-of-the-art."

Remove excessively positive or encouraging tone. No "This is a great
approach," "This elegantly solves," or unsolicited praise of design
choices. Neutral factual statements only.

Remove parallel structure taken to unnatural extremes (three or four
bullets each starting with the same grammatical form). Rewrite as
prose.

Remove excessive bullet lists where prose would be more natural. A
list of three short bullets that could be one sentence is an AI sign.

## README Template

    # cgit

    One paragraph: what cgit is, what Git functionality it implements,
    what language it is written in. No marketing language. No "toy" or
    "learning exercise" framing. State what it does, not what it isn't.

    ## Architecture

    Prose paragraphs. No diagrams, no ASCII art. One sentence per
    layer or module stating its responsibility. Explain the dependency
    direction in words.

    ## Build

    Shell commands. Minimal prose. Only explain a step if non-obvious.

    ## Usage

    One example per implemented command. No exhaustive flag docs.

    ## Key Design Decisions

    Two to five decisions with one sentence of rationale each. Link
    to ADR files if they exist.

    ## What I Would Do Differently

    Two to three points showing self-awareness. What would change
    with more time, what was learned that would affect the approach.

    ## Project Status

    One paragraph. What is complete, what is not, what is known to be
    broken. Past tense for completed work. Present tense for known
    issues.

## ADR Format

    ## ADR NNN: Title

    **Date:** YYYY-MM-DD
    **Status:** DECIDED / DEFERRED / SUPERSEDED

    ### Context
    What prompted the decision. 2-3 sentences in prose.

    ### Decision
    Which option and why. Present tense, stated as fact.

    ### Consequences
    What changed in the codebase as a result. Prose, no bullets.

## Daily Log Format

    **YYYY-MM-DD**

    **What I built:**
    Prose paragraph describing concrete work done.

    **What I learned:**
    Prose paragraph describing concepts studied or understood.

    **Next session:**
    Imperative mood. Specific first actions.

## What NOT to Do

Do not invent features or capabilities that don't exist in the code.
Do not describe code as "production-ready" or "enterprise."
Do not add badges or shields unless CI actually exists.
Do not write a contributing guide for a solo project.
Do not pad the README with sections that add no information.
Do not add content. Remove violations and reformat. You are not a
co-author of this project.
Do not add Co-Authored-By lines to commit messages.
