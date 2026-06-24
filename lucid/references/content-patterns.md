# Content patterns

How to fill the template depending on what you're explaining, plus the patterns
that make an artifact *teach* instead of just inform. Read the section that
matches your situation — you don't need all of them.

## The one rule that matters most

Structure is the entire value of an artifact. If you take a wall of text and pour
it into a styled page with no hierarchy, you've changed the font and nothing else.
Before you write, decide what the reader's *path* through the page is: what they
see first (cards), what the spine of the explanation is (the headed sections),
and what they can safely skip or expand later (collapsible drops). A reader should
be able to get value at three depths — glance, scan, dig — and choose their own.

## Tailoring by content type

### Explaining a concept or how/why something works

- **Cards:** the definition in one phrase, the one-sentence "why it matters," and
  the single most surprising or load-bearing fact.
- **Spine:** start from the reader's likely mental starting point and move toward
  the new idea. Lead each section with the point, then support it.
- **Diagram:** use one when the concept has parts that relate (a pipeline, a
  hierarchy, a cycle, a state machine). Skip it for purely verbal ideas.
- **Learning layer:** the analogy is doing the heavy lifting here — spend effort
  on a mental model that's genuinely apt. Add a "you might think X, but actually
  Y" to clear the common misconception.

### Walking through code or describing what changed

- **Cards:** files touched, net lines / functions affected, the one-line "what
  this change does," and risk level if relevant.
- **Spine:** go in the order a reader would trace execution, not the order you
  happened to write things. For each unit, say *what it does and why* before
  showing the snippet.
- **Code blocks:** keep snippets short and load-bearing. Put long or
  tangential code inside a `<details class="drop">` so the page stays scannable.
- **Diagram:** a sequence diagram for call flow, or a flowchart for branching
  logic, often replaces several paragraphs of "then it calls...".
- **Learning layer:** name the *pattern* at work (e.g. "this is a guard clause,"
  "this is dependency injection") so the reader recognizes it next time. Pitfall
  box for the bug that was being fixed or the gotcha in the approach.

### Laying out a plan or architecture

- **Cards:** number of phases/steps, rough effort or timeline, the key
  dependency or risk, the success criterion.
- **Spine:** one section per phase or component. State the goal of each before
  the detail.
- **Diagram:** almost always worth it — a flowchart of the sequence, or a graph
  of how components talk. This is where diagrams earn the most.
- **Learning layer:** make the *tradeoffs* explicit — why this approach over the
  obvious alternative. A pitfall box for the most likely failure mode.

### General digest of a long answer

- **Cards:** the 3–5 things the reader must walk away with, full stop.
- **Spine:** group the original content into themes and give each a heading.
  Ruthlessly cut filler; the artifact is allowed to be tighter than the prose.
- **Learning layer:** even here, end with one "so what" — the takeaway that ties
  it together — so the page has a point of view, not just organized fragments.

## Making it teach (the learning layer)

The user specifically wants these artifacts to work as study material. A summary
tells you what; study material gives you something to *hold onto*. Reach for:

- **A mental model / analogy.** The best single thing you can give a learner is a
  correct picture they can reason from. Make it apt, not cute.
- **Why, not just what.** Every "do X" is more memorable paired with "because Y."
  Causation is what makes facts stick and lets the reader generalize.
- **A worked example.** One concrete instance traced end to end beats three
  abstract descriptions.
- **Anticipate the misconception.** "You might expect X; here's why it's actually
  Y" pre-empts the exact confusion the reader is likely carrying.
- **Self-check questions.** A couple of `.qa` blocks let the reader test whether
  it landed. Make them probe understanding, not recall of a single word.

Don't bolt all of these on mechanically. Pick the two or three that genuinely
help for this topic. A forced analogy is worse than none.

## Mermaid quick reference

The template wires up Mermaid and re-themes it with the light/dark toggle. You
just write the diagram inside the `<div class="mermaid">` that sits within the
`<div class="diagram">` frame. Keep both wrappers — the outer `.diagram` gives the
figure its border, padding, and centering. Common forms:

**Flowchart (decisions, pipelines, plans):**
```
flowchart TD
    A[Request comes in] --> B{Authenticated?}
    B -->|no| C[Return 401]
    B -->|yes| D[Process]
    D --> E[Return result]
```

**Sequence (call flow between parts):**
```
sequenceDiagram
    Client->>API: POST /login
    API->>DB: lookup user
    DB-->>API: user record
    API-->>Client: JWT token
```

**Tree / hierarchy (structure, breakdowns):**
```
flowchart TD
    Root --> A[Part A]
    Root --> B[Part B]
    B --> B1[Detail]
    B --> B2[Detail]
```

Keep node labels short. If a diagram needs more than ~10 nodes to be honest, it's
usually two diagrams or a diagram plus a list. A diagram that just restates one
sentence isn't pulling its weight — cut it.

