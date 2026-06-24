# Lucid

**Turn walls of AI-generated text into a clean, navigable HTML page you can actually read — and learn from.**

Lucid is a skill for Claude. When an answer would otherwise be a long, undifferentiated stream of prose, Lucid splits it into two surfaces: a tight summary in chat, and a polished, single-file HTML artifact that carries the full depth and doubles as study material. The artifact ships with a premium dark/white theme, color-coded diagrams, syntax-highlighted code, an auto-built on-this-page nav, and a built-in “make it stick” learning layer.

---

## Why

The information in a long AI reply is often correct, but it arrives with no hierarchy — nothing to anchor on, no way to tell the load-bearing idea from an aside. You end up re-reading it to follow it. Lucid fixes the *presentation*, not the substance:

- **Chat stays short** — a TL;DR plus the few takeaways that matter.
- **The artifact carries the depth** — headings, at-a-glance cards, collapsible detail, diagrams, and a learning layer — structured so you can glance, scan, or dig as you choose.

## Features

- **Dual output** — a concise chat summary alongside a full-depth, single-file HTML artifact (no build step, opens in any browser). It pulls fonts, code highlighting, and diagrams from CDNs, so it needs a connection on first open — and degrades gracefully without one (code shows unstyled, a diagram shows its source).
- **Premium theme, Dark + White** — monochrome canvas, hairline strokes, opacity-based text, a reader-facing theme switcher (remembered per page, and carried across pages in multi-page mode).
- **Auto on-this-page nav** — built from your headings with scrollspy whenever a page has three or more sections; floats as a side rail on wide screens. Nothing to maintain.
- **Multi-page mode** — for genuinely big topics, split into several linked Lucid pages with top tabs and prev/next navigation; the reader's theme follows them across pages.
- **Color-coded diagrams** — five theme-aware node classes (`accent`, `good`, `warn`, `bad`, `muted`) so a flow's structure reads at a glance, plus a **fullscreen-expand** button.
- **Real syntax highlighting** — a custom, theme-aware token palette (no more flat-grey code).
- **Highlighter marks** — `<mark>` renders as a highlighter swipe for the one phrase per section that matters.
- **Styled tables** — clean, theme-aware comparison tables, with horizontal scroll for wide ones.
- **UI mockups for design work** — browser and phone device frames you can place side by side to preview different UI views (states, breakpoints, or layout options), plus wireframe primitives to sketch a screen fast.
- **A learning layer** — every artifact includes a mental model, a common-pitfall callout, and self-check questions, turning a summary into something that sticks.
- **Components that just work** — stat cards (numeric or a qualitative-verdict variant), semantic callouts, collapsibles, a glossary, and self-check Q&A, all driven by CSS variables so both themes render correctly without per-artifact styling.

## Examples

See the [`examples/`](examples/) folder for real artifacts produced by the skill (open them in a browser and try the theme switcher, top-right):

| Example | What it shows |
| --- | --- |
| [`concept-oauth-pkce.html`](examples/concept-oauth-pkce.html) | A concept explanation with a sequence diagram and worked example |
| [`code-walkthrough-auth-middleware.html`](examples/code-walkthrough-auth-middleware.html) | A code walkthrough with syntax-highlighted snippets and a flow diagram |
| [`plan-extract-user-service.html`](examples/plan-extract-user-service.html) | A phased plan with color-coded steps |
| [`design-dashboard-nav-review.html`](examples/design-dashboard-nav-review.html) | A design review with side-by-side UI mockups (browser + phone) and a tradeoff table |

## Install

### Claude Code

Clone the repo and copy the skill folder into your personal skills directory:

```bash
git clone https://github.com/shivadharmi/lucid.git
mkdir -p ~/.claude/skills
cp -r lucid/lucid ~/.claude/skills/lucid
```

This puts `SKILL.md` at `~/.claude/skills/lucid/SKILL.md`. Run `/skills` in Claude Code to confirm it loaded — changes under `~/.claude/skills/` take effect in the current session, no restart needed. To scope it to a single project instead, copy into `<project>/.claude/skills/lucid/` and commit it with your repo.

One-liner (no full clone):

```bash
mkdir -p ~/.claude/skills/lucid && \
curl -sL https://github.com/shivadharmi/lucid/archive/refs/heads/main.tar.gz \
  | tar xz --strip-components=2 -C ~/.claude/skills/lucid lucid-main/lucid
```

### Claude Desktop

Skills run in the **desktop app** (not the browser) and require a paid plan (Pro, Max, Team, or Enterprise) with code execution enabled.

1. Download the packaged skill: **[`lucid.skill`](https://github.com/shivadharmi/lucid/raw/main/lucid.skill)** (if the upload dialog only accepts `.zip`, rename it to `lucid.zip`).
2. In Claude Desktop, open **Settings → Capabilities → Skills**, choose **Upload skill**, and select the file.
3. Claude reads `SKILL.md`, shows a summary, and adds it to your list. Toggle it **on**.

### Using it

Once installed, Lucid triggers on its own whenever a reply would be long or multi-part — explaining a concept, walking through code, laying out a plan — or when you ask explicitly (“make this an artifact”, “this is too much text”, “turn your last answer into a page I can study”).

## How it works

The skill is intentionally small and readable:

```
lucid/
├── SKILL.md                      # when to trigger + the workflow
├── assets/
│   └── template.html             # the single-file artifact shell (theme, components, JS)
├── references/
│   └── content-patterns.md       # how to structure concept / code / plan / digest pages
└── evals/
    └── evals.json                # test prompts used while developing the skill
```

Claude copies `assets/template.html`, fills in the content slots, and saves a single `.html` file. The template owns all the styling and behavior (theming, diagram rendering, syntax highlighting, fullscreen) through CSS variables, so artifacts stay consistent and the model spends its effort on *content*, not plumbing.

## Customization

Everything visual is a CSS variable at the top of `assets/template.html`. To re-theme, change the token values under `:root` (Dark) and `:root[data-theme="white"]` (White) — colors, spacing scale, radii, fonts. The diagram node palette and syntax-highlight colors are variables too. No framework, no build.

The two text fonts (Montserrat for body, Overpass for uppercase labels) load as webfonts; swap them in the `:root` font variables if you prefer a different pairing.

## Built with

Lucid relies on a few open-source dependencies, loaded from public CDNs only when needed:

- Mermaid for diagrams (MIT)
- highlight.js for code highlighting (BSD-3-Clause)
- Montserrat and Overpass fonts (SIL Open Font License)

## License

[MIT](LICENSE) © 2026 Siva Sankar Reddy Bogala. Do anything you like with it; attribution appreciated.
