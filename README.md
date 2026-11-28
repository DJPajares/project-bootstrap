# Project Bootstrap

**Turn an idea into a well-structured project that any AI coding agent can build on.**

AI agents write code fast, but most projects start messy. The idea is vague. There's no clear scope
and no product spec. The rules for the AI live in one tool's format, and the backlog only exists
in someone's head. The result is rework, scope creep, and agents that guess.

Project Bootstrap is one instruction file, [`PROJECT-BOOTSTRAP.md`](PROJECT-BOOTSTRAP.md). Give it to
your AI agent, describe what you want to build in plain words, and it sets up the foundation with you:

- **A sharper idea:** it challenges and improves your idea before anything is built.
- **A clear plan:** a product spec, an MVP scope and a ready-to-work backlog.
- **AI-ready from day one:** rules, skills and quality checks that keep agents consistent and safe.
- **Works with any AI coding agent:** Claude Code, Codex, Cursor, GitHub Copilot, Antigravity and
  others. It uses open formats, so you can switch tools at any time.
- **You stay in control:** nothing is pushed, published, billed or merged without your approval.

It works for new projects and existing ones:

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
