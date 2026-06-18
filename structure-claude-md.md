---
name: structure-claude-md
description: Sets up an optimized CLAUDE.md hierarchy for any project to maximize Claude Code context window efficiency. Use this skill whenever a user wants to organize or restructure their CLAUDE.md, split a large CLAUDE.md into multiple files, set up lazy-loading context for Claude Code, optimize how Claude loads project context, or create a multi-file documentation structure for AI assistance. Trigger on phrases like "optimize CLAUDE.md", "structure my claude instructions", "split CLAUDE.md", "lazy load context", "set up claude context files", "restructure claude docs", or any time the user mentions CLAUDE.md organization, context window optimization for AI, or wants Claude Code to load project rules more efficiently.
---

# Structure CLAUDE.md — Hierarchical Context for Claude Code

## Why this structure matters

Claude Code **always** loads the root `CLAUDE.md` at every session start. If this file contains all project rules (backend, frontend, database, architecture…), context is wasted even when you only touch a single CSS file.

The solution: a hierarchy with selective loading.

| File | When it loads |
|------|---------------|
| `CLAUDE.md` (root) | Always — keep it under 50 lines |
| `backend/CLAUDE.md` | Only when Claude reads a file inside `backend/` |
| `frontend/CLAUDE.md` | Only when Claude reads a file inside `frontend/` |
| `.claude/rules/architecture.md` | Always (or scoped via `paths:` frontmatter) |

**Hard rule**: never use `@import` in the root `CLAUDE.md` — imports always load at startup, defeating the purpose of lazy loading.

---

## Step 1 — Audit the project

Read the existing `CLAUDE.md` if there is one. Then explore the structure:

- Backend/server directory (`backend/`, `server/`, `api/`, `src/server/`, `app/`, `cmd/`…)
- Frontend/client directory (`frontend/`, `client/`, `web/`, `src/`, `pages/`…)
- Main stack — detect from manifest files:
  - `package.json` → Node.js (check for `fastify`, `express`, `next`, `svelte`, `react`, `vue`…)
  - `pyproject.toml` / `requirements.txt` → Python (FastAPI, Django, Flask…)
  - `go.mod` → Go
  - `Cargo.toml` → Rust
  - `pom.xml` / `build.gradle` → Java/Kotlin
  - `Gemfile` → Ruby on Rails
- Existing `.claude/` directory
- Other significant subdirectories with their own rules (e.g. `infra/`, `scripts/`, `mobile/`, `packages/`)

Identify in the current `CLAUDE.md` what is universal (stays at root) vs. layer-specific (moves to a subdirectory).

---

## Step 2 — Create the hierarchy

### Root `CLAUDE.md` (≤ 50 lines, no `@import`)

Keep only:
- Project name + one-line description
- Philosophy / guiding principles (3–5 bullets max)
- Stack summary (one line per layer)
- Universal rules that apply everywhere (3–5 max)
- Pointers to specific context files

```markdown
# CLAUDE.md — [Project Name]

[One-line description]

## Philosophy
- [Principle 1]
- [Principle 2]

## Stack
- **Backend**: [tech]
- **Frontend**: [tech]
- **Infra**: [tech]

## Universal rules
- [Rule that applies across all layers]

## Layer-specific context (loaded per working directory)
- Backend rules → `backend/CLAUDE.md`
- Frontend rules → `frontend/CLAUDE.md`
- Architecture & conventions → `.claude/rules/architecture.md`

> When a new domain emerges, create its `.md` file and add a pointer here.
> Never use `@import` in this file — it would load everything on every session.
```

### Subdirectory `CLAUDE.md` files

For each detected layer, create a focused file (< 80 lines) covering:
- Patterns and idioms specific to this layer
- File/module conventions
- Frequent pitfalls to avoid
- Key abstractions (what modules/services do what)
- Existing routes/components/services (concise list)
- What NOT to do in this layer specifically

### `.claude/rules/architecture.md`

Create `.claude/` and `.claude/rules/` if absent. Cover:
- Role/permission model (if applicable)
- Data flow and visibility rules
- Anti-patterns that cross layers
- Infrastructure conventions
- What never to do, globally

Optional: add YAML frontmatter to scope loading to specific file patterns:
```yaml
---
paths:
  - "**/*.ts"
  - "**/*.js"
---
```

---

## Step 3 — Preserve all existing content

If a `CLAUDE.md` already exists:
1. Read it entirely before writing anything
2. Categorize each section: universal / backend / frontend / architecture
3. Move content to the right file — never discard without analysis
4. The new root file should look like a table of contents, not a copy of the old one

If subdirectory `CLAUDE.md` files already exist, read and integrate them rather than overwriting.

---

## Step 4 — Handle edge cases

**Monorepo** (multiple apps in one repo):
- Create a `CLAUDE.md` in each app's root directory
- Keep the repo root `CLAUDE.md` to only workspace-level conventions

**Single-directory project** (no clear backend/frontend split):
- Keep everything in root `CLAUDE.md` if it stays under 50 lines
- If it grows beyond that, create `.claude/rules/` for domain-specific docs

**Already has subdirectory CLAUDE.md files**:
- Read them all first
- Merge and reorganize rather than starting from scratch

---

## Step 5 — Summarize to the user

After creating the files, explain concisely:
1. Which files were created or modified
2. Which file loads when (one sentence per file)
3. What this concretely changes for the context window
4. How to extend the structure as the project grows

---

## Quality checklist

Before finishing:
- [ ] Root `CLAUDE.md` is under 50 lines
- [ ] No `@import` in root `CLAUDE.md`
- [ ] One subdirectory `CLAUDE.md` per major domain
- [ ] Each sub-file contains only rules relevant to its domain
- [ ] `.claude/rules/architecture.md` covers cross-layer conventions
- [ ] No content from the original `CLAUDE.md` has been lost
- [ ] Root file has a note reminding future Claude to create new `.md` files when new domains emerge
