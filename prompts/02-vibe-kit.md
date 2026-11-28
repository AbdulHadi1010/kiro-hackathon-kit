# Prompt 2: Vibe kit (standard rules, guardrails and hooks)

**When to use:** right after Prompt 1, or in any project you already have. It gives Kiro a standard set of working rules, safety guardrails and automations, so it codes more like a careful teammate.

**Before you paste:** read section A. If you want Kiro to run terminal commands itself, delete the block marked "COMMAND MODE".

```text
Set up a standard vibe-coding kit for this project. First read #codebase and any files in .kiro/steering/, so everything fits the stack we already use. Do not change application code. If vibe-rules.md or security.md already exist (for example from the templates), update them instead of duplicating rules. Create or update only the files below, then show me a summary table.

A. STEERING: .kiro/steering/vibe-rules.md (inclusion: always)
Write these as rules, each with a one-line reason:
- Make small changes. Before touching more than 3 files, show me a short plan and wait.
- Never add a dependency without asking. Only suggest packages that exist and are widely used, and say why each is needed.
- Never delete or rename files, or change a public API, without asking.
- The app must still run after every change.
- Add or update a test for any logic you write.
- Never say "done" or "this should work" without verifying it. Say exactly what you checked.
- Never invent data, API responses or library functions. If you are not sure something exists, say so.
- If the same problem fails twice, stop. Summarise what you tried, give me two different options and wait.
- When something is ambiguous, ask one short question instead of guessing.

COMMAND MODE (delete this block if Kiro may run commands itself):
- Never run terminal commands yourself (bash, PowerShell, cmd or any shell). Write the exact command in a code block, say in one line what it does and what output to expect, and wait for me to run it and paste the output.

B. GUARDRAILS
1. .kiro/steering/security.md (inclusion: always): never hard-code API keys, passwords or tokens; read secrets from environment variables; never print secrets in logs or error messages; validate all user input; use parameterised queries for any database; never disable authentication or CORS "just for testing" without telling me.
2. .kiroignore: hide .env, .env.*, *.pem, *.key, secrets/, credentials*, and large or generated folders for our stack (for example node_modules/, dist/, build/, .venv/, __pycache__/). Keep .env.example visible.
3. .gitignore: make sure .env and the same secret files are listed.
4. .env.example: every environment variable the app needs, with dummy values and a comment for each.

C. HOOKS in .kiro/hooks/ (fit each one to our stack)
1. File Save on source files: run our formatter and linter with auto-fix. If COMMAND MODE is on, make this an agent prompt that reviews the saved file for errors instead of running a command.
2. Post Task Execution: run the tests and fix any failures before the next task. If COMMAND MODE is on, give me the test command and wait for my output instead.
3. Pre Tool Use on shell commands: before any install (npm, pnpm, yarn, pip, uv, poetry), check every package name exists and is widely used; if not, stop and ask me. If COMMAND MODE is on, this hook must instead stop any shell command and remind you to give it to me.
4. File Create for new UI components or pages: check they follow .kiro/steering/design.md.
5. Agent Stop: update PROGRESS.md with what works, what is in progress and what is broken, in under 15 lines.

D. FINISH
Show a table: file, what it does, how I can test it. Then tell me the 3 rules most likely to save us time in this project.
```

**Optional extra:** if you have Node.js, the Pre Tool Use hook can use the command `npx --yes deplatch hook`, which blocks installs of packages that do not exist (open source: github.com/deplatch/deplatch).
