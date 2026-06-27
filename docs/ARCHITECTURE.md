# Architecture

## Big picture

One **core library** holds all the logic. The **CLI** and **GUI** are thin presentation
layers that call into it. Neither front end contains business rules — they only handle
input and display.

```
            +-------------------+        +-------------------+
            |        CLI        |        |        GUI        |
            |  (parse args,     |        |  (windows, forms, |
            |   print output)   |        |   list views)     |
            +---------+---------+        +---------+---------+
                      |                            |
                      +-------------+--------------+
                                    |
                          +---------v---------+
                          |    Core library   |
                          |  - domain model   |
                          |  - operations     |
                          |  - validation     |
                          +---------+---------+
                                    |
                          +---------v---------+
                          |  Storage layer    |
                          |  (load/save file) |
                          +---------+---------+
                                    |
                          +---------v---------+
                          |   Data file       |
                          |  (JSON on disk)   |
                          +-------------------+
```

## Layers

### Core library
- Defines the `Assignment` model and the operations (add, list/filter/sort, edit,
  complete, delete).
- Owns all validation and business rules.
- Has **no** dependency on CLI argument parsing or GUI toolkits.
- Exposes a small, well-typed API both front ends call.

### Storage layer
- Reads and writes the data file.
- **Atomic writes**: write to a temp file, then rename, so a crash never corrupts data.
- Behind an interface so the backend can change (JSON file now; SQLite later) without
  touching core logic.

### CLI
- Parses arguments, calls core operations, formats output (table + `--json`).
- Stateless: loads on each invocation, saves, exits.

### GUI
- Renders the assignment list and forms, calls the same core operations.
- Long-lived: loads on start, saves on change, can refresh from disk.

## Data storage

- **Format**: JSON file (human-readable, easy to back up, diff, and inspect).
- **Default location**: a per-user config/data directory (OS-appropriate), overridable
  via env var or flag so CLI and GUI point at the same file.
- A schema/version field is stored so future migrations are possible.

## Technology choices (proposal — to confirm)

The plan is language-agnostic, but a recommended default to keep things simple and
cross-platform:

- **Python** for the core and CLI (broad reach, easy for contributors, great for CLIs).
- **GUI** as a desktop app in the same language to share the core directly
  (e.g. a native toolkit), avoiding a second runtime.

> Decision pending — see ROADMAP "Phase 0". The architecture above holds regardless of
> the final language/toolkit, because the front ends stay thin over the shared core.

## Testing strategy

- Unit tests cover the **core** thoroughly (the front ends are thin, so this is where
  the value is).
- Storage tests verify atomic writes and round-trip load/save.
- A small set of CLI integration tests run real commands against a temp data file.

## Project layout (proposed)

```
/                 project root, README, LICENSE
/docs             planning documents (this folder)
/core             shared library: model, operations, storage
/cli              command-line front end
/gui              graphical front end
/tests            tests for core, storage, CLI
```
