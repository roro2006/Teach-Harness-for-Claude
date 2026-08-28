# Teach Harness for Claude

A structured teaching methodology encoded as Claude Code slash commands. Invoke `/teach` in any Claude Code session to get a tutor that maps where you are, designs the path to where you want to be, and builds it one confirmed step at a time.

## Setup

**1. Create the commands directory** (skip if it already exists):

```bash
# macOS / Linux
mkdir -p ~/.claude/commands

# Windows (PowerShell)
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\commands"
```

**2. Copy the commands:**

```bash
# macOS / Linux
cp commands/teach.md ~/.claude/commands/teach.md
cp commands/visualize.md ~/.claude/commands/visualize.md

# Windows (PowerShell)
Copy-Item commands\teach.md "$env:USERPROFILE\.claude\commands\teach.md"
Copy-Item commands\visualize.md "$env:USERPROFILE\.claude\commands\visualize.md"
```

**3. Start a new Claude Code session.** Type `/teach` or `/visualize` — they appear in autocomplete.

That's it. No extra dependencies, no configuration.

---

## Commands

### `/teach`

Runs a full teaching session using the probe → plan → teach methodology:

1. **Probe** — Claude quizzes you (via `AskUserQuestion`) to locate exactly where your understanding runs out across every strand the lesson will depend on. It binary-searches your edge: all-correct means the questions were too easy, so it escalates until something breaks. One wrong answer isn't enough — it probes around it to characterize the gap.

2. **Plan** — Claude uses `WebSearch` and `WebFetch` to verify the topic before designing anything, then builds a dependency graph from unconditional truths to your goal and presents it as a Mermaid DAG. You approve the plan before anything is taught.

3. **Teach** — Each node in the graph gets the same treatment: motivate why it's needed now, establish it (via Socratic quiz or direct narration), show how it connects to what's already solid, then quiz-check that it landed before building anything on top.

### `/visualize`

Adds a diagram to a lesson when structure or geometry makes something clearer than prose alone. Generates a fenced Mermaid or SVG code block inline. Mermaid renders natively on GitHub and in many editors; paste into [mermaid.live](https://mermaid.live) to render standalone.

Use it when the idea is a **structure or relationship** (dependencies, flows, sequences, hierarchies) or **spatial or geometric** (coordinate geometry, number lines, vectors, function shapes). Skip it when prose or an equation already carries the idea clearly.

---

## The methodology

Two principles drive every session. They are not tips — they are how the teaching works, every time.

**Principle 1 — Unconditional truths first.** The brain won't fully commit to a fact if something more fundamental might later contradict it. The fix: start from the ground. Lock in facts that can be accepted at face value — no caveats, no conditions — before building anything on top. These commit instantly because they're safe. Everything else is built up from them explicitly, so the learner sees each new fact resting on the foundation.

**Principle 2 — "How could I have discovered this?"** Facts feel arbitrary when there's no visible reason they had to be this way. The brain won't commit to arbitrary-feeling information. The fix: walk through the motivated discovery path — why this step, why this approach, what problem sends us here. Nothing appears from nowhere.

The goal of both principles is the same: turn a pile of disconnected facts into a connected dependency graph where each node is held in place by its edges. Understanding preserves knowledge; memorization doesn't.

---

## What's in this repo

| Path | Description |
|---|---|
| `commands/teach.md` | The `/teach` slash command |
| `commands/visualize.md` | The `/visualize` slash command |
| `skills/` | Source skill definitions (Pi format, used to author the commands) |
| `agents/` | Subagent definitions for the Pi version of the system |
| `extensions/` | Pi extensions (quiz UI, Obsidian logging, visual rendering, subagent orchestration) |
