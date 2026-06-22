# Working with CLAUDE.md
* [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices#write-an-effective-claude-md)
* [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills/tree/main/CLAUDE.md)


## The Golden Rules of File Management
* **Keep it under 200 lines**
  * Long files bloat the context window and dilute Claude's adherence to instructions
* **Avoid obvious guidance**
  * Delete generic rules like "write clean code" or things Claude can find via a quick grep
* **Leverage progressive disclosure**
  * Use `@path/to/file` pointers or directory-scoped `.claude/rules/` for complex sub-modules
* **Evolve it organically**
  * Do not guess rules upfront; add rigid rules whenever Claude makes a repeating mistake

## Example of file `CLAUDE.md`
```
## Project Overview

A web frontend application. Update this section with your stack, purpose, and entry points.

- **Stack**: React / TypeScript / Vite (update as needed)
- **Entry**: `src/main.tsx`
- **Styles**: Tailwind CSS
- **Package manager**: npm

---

## Common Commands

```bash
npm run dev        # Start dev server (localhost:5173)
npm run build      # Production build
npm run preview    # Preview production build
npm run lint       # Run ESLint
npm run test       # Run tests (Vitest)
```

---

## Model Selection (`/model`) 💡

Switch models based on task complexity — don't use Opus for simple work.

| Task | Model |
|---|---|
| Renaming, formatting, copy tweaks, simple CSS fixes | **Haiku** |
| Component work, single-file changes, writing tests | **Sonnet** |
| Multi-component refactors, architecture decisions, tricky bugs | **Opus** |

**Default workflow:**
- Start on **Sonnet** for most frontend tasks
- Drop to **Haiku** for repetitive or mechanical edits
- Escalate to **Opus** only when the problem is genuinely complex

---

## Context Window Management (`/clear`) 💡

After ~37 turns the conversation degrades — older context drops off and Claude loses track of decisions made earlier.

**Before running `/clear`:**
1. Paste a quick summary of what you're working on, or
2. Ask Claude to update `CONTEXT.md` with current task state

**`CONTEXT.md` template for handoffs:**

```md
## Current Task
[What you're building or fixing]

## What's Done
[Completed steps]

## Next Steps
[What still needs doing]

## Key Decisions
[Any choices made that Claude should remember]
```

Start the next session with: *"Read CONTEXT.md and continue where we left off."*

> **`CLAUDE.md`** = permanent project knowledge (committed to repo)
> **`CONTEXT.md`** = current task state (can be gitignored)

---

## Frontend Conventions

- Components in `src/components/`, pages in `src/pages/`
- File naming: `PascalCase.tsx` for components, `camelCase.ts` for utilities
- Prefer small, focused components — one responsibility per file
- Use CSS variables / Tailwind tokens for all colors and spacing, no hardcoded hex values
- All images and static assets go in `public/`
- Keep business logic out of components — extract to custom hooks in `src/hooks/`

---

## What Claude Should Know

- Don't change `package.json` dependencies without asking first
- Always check if a component already exists before creating a new one
- Prefer editing existing files over creating new ones
- When in doubt about scope, ask before making sweeping changes
- Run `npm run lint` after any significant code changes
```

### Example 2
```
# CLAUDE.md

## Project Context
Brief 1-2 sentence description of the app goals and target users.

## Tech Stack
- Frontend: [e.g., Next.js 15, Tailwind, shadcn/ui]
- Backend: [e.g., Node.js, Prisma, PostgreSQL]
- Avoid: [e.g., Do not install external component libraries or state managers]

## Core Commands
- Dev Server: `npm run dev`
- Run Tests: `npm run test` / `npm run test:watch`
- Code Quality: `npm run lint` && `npm run typecheck`
- Build Process: `npm run build`

## Strict Guidelines
- Architecture: Controllers must stay thin. Push database operations strictly into repositories.
- Error Handling: All async functions must pass exceptions down to the central error middleware.
- Test Driven: Every new feature addition MUST include a corresponding unit test file in `__tests__/`.
- Safety: Never output, modify, or interact with Git writing commands (`git commit`, `git push`) unless requested explicitly.

## Modular Rules Reference
- For deep API development rules, see: `docs/architecture/api-spec.md`
- For complex data schemas, see: `docs/architecture/db-schema.md`
```