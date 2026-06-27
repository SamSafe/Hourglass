# Requirements

Scope for the first usable release (v1), plus a parking lot for later.

## Core domain

An **Assignment** has:

| Field        | Type        | Notes                                        |
|--------------|-------------|----------------------------------------------|
| `id`         | string/uuid | Stable identifier.                           |
| `title`      | string      | Required. Short description.                 |
| `course`     | string      | Optional. Class / subject / project group.   |
| `due_date`   | date        | Optional but recommended.                    |
| `priority`   | enum        | `low` \| `normal` \| `high`. Default `normal`. |
| `status`     | enum        | `todo` \| `in_progress` \| `done`.           |
| `notes`      | string      | Optional free text.                          |
| `created_at` | timestamp   | Set automatically.                           |
| `completed_at` | timestamp | Set when status becomes `done`.              |

## Functional requirements

### Must have (v1)

- **Add** an assignment (title required; other fields optional).
- **List** assignments with filtering: by status, by course, due soon, overdue.
- **Sort** by due date (default), priority, or course.
- **Edit** any field of an existing assignment.
- **Complete** an assignment (shortcut for setting status to `done`).
- **Delete** an assignment (with confirmation in the GUI).
- **Persist** all data to a local file automatically.
- Both **CLI and GUI** can perform all of the above against the same data.

### Should have

- **Overdue / due-soon highlighting** (e.g. color in CLI, badge in GUI).
- **Search** by text in title/notes.
- **Undo** the last destructive action (delete).

### Could have (later)

- Recurring assignments.
- Tags/labels beyond a single `course`.
- Export/import (CSV, iCal).
- Reminders/notifications.

### Won't have (v1)

- Accounts, login, multi-user, cloud sync, integrations, mobile. (See VISION non-goals.)

## CLI requirements

Command sketch (final syntax TBD in implementation):

```
hourglass add "Read chapter 4" --course Biology --due 2026-07-01 --priority high
hourglass list --due-soon
hourglass list --course Biology --status todo
hourglass done <id>
hourglass edit <id> --due 2026-07-03
hourglass rm <id>
```

> The binary is `hourglass`. A short alias (e.g. `hg`) is tempting but collides with
> Mercurial; a shorter alias will be decided in Phase 0.

- Sensible defaults; works with no flags for the common case.
- Machine-readable output option (e.g. `--json`) for scripting.
- Non-zero exit codes on error.

## GUI requirements

- A main window showing a list/table of assignments.
- Visual cues for due-soon and overdue items.
- Add/edit via a simple form (dialog or side panel).
- Filter and sort controls.
- Mark-done and delete from the list.
- Reads/writes the same file as the CLI; reflects external changes on refresh.

## Non-functional requirements

- **Cross-platform**: Linux, macOS, Windows.
- **Fast**: instant for hundreds of assignments.
- **Private**: no network calls, no telemetry by default.
- **Data-safe**: writes are atomic; corrupt files never lose existing data silently.
- **Accessible**: keyboard-navigable GUI; readable contrast.
