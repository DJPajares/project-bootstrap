# Project Bootstrap

A single instruction file, [`PROJECT-BOOTSTRAP.md`](PROJECT-BOOTSTRAP.md). Give it to any AI coding
agent and describe what you want to build.

- **New project:**
  1. It shapes the idea first: a one-screen brief with alternatives, the angle, 3–5 suggestions,
     the riskiest assumptions and an MVP cut.
  2. Then a short interview, and a plan for you to approve.
  3. It generates the PRD, `AGENTS.md`, the README and docs, quality gates, skills, agent roles
     and an expertise layer.
  4. It connects GitHub, Linear, Vercel and Supabase (each confirmed first) and creates the backlog.
- **Existing project:** a read-only audit and a gap report, including product opportunities. Then,
  on approval, a foundation PR, confirmed settings changes, and backlog issues for the gaps.

## How to use

1. Open your agent in the project folder (empty for a new project, the repo root for an existing one).
2. Give it `PROJECT-BOOTSTRAP.md`: attach it, `@`-reference it, or paste it. Don't commit it to the project.
3. Type what you want to build. React to the idea brief, answer the questions, and approve the plan.

## What to expect

When a **new project** run finishes, you'll have:

- **A sharper idea:** a one-liner, the angle, the suggestions you accepted, and the riskiest
  assumptions, each with a cheap way to test it.
- **Product docs:**
  - `PRD.md`: your product contract, with scope, non-goals, success metrics and a decision log
  - `README.md` and `docs/`: setup, development, environment and architecture decisions
- **AI-ready rules and skills:**
  - `AGENTS.md`: one rules file every agent reads
  - `.agents/skills/`: delivery, review, QA and domain-expert skills
  - thin adapters for each AI tool you picked
- **Quality gates:** a PR template, a CI workflow (format, lint, typecheck, build, test), a
  pre-commit hook, and agent permissions that block secrets, pushes to `main` and merges.
- **Connected services:** wherever you approved them, a GitHub repo with a protected `main`, a
  Linear project with labels and milestones, and Vercel and Supabase projects. If a service isn't
  connected, the backlog is written to `docs/backlog.md` instead.
- **A backlog:** 10–25 issues with scope, acceptance criteria, dependencies and suggested models.
  The first one is in Todo.
- **A "Needs you" list:** the sign-ins, secrets and dashboard settings only you can do.
- **Optionally, a scaffolded app:** the first foundation issue built and opened as a PR for your review.

From then on, tell any agent "start the next task". It works one issue at a time: branch → build →
review → PR. Then it stops for you to review and merge. Nothing is merged, deployed or billed without your yes.

For an **existing project**, you get a gap report with the top fixes and product opportunities. On
your approval, you also get:
- one foundation PR
- any repo settings changes you picked, each verified
- backlog issues for the remaining gaps
- a "Changed outside the repo" list, with how to undo each item

## Works on any AI coding platform

Design rule: **write everything once, in open formats, and give each tool a thin adapter.**

| Content | Canonical home | Adapters (only for the tools you use) |
| --- | --- | --- |
| Rules | `AGENTS.md` | `CLAUDE.md` with `@AGENTS.md` (Claude Code), an optional `GEMINI.md` (Gemini CLI) or `.github/copilot-instructions.md` pointer |
| Skills | `.agents/skills/<name>/SKILL.md` (Agent Skills format) | Symlinked mirrors, such as `.claude/skills` |
| Agent roles | A skill (`review-change`, `verify-manually`, …) | Thin subagent wrappers: `.claude/agents/`, `.codex/agents/*.toml`, `.github/agents/` (Cursor reuses `.claude/agents/`) |
| Safety | GitHub branch rules and required checks, which bind every tool | Each tool's own permission settings, never loosened |

Targets: Claude Code, Codex, Cursor, GitHub Copilot, Antigravity, Gemini CLI, and anything else that
reads `AGENTS.md` or Agent Skills. Where the agent you're running lacks a capability (a question UI,
subagents, a browser, MCP), the file says what to fall back to (§1.1).

These paths were checked against each tool's docs in November 2026. They change: Antigravity moved
from `.agent/` to `.agents/`. So the bootstrap tells the agent to re-check them before generating
adapters. Update the §5.3 table when a tool changes.

## Changing the bootstrap

Edit `PROJECT-BOOTSTRAP.md` directly. After a change:
- check the code fences balance (an even count of each fence type)
- check that no single project's details have leaked into the generic text
- try it on a sample idea in an empty folder (ask for a dry run to skip integrations)