**Color-coding nodes.** The template supplies five theme-aware node classes —
`accent`, `good`, `warn`, `bad`, `muted` — that recolor correctly in both Dark
and White (you don't define the colors; just apply the class). Use them to make a
diagram's structure legible at a glance: the happy path in `good`, a failure or
risky step in `bad`, a decision or key step in `accent`, a caution in `warn`,
background/secondary nodes in `muted`. Apply with `:::class` on a node or a
`class` line:

```
flowchart TD
    A[Request] --> B{Authenticated?}
    B -->|no| C[Return 401]:::bad
    B -->|yes| D[Process]:::good
    D --> E[Return result]:::accent
    class B accent
```

Don't color every node — colour carries meaning only when it's selective. A flow
where everything is `accent` reads the same as no color at all.

## Emphasis and code

**Highlight key phrases** with `<mark>` — it renders as a highlighter-style
swipe (themed for Dark and White). Reserve it for the one phrase per section a
reader should not miss; like color in diagrams, highlighting only works when it's
rare. Example: `the verifier <mark>never travels over the network</mark>, only its
hash does.`

**Code gets real syntax highlighting**, so always tag the language on a fenced
block (` ```js `, ` ```python `, ` ```sql `) — that's what lets keywords, strings,
and comments take on color instead of flat grey. Keep snippets short and
load-bearing; push long listings into a `<details class="drop">`.

## Tables

Plain Markdown or HTML tables are styled automatically — an uppercase header row,
hairline separators, subtle zebra striping, themed for both Dark and White. Use a
table for a genuine comparison (options, tradeoffs, before/after, specs), not as a
layout hack. If it's wide, wrap it so it scrolls instead of breaking the page:

```
<div class="table-wrap">
<table> ... </table>
</div>
```

Add `class="plain"` to drop the zebra striping. Keep cells terse — a table earns
its place when the reader can scan a column and compare.

## UI mockups (design work)

When the topic is design — a screen, a flow, a component, a before/after, or
comparing layout options — don't describe the UI in prose; *show* it. The template
has lightweight device frames you can place side by side to preview different
views. Reach for these on any design-related task.

Building blocks:

- `<div class="mockups">` — a responsive grid; drop several `<figure class="mock">`
  inside to compare views, each with a `<figcaption>` label.
- `<div class="frame browser">` — a browser window (traffic-light dots + URL bar).
- `<div class="frame phone">` — a phone bezel; start its screen with `<div class="notch"></div>`.
- `<div class="screen">` — the preview canvas inside a frame. Light by default; add
  `class="screen dark"` for a dark-mode UI.
- Wireframe primitives to sketch fast: `.ui-bar`, `.ui-pad`, `.ui-row`, `.ui-col`,
  `.ui-title`, `.ui-muted`, `.ui-block` (skeleton bar — set width inline),
  `.ui-card`, `.ui-input`, `.ui-btn` (+`.ghost`), `.ui-chip`, `.ui-avatar`,
  `.ui-divider`.

Example — two browser views side by side (default vs. empty state):

```
<div class="mockups">
  <figure class="mock">
    <div class="frame browser">
      <div class="bar"><span class="dot"></span><span class="dot"></span><span class="dot"></span><span class="url">app.example.com/dashboard</span></div>
      <div class="screen">
        <div class="ui-bar"><span class="ui-avatar"></span><strong class="ui-title">Dashboard</strong><span style="flex:1"></span><span class="ui-btn">New</span></div>
        <div class="ui-pad ui-col">
          <div class="ui-card ui-col"><span class="ui-title">Revenue</span><span class="ui-muted">$48,210 this month</span><div class="ui-block" style="width:80%"></div></div>
          <div class="ui-row"><span class="ui-chip">All</span><span class="ui-chip">Open</span><span class="ui-chip">Closed</span></div>
        </div>
      </div>
    </div>
    <figcaption>Default</figcaption>
  </figure>

  <figure class="mock">
    <div class="frame browser">
      <div class="bar"><span class="dot"></span><span class="dot"></span><span class="dot"></span><span class="url">app.example.com/dashboard</span></div>
      <div class="screen">
        <div class="ui-bar"><span class="ui-avatar"></span><strong class="ui-title">Dashboard</strong></div>
        <div class="ui-pad ui-col" style="align-items:center; text-align:center; padding-top:40px;">
          <div class="ui-block" style="width:48px; height:48px; border-radius:50%"></div>
          <span class="ui-title">No data yet</span>
          <span class="ui-muted">Connect a source to get started.</span>
          <span class="ui-btn">Connect</span>
        </div>
      </div>
    </div>
    <figcaption>Empty state</figcaption>
  </figure>
</div>
```

A phone view works the same way:
`<div class="frame phone"><div class="notch"></div><div class="screen"> ... </div></div>`.

Keep mockups schematic — they communicate layout, hierarchy, and state, not
pixel-perfect visuals. Side-by-side frames are the point: show the *difference*
between views (states, breakpoints, or design options), not one screen in
isolation.

## Length and restraint

The artifact should be *complete* but not padded. It's fine — good, even — for it
to be shorter and denser than the prose answer would have been, because structure
lets you drop the connective filler ("now that we've covered X, let's turn to Y")
that prose needs and a structured page doesn't. Every section should justify its
place. When in doubt, push detail into a collapsible drop rather than cutting it
or letting it bloat the main spine.
