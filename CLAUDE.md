# CLAUDE.md

Guidance for **Claude Code** working in this repository.

## Read this first

The canonical, tool-agnostic project instructions live in **[AGENTS.md](./AGENTS.md)** —
tech stack, project structure, conventions, commands, and commit rules are all there.
Treat that file as the source of truth and read it before making changes. This file
only adds the Claude Code–specific workflow notes that don't belong in the shared guide.

If AGENTS.md and this file ever disagree, AGENTS.md wins — and that's a signal to fix
the drift.

## How to work in this repo

1. **Orient before editing.** For anything non-trivial, skim the relevant directory
   (`src/pages/`, `src/components/`, `src/content/`) so a new change matches the
   existing patterns rather than inventing a parallel one.
2. **Prefer the smallest change that works.** This is a small personal site, not a
   framework — resist over-engineering.
3. **Verify with a build.** After a change, run `npm run build` (and `npm run lint`
   if the script exists). Don't report a task complete on an unverified build.
4. **Recurring tasks have a skill.** Adding a new page or section is a common,
   convention-heavy task — use the project skill at
   `.claude/skills/new-page/SKILL.md` for it instead of improvising.

## Commits

- Commit incrementally as work progresses (see AGENTS.md) rather than one large
  commit at the end.
- **Do not add a "Co-Authored-By: Claude" (or similar agent co-author) trailer to
  commit messages.** Commits should be attributed to the user alone.

## Guardrails

- **Never commit secrets.** A static personal site shouldn't contain any. If you
  spot a key, token, or `.env` file staged for commit, stop and surface it.
- **Confirm before destructive edits.** Deleting content, rewriting a whole page, or
  changing the routing scheme should be confirmed first — these are hard to undo and
  easy to get wrong.
- **Don't add dependencies casually.** Flag the tradeoff before pulling in a package
  for something small.
- **Ask when genuinely ambiguous.** One short question beats a confident wrong guess
  on something the user cares about (design direction, which page, tone of copy).

## Handy commands

```bash
npm run dev       # local dev server, hot reload
npm run build     # production build — run before finishing
npm run preview   # preview the production build
```

See AGENTS.md for the full list and the project structure.
