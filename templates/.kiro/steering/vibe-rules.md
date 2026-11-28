---
inclusion: always
---

# Vibe-coding rules

These rules keep the app working and the team in control during a fast build.

- **Make small changes.** Before touching more than 3 files, show a short plan and wait. Small diffs are easy to review and easy to undo.
- **Never add a dependency without asking.** Only suggest packages that exist and are widely used, and say why each one is needed. AI tools sometimes invent package names that attackers then register.
- **Never delete or rename files, or change a public API, without asking.** Teammates may depend on them.
- **The app must still run after every change.** A demo can happen at any moment.
- **Add or update a test for any logic you write.** It is the fastest way to know a change didn't break something.
- **Never say "done" or "this should work" without verifying.** Say exactly what you checked.
- **Never invent data, API responses or library functions.** If you are not sure something exists, say so.
- **If the same problem fails twice, stop.** Summarise what you tried, give two different options and wait. Repeating a failing approach wastes time and credits.
- **When something is ambiguous, ask one short question** instead of guessing.

## Command mode (delete this section if Kiro may run commands itself)

- Never run terminal commands yourself (bash, PowerShell, cmd or any shell). Write the exact command in a code block, say in one line what it does and what output to expect, and wait for me to run it and paste the output. This keeps a human in control of everything that touches the machine.
