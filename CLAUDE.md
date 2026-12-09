# Hourglass

Planning-stage, MIT-licensed, local-first assignment tracker: a desktop window and a command-line tool over
the same plain data file. No code yet; read `docs/VISION.md`, `docs/REQUIREMENTS.md`,
`docs/ARCHITECTURE.md` and `docs/ROADMAP.md` (in that order).

- Keep it simple: assignments, due dates, status. No accounts and no cloud requirement; the user's data is a
  plain file they own, readable without the app.
- The CLI and the GUI share one core library and one file format; neither gets features the other can't see.
- It is meant to be open source and easy to contribute to: prefer boring, well-known tools, and add
  dependencies only with a reason.
- When the user asks to start building, confirm the language and GUI toolkit in `docs/ARCHITECTURE.md` and
  the first milestone before scaffolding.
