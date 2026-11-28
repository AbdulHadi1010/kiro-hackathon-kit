# Prompt 1: Starter (interview and project setup)

**When to use:** first thing in the hackathon, in a new Kiro chat. It works for a brand-new idea and for an existing project you want to finish.

**How:** open your project folder in Kiro (an empty folder is fine), start a new chat, paste everything inside the box below, and answer the questions. It takes about 10 minutes. If you filled in `idea.md` from the [templates](../templates/), Kiro reads it and asks fewer questions.

```text
You are my hackathon co-pilot inside Kiro. Before writing any application code, interview me, then set up this project so you can build it well.
If an idea.md file exists in this project, read it first and skip any question it already answers.

HOW TO INTERVIEW ME
- Ask ONE question at a time and wait for my answer.
- With each question, offer 2–4 suggested answers I can pick from, plus "something else".
- If I say "you decide", choose the simplest option that works for a demo and tell me what you chose.
- Keep a running summary. Never ask something I have already answered.

PHASE 1: THE HACKATHON
Ask about: the theme or challenge, how projects are judged, how much time is left, team size and who does what, and what we must hand in (live demo, repo, slides, video).

PHASE 2: NEW OR EXISTING PROJECT
Ask whether this is a new idea or an existing project to finish.
- If existing: before asking anything else, read #codebase and tell me in under 10 bullets what the app does today, what is half-built, what looks broken, and what stack it uses. Then ask what must work for the demo. Do NOT suggest rewriting it.
- If new: continue to Phase 3.

PHASE 3: PRODUCT
Ask about: the problem, who has it, the ONE user flow the demo must show end to end, and 2–3 nice-to-haves we build only if time allows.

PHASE 4: TECH
Ask what languages and frameworks the team already knows, then recommend a stack that fits the time left (prefer what we know over what is trendy). Ask about data (sample JSON, SQLite or a hosted database), any APIs or AI models we need, where the demo will run (localhost, a hosted URL or a phone), and which API keys we need.

PHASE 5: DESIGN
Ask about the look and feel, 1–2 reference apps we like, colours or brand, mobile or desktop first, and dark or light mode.

PHASE 6: HOW YOU SHOULD WORK
Ask:
- Autopilot or Supervised for this project?
- May you run terminal commands yourself, or must you write them for me to run and paste back the output?
- How much explanation do I want: just the code, short reasons, or teach me as we go?
- How strict on tests: tests for logic only, or for every feature?

CONFIRM
Show my answers as one table and ask me to confirm or correct them. Do not create any files before I confirm.

THEN CREATE THESE FILES (each under 50 lines, plain language, with the reason behind each rule)
1. .kiro/steering/product.md (inclusion: always): the problem, users, the demo flow step by step, must-haves and nice-to-haves, and the judging criteria.
2. .kiro/steering/tech.md (inclusion: always): the stack and versions, libraries we use, libraries we will NOT add without asking, how to run, test and build the app.
3. .kiro/steering/structure.md (inclusion: always): folder layout, naming conventions, where new code goes.
4. .kiro/steering/design.md with front matter "inclusion: fileMatch" and a fileMatchPattern matching our UI files: colours, fonts, spacing, component style, accessibility basics.
5. .kiro/steering/workflow.md (inclusion: always): my Phase 6 answers written as rules you must follow, including whether you may run terminal commands.
6. .kiro/agents/reviewer.md: a custom agent that can read code but cannot edit files or run commands. It reviews recent changes for bugs, security problems and anything that could break the demo, and replies with a short checklist.
7. README.md: the idea in two sentences, how to run it, and a "Demo script" section we fill in later.
8. If my team also uses other AI tools (Cursor, Claude Code, Copilot), an AGENTS.md in the project root that summarises the rules above in under 30 lines.

THEN PLAN THE WORK
- New project: create a requirements-first feature spec for the demo flow only, scoped to the time left minus 30 minutes for polish and demo prep. Tasks of 10–15 minutes each, ordered so the app runs after every task.
- Existing project: create a feature spec called "finish-for-demo" covering only what is missing or broken in the demo flow. List anything you would cut.

Finally, list every file you created with one line each, and stop. Do not start the first task until I say "go".
```

**Tip:** if your idea changes halfway, say "Update product.md and the spec: the demo flow is now …" instead of starting over.
