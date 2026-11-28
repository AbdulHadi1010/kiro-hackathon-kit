<p align="center">
  <img src="assets/kiro-icon.svg" alt="Kiro" height="72">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/aws-logo-white.svg">
    <img src="assets/aws-logo-dark.svg" alt="AWS" height="64">
  </picture>
</p>

<h1 align="center">Kiro Hackathon Kit</h1>

<p align="center">
  Turn Kiro into a careful hackathon teammate in 15 minutes.<br>
  Two prompts, a set of ready-made rules, and a 2-hour playbook.
</p>

---

## What's inside

| | File | What it does | Time |
|---|---|---|---|
| 1 | [**Starter prompt**](prompts/01-starter.md) | Kiro interviews you about the hackathon and your idea (or the project you already have), then writes your steering files, design rules, a reviewer agent, a README and your first spec | ~10 min |
| 2 | [**Vibe kit prompt**](prompts/02-vibe-kit.md) | Adds standard working rules, security guardrails and five hooks, fitted to your stack | ~5 min |
| 3 | [**Cheat sheet**](prompts/cheatsheet.md) | Short prompts for the moments that always happen: stuck, broken, pivoting, demo time | - |
| 4 | [**2-hour playbook**](docs/hackathon-playbook.md) | What to do at each point in the hackathon, plus a demo checklist | - |
| 5 | [**Templates**](templates/) | Ready-made steering files and `.kiroignore`, if you want to copy them in directly | 1 min |

## Before you start

1. **Install Kiro** from [kiro.dev](https://kiro.dev) and sign in with GitHub, Google or AWS Builder ID.
2. **Students:** check [kiro.dev/students](https://kiro.dev/students). If your university is eligible, you get 1,000 credits a month for a year, free. Otherwise the free tier gives you 50 credits a month.
3. **One team member creates the repo.** Everyone else clones it, so you all share the same `.kiro/` rules.

## Quick start (recommended)

1. Open your project folder in Kiro. An empty folder is fine.
2. In the terminal, run `git init` (skip this if the folder is already a git repo).
3. Open a **new chat** and paste the whole [Starter prompt](prompts/01-starter.md). Answer its questions, one at a time.
4. When it has created your files, paste the [Vibe kit prompt](prompts/02-vibe-kit.md) into the same chat.
5. Open the spec Kiro created (in the Kiro panel under **Specs**), check the requirements, then run the tasks one by one.
6. Commit after every task that works.

> **Tip:** before pasting the Vibe kit, decide on **Command mode**. If you want Kiro to write terminal commands for you to run (instead of running them itself), keep that block. Otherwise delete it.

## Fast path: copy the templates

If you'd rather start from ready-made rules, copy the [templates](templates/) folder into your project, then run only the Starter prompt.

**macOS / Linux / Git Bash**

```bash
git clone --depth 1 https://github.com/AbdulHadi1010/kiro-hackathon-kit.git /tmp/kiro-kit
cp -r /tmp/kiro-kit/templates/. .
```

**Windows PowerShell**

```powershell
git clone --depth 1 https://github.com/AbdulHadi1010/kiro-hackathon-kit.git "$env:TEMP\kiro-kit"
Copy-Item -Recurse -Force "$env:TEMP\kiro-kit\templates\*" .
```

This adds `.kiro/steering/vibe-rules.md`, `.kiro/steering/security.md`, `.kiroignore` and `idea.md`. Fill in `idea.md` with your team, then paste the Starter prompt.

## What you end up with

```
your-project/
├── .kiro/
│   ├── steering/   product.md  tech.md  structure.md  design.md
│   │               workflow.md  vibe-rules.md  security.md
│   ├── agents/     reviewer.md
│   ├── hooks/      format on save · tests after tasks · install check
│   │               design check · progress log
│   └── specs/      your first feature spec
├── .kiroignore
├── .env.example
├── README.md
└── PROGRESS.md
```

## Kiro in one minute

| Feature | What it is | Where |
|---|---|---|
| **Steering** | Rules Kiro reads before answering | `.kiro/steering/*.md` |
| **Specs** | Requirements → design → tasks, approved before code | Kiro panel › Specs |
| **Hooks** | "When X happens, do Y" automations | `.kiro/hooks/` |
| **Context** | `#codebase`, `#file`, `#folder`, `#problems`, `#terminal` in chat | Chat box |
| **Autopilot / Supervised** | Let Kiro work alone, or review each file it changes | Toggle under the chat |
| **Checkpoints** | Rewind code and chat to an earlier point | Chat history |
| **MCP** | Connect tools like GitHub or docs | `.kiro/settings/mcp.json` |
| **Skills** | Saved procedures you run as `/name` | `.kiro/skills/` |
| **Powers** | One-click bundles of tools and know-how | Powers panel |
| **Custom agents** | Agents with their own tools and permissions, e.g. a reviewer | `.kiro/agents/` |

Full docs: [kiro.dev/docs](https://kiro.dev/docs).

## Golden rules

- **One feature per request.** Small asks give better code.
- **Give context.** Name the file, the error and the goal.
- **Read the diff** before you accept it.
- **Commit after every win.** Git is your real undo button.
- **Going in circles?** Stop, summarise, and start a fresh chat.
- **Never paste API keys** into chat or steering files.
- **Freeze features 30 minutes before the deadline** and practise the demo.

## FAQ

**Which plan do I need?** Any plan works. The prompts are written to keep credit use low: the Starter prompt asks questions before generating anything.

**My team uses Cursor or Claude Code too.** The Starter prompt can write an `AGENTS.md` with the same rules for other tools.

**Can I use this after the hackathon?** Yes. The Vibe kit works in any project.

---

<p align="center">
  Made for AWS Student Builder Group sessions by <a href="https://github.com/AbdulHadi1010">Abdul Hadi</a>, AWS Community Builder.<br>
  <sub>Kiro, AWS and their logos are trademarks of Amazon.com, Inc. or its affiliates and are not covered by this repository's license.</sub>
</p>
