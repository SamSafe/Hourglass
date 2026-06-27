# Roadmap

Milestones in order. Each phase ends with something that works.

## Phase 0 — Decisions & setup
- Confirm language and GUI toolkit (see ARCHITECTURE "Technology choices").
- Set up repo: license, README, basic project skeleton, linter/formatter, CI.
- Define the data file format and schema version.

**Done when:** repo builds, tests run in CI, the core package is importable.

## Phase 1 — Core library
- Implement the `Assignment` model and validation.
- Implement operations: add, list (filter + sort), edit, complete, delete.
- Implement storage: atomic load/save to JSON.
- Unit tests for the above.

**Done when:** the core can be driven from a test/REPL to manage assignments.

## Phase 2 — CLI (first usable release)
- `add`, `list`, `done`, `edit`, `rm` commands.
- Filters (`--status`, `--course`, `--due-soon`, `--overdue`) and sorting.
- Human table output plus `--json`.
- CLI integration tests.

**Done when:** a user can manage assignments entirely from the terminal. **v1 ships.**

## Phase 3 — GUI
- Main window listing assignments with due-soon/overdue cues.
- Add/edit form, mark-done, delete-with-confirm.
- Filter and sort controls.
- Reads/writes the same file as the CLI.

**Done when:** a non-terminal user can do everything the CLI can. **v1.1 ships.**

## Phase 4 — Polish & "should haves"
- Text search, undo for delete, better empty/error states.
- Packaging: installable binaries/packages per platform.
- Docs: user guide, contributor guide.

## Later — "could haves" (post-1.x)
- Recurring assignments, tags, export/import (CSV/iCal), reminders.

## Tracking

Work is tracked as issues grouped by phase. A milestone is "done" only when its
checklist and tests pass.
