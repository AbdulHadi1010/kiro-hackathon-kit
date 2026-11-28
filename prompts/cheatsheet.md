# Cheat sheet: prompts for the moments that always happen

Copy the one you need into Kiro chat. Each works on its own.

## "Where are we?"

```text
Give me a status in under 10 lines: what works, what is half-done, what is broken, and the next 3 tasks from the spec. Check the code, don't guess.
```

## Stuck in a loop

```text
Stop. Summarise in 5 bullets what we tried, what failed and why. Then give me two different approaches with their trade-offs, and wait for me to choose.
```

## Something is broken

Start a **Bugfix spec** (Kiro panel › Specs › + › Bugfix), then paste and edit the first line:

```text
The Save button does nothing and the browser console shows an error.
Find the root cause and explain it in two sentences before changing any code. Fix only that, add a test that would have caught it, and keep everything else working.
```

## Explain this code to me

```text
Explain #file in plain English for a beginner: what it does, how data flows through it, and the one thing most likely to break. Don't change anything.
```

## Add one small feature without a full spec

```text
Add this feature: a "Clear all" button on the task list that asks for confirmation first.
Show me your plan in 3 bullets and the files you will touch, then wait for my go-ahead.
```

## Change the plan (pivot)

```text
We're changing direction: the demo flow is now "a user uploads a photo and gets a recipe".
Update product.md and the spec to match. Mark tasks that no longer apply as cancelled instead of deleting them, and tell me what existing code we can reuse.
```

## Review before you commit

Switch to the **reviewer** agent (created by the Starter prompt), then paste:

```text
Review #git diff for bugs, security problems and anything that could break the demo. Reply with a short checklist, most serious first.
```

## Make it look better (without chaos)

```text
Improve the look of the main page using only the rules in design.md. Don't add new libraries or fonts. Change one section at a time and show me after each.
```

## Demo prep (at 1:45)

```text
Prepare the demo: add realistic sample data, check the main flow works from a fresh start, write a 60-second demo script with the exact clicks, and list anything still broken so we can avoid it on stage. Update the "Demo script" section in README.md.
```

## Write the commit message

```text
Write a one-line commit message for #git diff in the imperative mood, under 70 characters.
```
