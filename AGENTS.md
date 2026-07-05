# AGENTS.md

> Canonical instructions for any AI coding agent (Claude Code, Cursor, Copilot, etc.)
> working in this repository. This is the **single source of truth** — other agent
> config files (e.g. `CLAUDE.md`) should point here rather than duplicate it.

## Project overview

This is the personal website / portfolio for **[Your Name]** (`bkim3164`).
It is a static, content-first site: a small number of hand-crafted pages plus a
blog fed by Markdown. The priorities, in order, are:

1. **Fast** — ships almost no JavaScript; pages should be usable on a slow phone.
2. **Readable** — content and typography come first; effects are secondary.
3. **Low-maintenance** — adding a page or a post should not require touching build config.

Keep changes small and reversible. When in doubt, prefer the simpler option.

## Tech stack

| Concern        | Choice                        | Notes |
|----------------|-------------------------------|-------|
| Framework      | [Astro](https://astro.build)  | Static output, island architecture. |
| Language       | TypeScript                    | `strict` mode on. |
| Styling        | Tailwind CSS                  | Utility-first; global tokens in `src/styles/global.css`. |
| Content        | Astro Content Collections     | Blog posts as Markdown/MDX in `src/content/`. |
| Package manager| npm                           | `package-lock.json` is committed. |
| Deploy target  | Static host (Netlify / Vercel / GitHub Pages) | Output is a plain `dist/` folder. |

> If the stack is ever swapped, update this table **and** the structure section below,
> then re-verify the commands.

## Getting started

```bash
npm install          # install dependencies
npm run dev          # local dev server with hot reload (http://localhost:4321)
npm run build        # production build into dist/
npm run preview      # serve the production build locally
```

If a `lint`/`format`/`test` script exists in `package.json`, run it before finishing a change:

```bash
npm run lint         # if present
npm run format       # if present
```

Always run `npm run build` before declaring a change done — a broken build is the
one failure mode that reaches the live site.

## Project structure

```
personal-website/
├── public/              # static assets served as-is (favicon.svg, resume.pdf)
├── src/
│   ├── components/      # reusable .astro components
│   │   ├── Nav.astro            # sticky top nav
│   │   ├── Footer.astro         # contact section + footer
│   │   ├── SectionHeading.astro # numbered section headers (02 / EXPERIENCE)
│   │   ├── ExperienceItem.astro # one job entry
│   │   └── ProjectCard.astro    # chess-piece-styled project tile
│   ├── layouts/
│   │   └── BaseLayout.astro     # html shell: meta, nav, footer
│   ├── pages/           # file-based routing — each file = a route
│   │   └── index.astro          # /  (one-page portfolio)
│   └── styles/
│       └── global.css   # Tailwind entry + design tokens (green-felt theme)
├── astro.config.mjs
├── tsconfig.json
├── package.json
├── AGENTS.md            # this file
└── CLAUDE.md            # Claude Code pointer to this file
```

**Design language.** The site is deliberately all-monospace on a dark "tournament
board" theme (board-green + phosphor-mint accent), with chess-piece motifs as the
only decoration — each project tile is a piece on a square (♞ f3, ♜ d1, ...).
Design tokens (`--color-accent`, `--color-line`, etc.) live in
`src/styles/global.css`; use those, not raw hex.

**Planned, not yet built:** a blog via Astro Content Collections
(`src/content/blog/` + `src/content/config.ts`) and an `/about` page. When adding
the blog, update this tree.

## Conventions

**Routing.** Routes are files under `src/pages/`. Do not invent a custom router.
A new top-level page = a new `.astro` file there. A new blog post = a new Markdown
file in `src/content/blog/`, never a new page file.

**Components.** One component per file, PascalCase filename (`PostCard.astro`).
Keep components presentational; fetch/derive data in the page or layout and pass it
down via props. Don't reach for a client-side framework (React/Vue/Svelte islands)
unless a piece of UI genuinely needs interactivity — static `.astro` is the default.

**Styling.** Tailwind utility classes in markup. Reusable color/spacing/typography
values live as tokens in `src/styles/global.css` — reference tokens instead of
hard-coding hex values in dozens of places. No separate per-component CSS files
unless a component has genuinely complex styles.

**TypeScript.** `strict` stays on. No `any` without a comment explaining why.
Type component props explicitly.

**Content frontmatter.** Every blog post validates against the schema in
`src/content/config.ts`. If you add a field to posts, update that schema in the
same change so the build enforces it.

**Accessibility & SEO.** Every page sets a `<title>` and meta description (via the
layout). Images need meaningful `alt` text. Use semantic elements (`<nav>`, `<main>`,
`<article>`) over `<div>` soup.

**Assets.** Files that must keep a stable URL (favicon, downloadable résumé) go in
`public/`. Images used inside content go through Astro's image handling where possible
so they get optimized.

## Do / Don't

**Do**
- Match the style of surrounding code before introducing a new pattern.
- Keep pull requests focused on one thing.
- Update this file when you change the stack, structure, or a core convention.
- Prefer editing an existing component over creating a near-duplicate.

**Don't**
- Commit secrets, API keys, tokens, or `.env` files. There should be no secrets in
  a static personal site; if one appears, stop and flag it.
- Add a dependency for something a few lines of code would solve.
- Hard-code the production domain in many places — centralize it in config.
- Delete or rewrite content pages wholesale without confirming intent first.

## Commit & PR conventions

- Use [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`,
  `chore:`, `docs:`, `style:`, `refactor:`.
  - Example: `feat(blog): add reading-time estimate to post cards`
- Keep the subject line under ~72 chars, imperative mood ("add", not "added").
- One logical change per commit where practical.
- **Commit incrementally.** Don't batch an entire feature or page into one giant
  commit — split work into small, logically complete commits as you go (e.g. schema
  change, then component, then page wiring), each one buildable on its own where
  possible.
- Before opening a PR: `npm run build` passes, and any lint/format script is clean.

## When you're unsure

If a request is ambiguous (which page, what content, a design decision with no clear
right answer), ask a short clarifying question rather than guessing on something hard
to undo. For low-stakes, reversible choices, pick a sensible default and note it.
