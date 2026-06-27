# Vision

## Problem

Students and busy people juggle many assignments with different due dates, courses,
and priorities. Existing tools are either too heavy (full project management suites,
accounts, subscriptions) or too light (a notes app, a single text file). People want
something that is fast, private, and does exactly one thing well.

## What we're building

**Hourglass** — a small, open-source **assignment tracker** with two faces over one
shared core:

- A **CLI** for adding, listing, and completing assignments without leaving the terminal.
- A **GUI** for browsing, editing, and getting an at-a-glance view of what's due.

Both read and write the same local data file, so a user can switch between them freely.

## Who it's for

- **Students** tracking homework, projects, and exams across courses.
- **Terminal-first users** who want quick capture and scripting.
- **Casual users** who prefer a window with lists and buttons.

## Principles

1. **Simple over featureful.** Say no to scope creep. The core stays small.
2. **Local-first and private.** No account, no server, no telemetry by default.
3. **One source of truth.** CLI and GUI are thin shells over a shared core library.
4. **Own your data.** Storage is a human-readable file users can back up, edit, or sync.
5. **Welcoming to contributors.** Clear structure, small surface area, good docs.

## Non-goals (at least for v1)

- Multi-user collaboration or sharing.
- Cloud sync, accounts, or a hosted service.
- Calendar/LMS integrations (Canvas, Google Classroom, etc.).
- Mobile apps.

These may be revisited later, but they are explicitly out of scope for the first release.
