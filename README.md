# Teach Harness for Claude

A structured teaching methodology encoded for Claude. Works as **Claude Code global commands** (no extra setup) or as a full **Pi configuration** with graded quizzes, visual makers, and Obsidian logging.

## The methodology

Two principles drive every session:

1. **Unconditional truths first.** Lock in the rock-solid foundations before building anything on top. Facts that can be accepted at face value commit instantly; mid-level facts don't. Start from the ground.

2. **"How could I have discovered this?"** Make facts feel discovered, not decreed. Walk through the motivated path so every step has a visible reason to exist. Nothing appears from nowhere.

Every session runs **probe → plan → teach**: map the learner's current edge, design the dependency graph to their goal, build it one confirmed node at a time.

---

## Claude Code (global commands)

Install the teaching methodology as slash commands available in any Claude Code session:

```bash
# macOS / Linux
cp commands/teach.md ~/.claude/commands/teach.md
cp commands/visualize.md ~/.claude/commands/visualize.md

# Windows (PowerShell)
Copy-Item commands\teach.md $env:USERPROFILE\.claude\commands\teach.md
Copy-Item commands\visualize.md $env:USERPROFILE\.claude\commands\visualize.md
```

Create `~/.claude/commands/` first if it doesn't exist. Then start a new Claude Code session — `/teach` and `/visualize` appear in autocomplete.

**What they do:**

- `/teach` — runs the full probe → plan → teach methodology. Uses `AskUserQuestion` for quizzes and `WebSearch`/`WebFetch` for fact verification before teaching anything uncertain. Presents a Mermaid DAG plan before each lesson.
- `/visualize` — generates Mermaid or SVG diagrams inline as fenced code blocks. Mermaid renders natively on GitHub and in many editors; paste into [mermaid.live](https://mermaid.live) to render standalone.

---

## Pi (full system)

For the complete experience — graded quizzes with instant ✓/✗ feedback, render-and-verify diagram makers, Obsidian markdown logging, and a web researcher subagent — use this repo as a Pi configuration.

**Requirements:**
- [pi](https://github.com/earendil-works/pi)
- The `extensions/interactive-subagents/` directory in this repo replaces the external [pi-interactive-subagents](https://github.com/amosblomqvist/pi-interactive-subagents) dependency. Install it from `extensions/interactive-subagents/` — needed for the researcher and visual maker subagents (tmux only). Without it you still get the teaching skill; you lose the researcher and generated visuals.

**Install** from your learning project root:

```bash
git clone https://github.com/roro2006/Teach-Harness-for-Claude .pi
```

Then open pi in that directory. (Or copy the pieces you want into an existing project config.)

**Note on `ask-user-question`:** use the copy bundled here. If your setup already has an `ask-user-question` extension, replace it with this one — popups serialize through a shared UI lock that only works when it's the same implementation.

---

## What's in this repo

| Path | Description |
|---|---|
| `commands/teach.md` | Claude Code slash command — teaching methodology |
| `commands/visualize.md` | Claude Code slash command — diagram generation |
| `skills/teach/SKILL.md` | Pi skill — teaching philosophy and process (source of the commands above) |
| `skills/visualize/SKILL.md` | Pi skill — when and how to add visuals |
| `agents/researcher.md` | Pi subagent — web research and fact verification |
| `agents/mermaid-maker.md` | Pi subagent — renders Mermaid diagrams, verifies by visual inspection |
| `agents/svg-maker.md` | Pi subagent — renders SVG geometry, verifies by visual inspection |
| `extensions/ask-user-question.ts` | Pi extension — interactive question popups |
| `extensions/quiz.ts` | Pi extension — graded multiple-choice with ✓/✗ and explanations |
| `extensions/md-log.ts` | Pi extension — mirrors session to an Obsidian markdown file |
| `extensions/visual-tools/` | Pi extension — rendering tools used by the diagram maker subagents |
| `extensions/interactive-subagents/` | Pi extension — tmux subagent orchestration (enables researcher, mermaid-maker, svg-maker) |
| `agents/scout.md` | Pi subagent — fast read-only codebase recon |
| `agents/worker.md` | Pi subagent — general-purpose autonomous code assistant |

---

## Notes

The teaching skill is written for one learner. Edit the skill (or the commands) to fit how you learn best.

The Pi system works without subagents — the main session does the teaching. You lose the researcher (fact verification before teaching) and the generated visuals, but the core methodology still runs.
