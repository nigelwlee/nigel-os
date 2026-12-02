# Component & Design References

> Tools for better-looking UI and for stripping out the tells that make work look AI-made.
> Two kinds live here: **skills/tools you run** (Hallmark, Hairline, 21st.dev MCP, UnslopAI)
> and **sources you borrow from** (21st.dev gallery, shadcn/ui, Astryx). For the second kind,
> port the *idea* into the project's real stack — see [[../skills/stack-matching.md]] first.
>
> Last checked: 2026-12-03. Tools change fast — re-check an entry before relying on its
> install line or pricing.

---

## Which one when

| Situation | Use |
|---|---|
| Building a new page/site, or an existing page looks AI-generated | **Hallmark** — run its `sloplint` before calling it done |
| Need a diagram, hero illustration or animated figure | **Hairline** |
| React project, want a real component or inspiration instead of drafting from scratch | **21st.dev MCP** (not React? browse the gallery and port the idea) |
| Starting a new React 19 app that needs a whole consistent design system | **Astryx** |
| Customer-facing copy (landing page, emails, README) reads like AI wrote it | **UnslopAI** |
| Want to see how a standard component should behave | **shadcn/ui** |

---

## Hallmark — anti-AI-slop design skill

[usehallmark.com](https://www.usehallmark.com) · [nutlope/hallmark](https://github.com/nutlope/hallmark) · free, MIT

A design skill for Claude Code / Codex / Cursor. Designs before coding, offers themes from
a catalog of fifty (or "custom"), asks for real material instead of inventing it, and lints
the result in a browser against common AI-design tells (eyebrow above every heading,
tracked-caps labels, one coloured word in a headline, generic email sign-up at the end, etc.).
Output is self-contained HTML/CSS.

```
npx skills add nutlope/hallmark -g        # -g = every project; omit for current project only
/hallmark <prompt>                        # new page
/hallmark audit <path>                    # report only, changes nothing
/hallmark redesign <path>                 # rebuild, keeps content + wiring
node ~/.claude/skills/hallmark/scripts/sloplint.mjs <file-or-dir> --render   # lint any page
```

`--render` checks need `npm i -g puppeteer-core` and Chrome; static checks run without them.

**Rule:** on an existing project, start with `audit`, not a build or redesign. It emits plain
HTML/CSS, so on a framework project treat its output as the design to port, not files to drop in.

## Hairline — animated line figures

[hairline.lucasmarkes.com/skills](https://hairline.lucasmarkes.com/skills) · [lucasmarkes/hairline](https://github.com/lucasmarkes/hairline) · free, MIT

Two skills that draw isometric line figures that react to the pointer, as one
dependency-free HTML file. Good for hero illustrations, explainer diagrams, "how it works"
visuals — the spots where AI pages otherwise get a stock gradient blob.

```
npx skills add lucasmarkes/hairline
/hairline-create <idea>         # e.g. /hairline-create a sales funnel
/hairline-adopt <file.svg>      # start from an existing SVG
```

**Rule:** figures and diagrams only — it does not design pages or UI. Needs Node for its checks.

## 21st.dev — component gallery + MCP

[21st.dev](https://21st.dev) · [21st.dev/mcp](https://21st.dev/mcp) · freemium

Community React/Tailwind/shadcn component catalog (12k+). Good for interesting interaction
patterns (gradient sweeps, hover effects, animated backgrounds, layout ideas). The MCP
server (formerly "Magic MCP") lets the agent `search` components, `get_inspiration` matched
to the project, `search_logo`, and pull code — so it starts from vetted components instead
of drafting generic ones. Search is free; `get_component` and `generate` are paid.

```
npx @21st-dev/cli@latest init --client claude    # add --write to write the config
```

Needs an API key from 21st.dev/mcp.

**Rule:** the API key stays in local MCP config — never commit it. Only run
`npx shadcn add ...` if the project is already React + Tailwind + shadcn; otherwise browse for
the *effect* and port the CSS/JS logic into the real stack.

## Astryx — Meta's open-source design system

[astryx.atmeta.com](https://astryx.atmeta.com) · [meta/astryx](https://github.com/meta/astryx) · free, MIT · beta

React 19 + StyleX design system: 190+ components, templates, 7 themes (neutral, butter,
chocolate, gothic, matcha, stone, y2k). Built to be agent-ready — its CLI writes agent docs
and can serve its commands as an MCP server (`astryx mcp`). Good when a new app needs one
coherent system from day one rather than a pile of one-off components.

```
npm install @astryxdesign/core @stylexjs/stylex @astryxdesign/theme-neutral @astryxdesign/cli
npx @astryxdesign/cli init
```

**Rule:** new React 19 projects only — don't bolt it onto an app that already has a design
system or a different stack. `init` writes AGENTS.md / CLAUDE.md, so check for existing ones
first. It's beta: expect breaking changes.

## UnslopAI — remove AI tells from writing

[unslopai.com](https://unslopai.com) · paid SaaS

Rewrites prose so it stops reading as AI-generated. Copy only — nothing to do with visual
design. Free tier is 5 rewrites; MCP and API access need the Pro plan (~$29/mo as of
2026-12-03). Also has a Chrome extension.

**Rule:** use it on customer-facing copy before shipping, by pasting into the web app. Only
wire up the MCP if you're on Pro — don't add a paid dependency to a project for it.

## shadcn/ui

The component system many 21st.dev snippets are built on. A great reference for how a
component should behave and look — not an automatic dependency.

---

## Adding to this file

When Nigel mentions a new source, add it with: what it's good for, how to install/use it,
the one rule for using it without dragging in a mismatched stack or side effect, and a line
in the "Which one when" table. Check the source first — don't add it from its name alone.
