# 🎬 AI-Programming-Script

> **Write code like a screenplay. Scene by scene. Always able to pick up where you left off.**

A [Claude Code](https://claude.ai/code) skill that applies the proven methodology of screenplay writing to software development — combating LLM context window degradation through structured, phase-based progressive development.

---

## The Problem

LLM coding performance degrades as context fills up. After 100+ rounds of conversation, tool outputs, and debugging tangents:

- Early architectural decisions get "buried in the middle" and ignored
- Later changes contradict earlier constraints that are no longer visible
- The model hallucinates to fill memory gaps
- Effective working space shrinks as noise accumulates

**Context entropy is the #1 cause of LLM coding failure on non-trivial projects.**

## The Insight

Short drama writers solved a structurally identical problem long before LLMs existed:

| Writing a 80-episode drama | Building a 50-module app |
|---|---|
| Characters must stay consistent across episodes | Interfaces/types must stay consistent across files |
| Plot hooks must be planted and paid off | Design decisions must be made and honored |
| Can't hold all 80 episodes in your head | Can't hold all 50 modules in context |
| Solution: character bibles, episode outlines, write one at a time | Solution: ⬇️ |

## The Solution

**Externalize session state into files. Load domain knowledge on demand. Make progress resumable.**

```
Phase 1: /init        → What are we building? (Tech stack, architecture style)
Phase 2: /design      → How does it work? (Module map, data flow, decisions)
Phase 3: /model       → What are the contracts? (Types, APIs, error handling)
Phase 4: /plan-tasks  → What to implement? (Task DAG, priorities, dependencies)
Phase 5: /implement   → Write code, one task at a time
Phase 6: /review      → Quality check against specs
Phase 7: /validate    → Lint + test + design consistency audit
```

Each phase produces a concrete artifact (stored on disk). Each artifact serves double duty:
1. **Decision record** — captures "what we decided and why"
2. **Context loading map** — tells the next session exactly which files to read

## Quick Start

```bash
# Install
git clone https://github.com/{user}/AI-Programming-Script.git ~/.claude/skills/ai-programming-script/

# Or as a Claude Code plugin
claude plugins install {user}/AI-Programming-Script
```

Then inside Claude Code, in any project directory:

```
/init          # Start a new project
/restore       # Resume an existing project
/status        # Quick progress check
```

## Commands

| Command | What it does | Output |
|---------|-------------|--------|
| `/init` | Set project direction: tech stack, architecture, constraints | `.project-state.json` |
| `/design` | Create architecture: modules, data flow, decisions | `specs/architecture.md` |
| `/model` | Define data models, API contracts, types | `specs/data-model.md`, `specs/api-design.md` |
| `/plan-tasks` | Break work into atomic tasks with dependency graph | `plan/task-breakdown.md` |
| `/implement {id}` | Implement one task with minimal context loading | Source files, state update |
| `/implement next` | Auto-implement the next available task | — |
| `/review {id}` | 5-dimension quality check on completed work | `reviews/review-{id}.md` |
| `/validate` | Typecheck + lint + test + design consistency audit | Validation report |
| `/restore` | Recover project context in a fresh session | Context summary + next step |
| `/status` | Quick progress overview | Status table |

## Key Differentiators

### 1. Context Loading Strategy

Most workflow tools tell you *what* to do. This one tells you *what to read* before doing it. When you run `/implement T005`, the skill automatically identifies the 3-4 files needed for that specific task — and loads nothing else.

```
Implementing T005: "User registration API"
  Load: specs/data-model.md, specs/api-design.md, src/models/user.ts
  Skip: src/handlers/products/, src/services/billing/, ...
```

### 2. Design-Consistency Audit

`/validate` doesn't just run tests and lint. It checks your code against `architecture.md` — flagging dependency direction violations, layer leaks, and naming inconsistencies that tests can't catch.

### 3. Deviation Tracking

When implementation deviates from design (it happens), the skill forces an explicit record: what changed, why, and which design docs need updating. No silent drift.

### 4. Reference Files Load On Demand

8 reference guides cover tech stack selection, architecture patterns, task decomposition, dependency analysis, code quality, error handling, interface design, and conventions. But only the current phase's references load — the other 7 stay on disk.

## Compared to Similar Tools

| Feature | AI-Programming-Script | tworkflow | CCF | claude-wizard |
|---------|----------------------|-----------|-----|---------------|
| Phased workflow | ✅ 7 phases | ✅ 7 phases | ✅ 6 commands | ✅ 8 phases |
| Context budget monitor | ✅ (via /restore + loading strategy) | ✅ (40% rule) | ✅ (context guard hook) | — |
| Design-consistency audit | ✅ (/validate) | — | — | — |
| Deviation tracking | ✅ (explicit recording) | — | — | — |
| Load-on-demand references | ✅ (8 refs, phased) | — | — | — |
| Dependency → load map | ✅ | — | — | — |
| Core metaphor | 🎬 Screenplay writing | 🔄 Dev loop | 📋 Spec-driven | 🧙 Senior architect |

## File Structure

```
{your-project}/
├── .project-state.json         # Spine of the conversation
├── specs/
│   ├── architecture.md         # Architecture decisions
│   ├── data-model.md           # Types, entities, relationships
│   └── api-design.md           # API contracts
├── plan/
│   └── task-breakdown.md       # Task DAG with priorities
├── reviews/
│   └── review-T001.md          # Quality review reports
└── src/                        # Your code
```

## Installation

**Option 1: Manual**
```bash
cp -r path/to/AI-Programming-Script ~/.claude/skills/ai-programming-script/
```

**Option 2: Claude Code Plugin**
```
/plugin install {user}/AI-Programming-Script
```

## Requirements

- Claude Code (latest)
- A project you want to build

No additional dependencies, MCP servers, or API keys needed.

## Contributing

This skill is in active development. Issues, PRs, and reference improvements welcome.

## License

MIT © 2025

---

<p align="center">
  <i>Inspired by <a href="https://claude.ai/code">Claude Code</a>'s short-drama writing skill — which proved that the best way to handle a long, complex creative work is structure, not memory.</i>
</p>
