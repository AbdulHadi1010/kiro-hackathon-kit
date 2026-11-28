# The 2-hour playbook

A simple plan that gets a working demo on stage. Times are from the start of the hackathon.

| Time | Do this | Prompt |
|---|---|---|
| 0:00 | Agree on the idea in one sentence. One person creates the repo, everyone clones it. | - |
| 0:05 | Run the Starter prompt and answer its questions together. | [01-starter](../prompts/01-starter.md) |
| 0:15 | Run the Vibe kit prompt. Decide on Command mode first. | [02-vibe-kit](../prompts/02-vibe-kit.md) |
| 0:20 | Read the spec's requirements as a team. Cut anything that isn't the demo flow. Approve. | - |
| 0:25 | Run tasks one at a time. Commit after each one that works. | - |
| 1:00 | Halfway check: is the demo flow working end to end, even if ugly? If not, cut scope now. | Cheat sheet: "Where are we?" |
| 1:30 | **Feature freeze.** Only fix bugs and polish the demo path. | Cheat sheet: "Make it look better" |
| 1:45 | Demo prep: sample data, demo script, practise twice. | Cheat sheet: "Demo prep" |
| 1:55 | Stop coding. Final commit and push. | - |

## Splitting the team (3–4 people)

- **Driver:** the only person running Kiro tasks on the main branch, so changes don't collide.
- **Reviewer:** reads each diff, runs the app, tests the flow.
- **Designer / storyteller:** owns design.md, the slides and the demo script.
- **Researcher:** looks up APIs and docs, and prepares sample data.

## Demo checklist

- [ ] The app starts from a fresh clone with the steps in README.md
- [ ] Sample data is loaded and looks realistic
- [ ] The main flow works three times in a row
- [ ] No API keys are visible on screen or in the repo
- [ ] You can explain the problem in one sentence before you click anything
- [ ] You know which feature you will NOT click

## Don't

- Paste API keys into chat or steering files
- Accept 40 changed files without reading them
- Switch frameworks after the first hour
- Argue with the AI for 20 minutes: start a fresh chat instead
- Demo a feature you haven't clicked through
