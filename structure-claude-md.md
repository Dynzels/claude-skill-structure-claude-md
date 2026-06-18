---
name: structure-claude-md
description: Sets up an optimized CLAUDE.md hierarchy for any project to maximize Claude Code context window efficiency. Use this skill whenever a user wants to organize or restructure their CLAUDE.md, split a large CLAUDE.md into multiple files, set up lazy-loading context for Claude Code, optimize how Claude loads project context, or create a multi-file documentation structure for AI assistance. Trigger on phrases like "optimize CLAUDE.md", "structure my claude instructions", "split CLAUDE.md", "lazy load context", "set up claude context files", "restructure claude docs", "path-scoped rules", "feature context", "optimise mon CLAUDE.md", "structure mes instructions claude", "contexte par feature", or any time the user mentions CLAUDE.md organization, context window optimization for AI, or wants Claude Code to load project rules more efficiently.
---

# Structure CLAUDE.md — Hierarchical Context for Claude Code

## Why this structure matters

Claude Code **always** loads the root `CLAUDE.md` at every session start. If this file contains all project rules (backend, frontend, database, architecture…), context is wasted even when you only touch a single CSS file.

The solution: a hierarchy with selective loading.

| File | When it loads |
|------|---------------|
| `CLAUDE.md` (root) | Always — keep under 50 lines |
| `backend/CLAUDE.md` | When Claude reads any file in `backend/` |
| `frontend/CLAUDE.md` | When Claude reads any file in `frontend/` |
| `.claude/rules/*.md` (no frontmatter) | Always — reserve for cross-cutting rules only |
| `.claude/rules/*.md` (with `globs:` frontmatter) | Only when Claude reads matching files — use for feature-specific rules |

**Three loading tiers, in practice:**
- **Always** → root + `.claude/rules/` files without frontmatter. Use sparingly: global anti-patterns, architecture conventions, role model.
- **Directory-lazy** → subdirectory `CLAUDE.md` files. Load only when working in that layer.
- **Path-lazy** → `.claude/rules/` files with `globs:` frontmatter. Load only when working on a specific feature or domain.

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

### `.claude/rules/` — two loading modes

**Always-loading** (no frontmatter): for rules that apply to every task, regardless of which file is being edited.
Create `architecture.md` here. Cover:
- Role/permission model (if applicable)
- Data flow and visibility rules
- Anti-patterns that cross layers
- Infrastructure conventions
- What never to do, globally

**Path-scoped** (with `globs:` frontmatter): for rules relevant to a specific feature or domain.
Create one file per domain when that domain has its own non-obvious conventions.

```yaml
---
globs:
  - "**/search/**"
---
# Search rules
...
```

> **Syntax note:** use `globs:` (not `paths:` — documented but unreliable per [Anthropic issue #17204](https://github.com/anthropics/claude-code/issues/17204)). Patterns starting with `*` or `{` must be quoted in YAML. Path-scoped rules only work at **project level** (`.claude/rules/`) — files in `~/.claude/rules/` with `globs:` are silently ignored.

**Decision rule:** if a rule file would be useful for less than ~30% of typical tasks → scope it with `globs:`. If it contains global invariants or anti-patterns → keep it always-loading.

If the project has meaningful dev commands or environment variables, also create `setup.md` (no frontmatter) — small, universally useful at session start.

### Extending the hierarchy during active development

While working on a feature, if you notice:
- A pattern or constraint specific to a domain that doesn't exist in any rule file yet
- A root or layer file approaching its line limit
- A new significant module, layer, or subdirectory with its own conventions

→ **Proactively suggest** creating a new scoped file rather than expanding an existing one. Name the file and its `globs:` scope in the suggestion. Do not wait to be asked.

Examples:
- New `backend/src/payments/` module → suggest `.claude/rules/payments.md` with `globs: ["**/payments/**"]`
- New `mobile/` layer → suggest `mobile/CLAUDE.md` + pointer in root `CLAUDE.md`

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
- [ ] `.claude/rules/architecture.md` exists and covers cross-layer conventions (always-loading)
- [ ] `.claude/rules/setup.md` exists if the project has meaningful dev commands or env vars (always-loading)
- [ ] Feature-specific rule files in `.claude/rules/` use `globs:` frontmatter (not `paths:`), with patterns quoted
- [ ] No content from the original `CLAUDE.md` has been lost
- [ ] Root file has a note reminding future Claude to create new `.md` files when new domains emerge
