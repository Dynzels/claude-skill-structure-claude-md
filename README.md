# structure-claude-md

A Claude Code skill that sets up an optimized `CLAUDE.md` hierarchy for any project — maximizing context window efficiency through selective, lazy loading.

## The problem

Claude Code always loads the root `CLAUDE.md` at every session start. If this single file contains all your project rules (backend, frontend, database, architecture…), you're consuming context tokens even when you only need to touch a single CSS file.

## The solution

A hierarchy with selective loading:

| File | When it loads |
|------|---------------|
| `CLAUDE.md` (root) | Always — kept under 50 lines |
| `backend/CLAUDE.md` | When Claude reads any file in `backend/` |
| `frontend/CLAUDE.md` | When Claude reads any file in `frontend/` |
| `.claude/rules/*.md` (no frontmatter) | Always — for cross-cutting rules |
| `.claude/rules/*.md` (with `globs:` frontmatter) | Only when Claude reads matching files |

This skill audits your project, detects your stack, and creates or reorganizes the CLAUDE.md hierarchy accordingly — without losing any of your existing rules.

## Installation

### Option A — As a slash command (recommended)

Place the skill file in your Claude Code commands directory:

**macOS / Linux:**
```bash
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/structure-claude-md.md \
  https://raw.githubusercontent.com/Dynzels/claude-skill-structure-claude-md/main/structure-claude-md.md
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\commands"
Invoke-WebRequest `
  -Uri "https://raw.githubusercontent.com/Dynzels/claude-skill-structure-claude-md/main/structure-claude-md.md" `
  -OutFile "$env:USERPROFILE\.claude\commands\structure-claude-md.md"
```

Then use it from any project:
```
/structure-claude-md
```

### Option B — As a reusable skill

Place the skill file in your Claude Code skills directory:

**macOS / Linux:**
```bash
mkdir -p ~/.claude/skills
curl -o ~/.claude/skills/structure-claude-md.md \
  https://raw.githubusercontent.com/Dynzels/claude-skill-structure-claude-md/main/structure-claude-md.md
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills"
Invoke-WebRequest `
  -Uri "https://raw.githubusercontent.com/Dynzels/claude-skill-structure-claude-md/main/structure-claude-md.md" `
  -OutFile "$env:USERPROFILE\.claude\skills\structure-claude-md.md"
```

Skills are invoked by Claude Code automatically when triggered by matching phrases (see [How it works](#how-it-works)).

### Option C — Manual

Download `structure-claude-md.md` and place it in `~/.claude/commands/` or `~/.claude/skills/`.

## Usage

### Starting a new project

```bash
cd my-project
git init
# then in Claude Code:
/structure-claude-md
```

### Restructuring an existing project

Navigate to the project directory, then:

```
/structure-claude-md
```

Claude will read your existing `CLAUDE.md`, categorize every section, and redistribute content into the right files — without losing anything.

### Natural language triggers

If installed as a skill, Claude Code will invoke it automatically when you use phrases like:
- "Optimize my CLAUDE.md"
- "Split my claude instructions into multiple files"
- "Set up lazy loading for Claude context"
- "Restructure my claude docs"

## What it produces

After running the skill on a typical Node.js/SvelteKit project:

```
my-project/
├── CLAUDE.md                        ← ≤ 50 lines, pointers only, no @import
├── backend/
│   └── CLAUDE.md                    ← Fastify/Express/Django rules, DB patterns, auth
├── frontend/
│   └── CLAUDE.md                    ← SvelteKit/React/Vue rules, components, state
└── .claude/
    └── rules/
        ├── architecture.md          ← Always loads: roles, cross-layer anti-patterns
        ├── setup.md                 ← Always loads: dev commands, env vars
        └── payments.md              ← Loads only for **/payments/** (globs: scoped)
```

**Root `CLAUDE.md` (example output):**
```markdown
# CLAUDE.md — My Project

Internal knowledge base for the engineering team.

## Philosophy
- Simple, obvious, fast
- No unnecessary abstraction

## Stack
- **Backend**: Fastify + PostgreSQL
- **Frontend**: SvelteKit + Tailwind

## Universal rules
- No ORM — raw SQL queries only
- Sanitize all HTML before storing

## Layer-specific context
- Backend rules → `backend/CLAUDE.md`
- Frontend rules → `frontend/CLAUDE.md`
- Architecture → `.claude/rules/architecture.md`

> When a new domain emerges, create its `.md` file and add a pointer here.
> Never use `@import` in this file.
```

## How it works

The skill follows five steps:

1. **Audit** — reads the existing `CLAUDE.md` and detects the stack from manifest files (`package.json`, `go.mod`, `pyproject.toml`, `Cargo.toml`, `Gemfile`…)
2. **Create the hierarchy** — builds the root file + one `CLAUDE.md` per detected domain + `.claude/rules/architecture.md`
3. **Preserve all content** — categorizes every existing rule and moves it to the right file, discarding nothing
4. **Handle edge cases** — monorepos, single-directory projects, already-split hierarchies
5. **Summarize** — explains what was created, what loads when, and how to extend the structure

**Key rules encoded in the skill:**
> `@import` in root `CLAUDE.md` = **always loads** — never use it.
> Subdirectory `CLAUDE.md` = **directory-lazy** — loads only when Claude works in that directory.
> `.claude/rules/*.md` without frontmatter = **always loads** — reserve for cross-cutting rules.
> `.claude/rules/*.md` with `globs:` frontmatter = **path-lazy** — loads only for matching files.

> ⚠️ Use `globs:` (not `paths:`) in frontmatter — `paths:` is documented but unreliable. Patterns starting with `*` must be quoted: `"**/search/**"`. Path-scoped rules only work at project level, not in `~/.claude/rules/`.

## Compatibility

| Claude Code version | Status |
|---------------------|--------|
| 1.x (current)       | ✅ Tested |

Supported stacks (auto-detected): Node.js · Python · Go · Rust · Java/Kotlin · Ruby on Rails · and any custom stack via manual description.

## Extending the structure

After setup, the root `CLAUDE.md` contains a reminder to create new `.md` files when new domains emerge. For example, if you add a mobile app:

1. Create `mobile/CLAUDE.md` with React Native / Flutter rules
2. Add a pointer in root `CLAUDE.md`: `- Mobile rules → mobile/CLAUDE.md`

Never use `@import` in the root file.

## License

MIT — see [LICENSE](LICENSE).
