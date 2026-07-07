# SETUP GUIDE — How to Actually Use This Skill Library

Plain-language guide. Pick the setup that matches where you run your AI. You do not need to understand every skill file to start — the system is built so the model picks the right one itself.

---

## The 30-second mental model

Think of the library as a **toolbox with a foreman**.

- The 22 numbered files (`01`–`22`) are **tools**. Each one is a recipe card: "here's exactly how to debug / plan / review / write tests, step by step, and here's when to stop and ask for help."
- `00_ROUTER.md` is the **foreman**. It looks at the task and says "this is a debugging job, grab tool 09" — and it interrupts the model mid-task if it's using the wrong tool ("you've tried the same fix twice, put down the hammer, go back to diagnosing").
- `README.md` is the **shop rules** everyone follows no matter which tool they hold: never make up facts, stop and ask when inputs are missing, always double-check work before handing it over.

The model only ever reads the shop rules + the foreman + the ONE tool it needs right now. That's the whole trick — it keeps the model focused instead of drowning it in instructions.

---

## Setup 1: Claude Code (recommended — 15 minutes)

**Best if:** you use Claude Code in your terminal or editor. This is the "it just works" option because Claude Code has a built-in skill system that auto-picks skills for you.

**Steps:**

1. In your project root, make a skills folder:
   ```bash
   mkdir -p .claude/skills
   ```
2. For each skill file, make a folder and drop the file in as `SKILL.md`:
   ```bash
   mkdir -p .claude/skills/debugging
   cp path/to/09_debugging.md .claude/skills/debugging/SKILL.md
   ```
3. Add a small header (called "frontmatter") to the very top of each `SKILL.md`. This header is how Claude Code knows *when* to grab this tool:
   ```yaml
   ---
   name: debugging
   description: Root-cause failures step by step. Use whenever a test fails, an error appears, behavior is unexpected, or the same fix has been tried twice. Do not use without an observed failure.
   ---
   ```
   Write the description like you're nagging: models under-use skills, so "use whenever X, Y, or Z" beats a polite one-liner.
4. Put the always-on rules in your project's `CLAUDE.md` (Claude Code reads this file every session automatically). Copy in the router's interrupt rules:
   ```md
   ## Skill discipline
   - Before showing me any generated code, run the self-verification skill. No exceptions.
   - Same fix attempted twice → stop, restart with the debugging skill from step 1.
   - Can't state what a piece of code does with evidence → run code-comprehension before editing it.
   - Request is ambiguous in a way that changes the outcome → ask me (max 3 questions, with options) before building.
   ```
5. Done. Work normally. Claude Code will pull the right skill when a task matches its description.

**What replaces the foreman:** Claude Code's own skill-triggering does most of the routing. The `CLAUDE.md` rules cover the mid-task interrupts that triggering can't.

---

## Setup 2: API / scripting a smaller model (30–60 min)

**Best if:** you're writing your own script that calls Claude (or another model) through the API — e.g., making Sonnet or Haiku do work for you automatically.

**The idea:** you play the foreman's assistant. The model gets the shop rules + foreman permanently; tools get handed to it one at a time.

**Steps:**

1. **System prompt** = contents of `README.md` + contents of `00_ROUTER.md`, pasted in full. This is permanent context.
2. **Give the model a way to load one tool at a time.** Two options:
   - *Simple:* your script watches the model's output. When it says "loading skill 09," your script appends the contents of `09_debugging.md` to the conversation.
   - *Cleaner:* define a tool/function called `load_skill(id)` that returns the file contents. The model calls it itself.
3. **Never paste all 22 files at once.** That defeats the design — the model gets confused and expensive. One skill (max two) in context at a time.
4. When a skill's HANDOFF says "go to skill 16," the model loads that next. Your script just keeps serving files.

**Rule of thumb:** if your script is under ~50 lines, you're doing it right. This setup is a file-server plus a loop.

---

## Setup 3: Chat window (Claude.ai, ChatGPT, whatever) — 2 minutes, clunkiest

**Best if:** quick testing, no code, or you want to feel out one skill before committing.

**Steps:**

1. First message: paste `README.md` + `00_ROUTER.md`, then say "follow this system; ask me to paste skill files when you need them."
2. When the model says "I need skill 03," paste that file.
3. That's it.

**Downsides:** you're the file server (manual pasting), and long chats will eventually push the early files out of the model's memory — re-paste the router if it starts freelancing.

---

## Setup 4: Single skill, standalone (30 seconds)

**Best if:** you don't want the whole system, just one behavior — e.g., "review this PR properly."

Every skill works alone. Paste just that one file + your task:

> *[paste 12_code_review.md]*
> "Follow this spec. Here's the diff: ..."

The skill will demand its REQUIRED INPUTS (e.g., code review wants the diff *and* what the change is supposed to do). If you didn't provide something, it stops and asks instead of guessing — that's intentional. Supply the missing piece and it proceeds.

**Most useful standalone skills:** 09 (debugging), 12 (code review), 03 (requirement clarification), 19 (decision-making), 21 (data extraction).

---

## Which setup should I pick?

| You are... | Use |
|---|---|
| Coding with Claude Code daily | Setup 1 |
| Building an automated agent / sub-agent system | Setup 2 |
| Just curious, want to poke at it | Setup 3 |
| Need one specific behavior, once | Setup 4 |

---

## The one thing people get wrong

Don't dump the entire library into context and hope. The system's whole design is **one foreman, one tool at a time**. More context ≠ better behavior — for smaller models it's usually worse. Trust the router.
