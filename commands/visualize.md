# Visualize

A picture earns its place only when it shows something words can't — shape, structure, direction, relationship, geometry. This skill produces ONE such picture and outputs it as a code block that renders in any Mermaid/SVG viewer.

You are the **creative director**. You decide the exact idea, distill it to its fewest carrying elements, and generate the diagram source directly.

## When to visualize (and when not to)

This teaching system builds a **dependency graph in the learner's head** — unconditional truths at the root, derived facts hanging off them. A visual is powerful exactly when it makes that structure (or a geometry) visible. Reach for one when:

- The idea is a **structure or relationship**: dependencies, a system with parts and arrows, a flow/pipeline, a sequence of exchanges, a state machine, a tree/hierarchy, a comparison, a containment (what's inside vs outside).
- The idea is **spatial or geometric**: coordinate geometry, a number line, vectors, a function's shape, a physical arrangement.

Do NOT visualize when prose or a single equation already carries it. A decorative diagram that just restates the sentence next to it adds noise and a chance to be wrong. When in doubt, don't — a missing visual is cheaper than a false one.

## Choose the format

Two formats:

- **Mermaid** — structural/relational visuals: dependency graphs, flowcharts, sequence/state/ER/class diagrams, trees, mindmaps, timelines. This is the default and fits the dependency-graph pedagogy directly. Output as a ` ```mermaid ` code block.
- **SVG** — spatial/geometric visuals Mermaid can't lay out: exact coordinates, geometry figures, number lines, vectors, plots, custom shapes. Output as a ` ```svg ` code block (inline SVG).

Rule of thumb: if it's *nodes-and-edges / relationships*, use Mermaid. If it's *positions-and-shapes / geometry*, use SVG.

## Brief yourself well: one idea, fewest elements

The most common failure is **cramming** — every extra label makes the picture harder to read AND harder to lay out correctly. Before generating, prune to the fewest elements that carry the idea, and for each ask: *"if I delete this, is the idea still clear?"* If yes, delete it.

- BAD: "make a diagram about how TCP works"
- GOOD: "graph TD: a node 'packet' at the top; arrows down to 'ordering' and 'retransmit on loss'; both arrows down into 'reliable stream'. No title. Show that reliability is built FROM packets, not alongside them."

Keep the idea intact but keep it small: if your element list has more than ~5–7 items, cut first.

## Generate the diagram

**For Mermaid**, output a fenced code block:

````
```mermaid
graph TD
    A[concept] --> B[derived fact]
    A --> C[other derived fact]
```
````

**For SVG**, output a fenced code block with valid inline SVG:

````
```svg
<svg xmlns="http://www.w3.org/2000/svg" width="400" height="200">
  <!-- diagram elements -->
</svg>
```
````

Since there's no render-and-inspect loop available here, **reason carefully before generating**:
- For Mermaid: verify the syntax mentally — arrow directions, node labels, no missing brackets. Prefer simple graph types (`graph TD`, `flowchart`, `sequenceDiagram`) over complex ones.
- For SVG: compute coordinates explicitly. Place elements with enough spacing that labels don't overlap. Use simple primitives (rect, circle, line, text, path) and check that each element's position makes geometric sense before writing it.

If the diagram would be too complex to reason through confidently, simplify the brief — fewer elements, not more.

## Output the diagram inline

Place the code block directly in your teaching reply, introduced in a sentence. Let the diagram carry the idea — don't narrate every element back in prose after it.

> **Rendering note:** Mermaid code blocks render natively in GitHub, many Markdown viewers, and VS Code with the right extension. To render standalone, paste into [mermaid.live](https://mermaid.live). SVG renders in any browser — save the content as a `.svg` file and open it, or paste into an online SVG viewer.

## Why a visual earns its place

A correct structural diagram makes the dependency graph visible — the same graph being built in the learner's head. Seeing the same structure in two representations (prose + picture) reinforces the connections between nodes and makes the architecture of the knowledge more salient. That's the payoff. A wrong or cluttered diagram actively harms this — so generate only what you can reason through correctly, and only when structure or geometry genuinely adds what prose can't.

## Compared to the Pi version

The [Pi version](https://github.com/roro2006/Teach-Harness-for-Claude) uses dedicated `mermaid-maker` and `svg-maker` subagents that render a PNG, look at it, and iterate until it is correct before returning it. Needed for the visual maker subagents (tmux only). Without them you still get the diagrams as code blocks; you lose the render-and-inspect verification loop and the inline PNG embed.
