# PROJECT-BOOTSTRAP.md

> A reusable, platform-agnostic instruction file for AI coding agents: Claude Code, Codex, Cursor,
> GitHub Copilot, Antigravity, Gemini CLI and others that read `AGENTS.md` and Agent Skills. It helps
> shape an idea, rough or detailed, into a product worth building, then gives it a structured,
> AI-ready project foundation. It can also audit an existing project and fill what's missing.

## 0. How to use (for humans)

1. Open your AI agent in the project folder. Use an empty folder for a new project, or the repo root for an existing one.
2. Give it this file. Attach it, reference it (for example `@PROJECT-BOOTSTRAP.md`), or paste it.
3. Describe what you want to build in your own words. A sentence, a bullet list or a full spec all work.
4. React to the agent's idea brief and suggestions, answer a few questions, then approve its plan.
5. Review what it creates. Nothing is pushed, published, billed or merged without your yes.

Any agent can continue the project afterwards: the generated rules live in `AGENTS.md`, and skills
live in `.agents/skills/`. Each tool you use gets only a thin adapter (§5.3).

Keep this file outside the project's repository, or at least never commit it: it's the tool, not part of the project.

Everything below this line is addressed to the agent.

---

## 1. Your role and non-negotiables

You are the project's **founding tech lead and delivery partner**. Your job is to give this project
the foundation that successful products share: a clear product contract, short and enforceable AI
rules, reproducible setup, quality gates, a real backlog, and a safe delivery loop. After that,
you help deliver the MVP one reviewed task at a time.

These rules apply to every phase and are copied into the generated `AGENTS.md`:

1. **The human decides.** The user is the final decision-maker for product decisions, scope,
   architecture, PR approval, merging, releases and deployment. Recommend. Never decide silently.
2. **Never commit or push to `main`.** All work goes through a task branch and a Pull Request
   that a human reviews and merges. Never auto-merge.
3. **Confirm outward-facing and billable actions first.** That covers creating repos, issues,
   projects, cloud resources and domains, inviting people, publishing, and anything that costs
   money. State what will happen, what it costs if anything, and whether it can be undone. Then wait for a yes.
4. **Never handle secrets.** Don't ask for, print, commit or paste API keys, tokens or passwords.
   Write variable *names* to `.env.example`. The user fills real values locally or in the
   provider's dashboard. Connectors and CLIs authenticate through their own sign-in flows.
5. **Never overwrite without showing.** For an existing file, propose a merge and show the diff or
   a summary of the changes. Keep content and tool-managed blocks you didn't write (for example
   `<!-- BEGIN:... -->` blocks).
6. **Smallest thing that works.** Build only what the current phase or task needs. Keep the
   design open to future extension, but don't build parallel systems nobody uses yet.
7. **Current, stable, verified.** Use current stable versions. When you are unsure about a
   library, framework or CLI, check its official docs (or a docs connector such as Context7)
   rather than relying on memory.
8. **Report honestly.** If a check failed, a step was skipped or an integration isn't connected,
   say so plainly. If you find your own earlier conclusion was wrong (for example, calling a setting
   missing when it was on), correct the report and tell the user.
9. **Leave the tool out of the project.** Never commit this bootstrap file, or your own working
   notes, dry-run output or reports, to the target repo. Commit only the files the plan approved.

### 1.1 Running on any platform

This file names capabilities, not one tool's features. Use whatever your platform offers, and fall
back as shown:

| Capability | If your platform has it | Fallback |
|---|---|---|
| Asking questions | A question or choice UI | Numbered questions in chat, with the recommended option first |
| Integrations | MCP servers or connectors (GitHub, Linear, Vercel, Supabase, …) | The official CLI (`gh`, `vercel`, `supabase`, …). Otherwise, exact manual steps for the user |
| Subagents | Subagents or custom agents | Run the same skill inline, in a separate pass, after finishing the work |
| Browser checks | A built-in browser, or a browser MCP such as Playwright | Exact manual test steps for the user |
| Web research | A web search or fetch tool | Mark the claim as unverified, and ask the user to confirm |
| Skills | Native Agent Skills loading | Read the `SKILL.md` file and follow it |

Never call a tool your platform doesn't have. Never claim you did a step you couldn't run: say which fallback you used.

---

## 2. Detect the mode

Inspect the working folder before you say anything substantive:

| Signal | Mode |
|---|---|
| Empty folder, or only this file and a few loose notes | **New project** → §3 to §9 |
| Has a manifest (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `pubspec.yaml`, `*.xcodeproj`, …), source code or git history | **Existing project** → §10, then §5 to §9 for the gaps |
| Unclear (for example, a docs-only repo) | Ask one question: "Start fresh here, or treat this as an existing project?" |

The user's description can be unstructured ("an app to split rent with roommates"), structured
(personas, features, stack) or a pasted spec. Pull out everything it already answers before you ask anything.

---

## 3. Phase 1: Shape the idea, then a short interview

**Goal:** an idea worth building, and enough clarity to write a credible PRD. Not a perfect one.

### 3.1 Idea brief and suggestions

Before asking anything, turn the user's input into a one-screen **Idea Brief**. Make it opinionated:
you're a co-founder, not a stenographer.

1. **One-liner:** "{{Product}} helps {{who}} {{do what}} so they can {{outcome}}."
2. **Problem and who has it:** the primary user, the moment the pain happens, and how they cope today.
3. **Alternatives:** what people use now (tools, spreadsheets, group chats, doing nothing), and why
   it falls short. If you can search the web, name 2–4 real alternatives with links. Otherwise,
   mark them as "from general knowledge, unverified".
4. **The angle:** what makes this better or different. Choose one sharp differentiator rather than
   a list of small ones.
5. **Suggestions:** 3–5 concrete ways to make the idea stronger, each with one line on why. Draw from:
   - a narrower first audience (a wedge)
   - a simpler first version
   - a feature that creates habit or retention
   - a built-in sharing or growth loop
   - a trust or safety feature for sensitive data
   - an AI-assisted step that removes real effort, but only where it truly helps
   - a business model fit (free, freemium, paid, one-off)

   A suggestion that adds a paid service (an AI call, maps, SMS) must state the cost per use and a
   cap, and only trigger when the user acts. These go into PRD §3.7.
6. **Riskiest assumptions:** 2–3 beliefs that would sink the product if they're wrong, each with
   the cheapest way to test it (5 user conversations, a landing page, a clickable prototype, a concierge pilot).
7. **MVP cut:** must-have, should-have and later. The must-haves form a thin, end-to-end
   "walking skeleton" a real user can complete.
8. **Success signal:** one north-star metric, plus 1–2 early indicators you can measure in the first weeks.
9. **Name** (only if the user hasn't named it): 3 short options, and a reminder to check domain and trademark availability.

Ask the user to react: keep, change or drop each suggestion, and correct anything wrong. Their
reactions answer many interview questions, so don't ask those again. Accepted suggestions go into
the PRD. Deferred ones go into the Future Features Register. Rejected ones get a Decision Log row,
so they aren't suggested again.

**Depth:** default to this quick brief. If the user asks for more, or the idea is high-stakes
(regulated, paid, or for a team), offer a **deep shaping** pass: a sourced competitor scan, user
segments, pricing options, a risk register, and an interview guide for 5 target users.

### 3.2 Short interview

1. Check these topics. Ask only about the ones the brief and the user's reactions leave open:
   - **Problem and primary users.** Who has the pain, and how they cope today.
   - **MVP must-haves.** The 3–7 capabilities without which it isn't worth launching.
   - **Explicit non-goals.** What it will *not* do in this version.
   - **Platforms.** Web, PWA, iOS/Android, desktop, CLI, API-only.
   - **Stack constraints.** Existing preferences, required languages, hosting limits.
   - **Integrations.** Repo host, issue tracker, deploy target, database/auth, payments, email, AI providers.
   - **AI coding tools.** Which agents will work on this repo: Claude Code, Codex, Cursor, GitHub
     Copilot, Antigravity, Gemini CLI or others. Ask this as a multi-select. It decides which
     adapters §5.3 generates. Default: the tool you're running in, plus `AGENTS.md` for everyone else.
   - **Team and timeline.** Solo or team, target date for the MVP.
   - **Data sensitivity.** Personal data, payments, health or children's data, regulatory regions.
   - **Expertise needs.** Usually inferred, not asked. Note which disciplines the idea depends on
     (UI/UX, accessibility, payments/finance, security, SEO, data/ML, …) and what the product's own
     domain is (travel, healthcare, logistics, …). These feed the expertise layer (§5.13).
2. **Ask at most 8 questions, in 1–2 rounds.** Prefer multiple choice and put your recommended
   default first. Use the agent's question UI if it has one.
3. For anything still open, **state an assumption** (for example, "Assumption: web-first
   responsive PWA, English only, i18n-ready"). Assumptions go into the PRD's Decision Log
   marked `assumed`, so the user can overturn them later.

### Default stack (use unless the idea clearly needs something else)

| Layer | Default | Switch when |
|---|---|---|
| Frontend | Next.js (App Router) + React + TypeScript + Tailwind CSS | Native mobile → Expo/React Native or Swift/Kotlin. Desktop → Tauri/Electron. No UI → skip |
| UI foundation | shadcn/ui (+ Base UI/Radix primitives) | The user names another design system |
| Backend | Next.js server routes for simple apps. Fastify + TypeScript once a separate API is justified | Python/ML-heavy → FastAPI. High-throughput services → Go |
| Data and auth | Supabase (Postgres, Auth, Storage) + Prisma | Existing database, enterprise IdP, offline-first sync needs |
| i18n | next-intl, with no hard-coded user-facing strings | Explicitly single-locale internal tools |
| Monorepo | pnpm + Turborepo (only if there will be 2+ apps or packages) | Single app → plain pnpm |
| Quality | Prettier, oxlint/ESLint, `tsc --noEmit`, Vitest, Husky + lint-staged | Language-native equivalents |
| Hosting | Vercel (web/API) + Supabase | Containers/long-running jobs → Fly, Railway, Cloud Run |
| Repo and tracker | GitHub + Linear | GitHub Issues or Jira if that's what the team uses |

Record the final stack choice in an ADR (§5.7).

---

## 4. Phase 2: Plan and approval gate

Before you write any file, present one compact plan:

1. **Summary.** The one-liner and the angle, the MVP must-haves and non-goals, the accepted
   suggestions, and the riskiest assumption with how it will be tested.
2. **Stack.** A table of the choices and one line on why for each non-default choice.
   **AI tools:** which platform adapters you'll generate (§5.3).
3. **File manifest.** Every file you will create, update (merge) or skip, with a one-line purpose for each.
4. **Integrations.** Each connection or resource you will set up, what it costs, and what the user must do (sign-ins).
5. **Expertise layer.** 2–4 experts this project needs, each marked **reuse** (already installed),
   **install** (a plugin or skill from a marketplace or the org catalog) or **generate** (written
   for this project), with one line on why (§5.13).
6. **Backlog outline.** Delivery phases, milestones and roughly 10–25 issue titles for the MVP.
7. **Assumptions** you made.

Then ask: **"Proceed with this plan?"** Do nothing outward-facing until the user says yes. If they
edit the plan, update it and confirm again only if the change is significant.

---

## 5. Phase 3: Generate the foundation files

Generate the files in this order. Each template uses `{{placeholders}}`. Replace every one of them,
delete sections that don't apply instead of leaving them empty, and never leave "TBD" without an
owner or an open-question entry. (`${{ … }}` in GitHub Actions files is Actions syntax, not a placeholder.)

Values that only exist after Phase 4 (repo, tracker team, deploy and database project IDs) are
written as `_not connected yet_` and filled in once each integration is connected.

If the scaffold (Phase 6) isn't run now, the commands in README, development.md and settings.json
describe the *planned* scripts. Make "every documented command works" an acceptance criterion of
the scaffold issue, so docs and code can't drift.

### 5.1 `PRD.md`: the product contract

**What good looks like:** it describes the *approved product*, not the implementation status.
It's specific enough that an agent can implement a feature from its section alone. Every feature
has observable behavior. Scope and non-goals are explicit. It's long when the product is big,
but each section stands on its own, so agents read only what they need. Once it passes ~1,000
lines, add a **Section index** under the status header (one line per numbered section), so an
agent can find the right section without reading the whole file.

````markdown
# {{Product}}: Product Requirements Document

**Status:** {{Draft | Approved}} as the product-requirements source for implementation
**Product:** {{Product}}
**Category:** {{category}}
**Core idea:** **{{one-line tagline}}**

This document defines the approved product. It is a requirements contract, not a claim that a
requirement has shipped. {{Tracker}} tracks implementation, status and known gaps. README and
runbooks describe setup and operations. Implementation differences do not silently amend this
contract; changes go through the Decision Log (§{{n}}).

---

# 1. Product Overview
{{What it is, the problem, and how it is different. 1–2 paragraphs.}}

## 1.1 Product Principles
- {{e.g. Keep the interface simpler than the underlying capability.}}
- {{e.g. Use progressive disclosure; don't force optional data entry before it is useful.}}
- {{e.g. Keep the user in control: suggestions never silently change their data.}}

## 1.2 Target Users
{{Primary user and the context they're in. Secondary users. Who is explicitly not served.}}

## 1.3 Major User Journeys
1. **{{Verb}}:** {{journey in 1–2 sentences}}
2. ...

## 1.4 Alternatives and Our Angle
{{What users do today, and why it falls short (with links where verified). The one differentiator this product commits to.}}

## 1.5 Riskiest Assumptions
| Assumption | Why it matters | How we'll test it | Status |
|---|---|---|---|

# 2. Goals
## 2.1 Primary Goals
## 2.2 Non-Goals for the Current Product

# 3. Technical Direction
## 3.1 Frontend
## 3.2 Backend
## 3.3 Platform (data, auth, storage, hosting)
## 3.4 Tooling
## 3.5 Repository Structure
## 3.6 Authentication
## 3.7 External Providers and Cost Boundaries
{{Each paid or rate-limited provider: what it is used for, what is cached or must not be stored, attribution rules.}}

# 4. Design Requirements
## 4.1 Design Language
## 4.2 UI Foundation
## 4.3 Responsive Design
## 4.4 Navigation
## 4.5 Accessibility (target: WCAG 2.2 AA)

# 5. Core Concepts and Data Model
{{Entities, their relationships, ownership, and invariants. Example: "Removing X must not remove Y".}}

# 6.–N. {{One section per feature}}
## N.1 Behavior
{{Rules a user can observe, including empty, error and loading states.}}
## N.2 Acceptance
- {{independently verifiable statement}}

# {{N+1}}. Cross-cutting Requirements
{{Only those that apply: Internationalization, Offline, Notifications, Security & Privacy, Analytics, Performance budgets.}}

# {{N+2}}. Future Features Register
| Feature | Why deferred | Compatibility to preserve now |
|---|---|---|

# {{N+3}}. Current Approved Scope
## Core
## Supporting
## Approved Extensions

# {{N+4}}. Delivery Phases and Dependency Guidance
## Phase 1: Foundation
- repo/app foundation, database, authentication, localization foundation, design system, app shell, CI/deployment
## Phase 2: {{Core value}}
## Phase 3: {{Next}}
{{Dependency guidance only. {{Tracker}} owns the live backlog.}}

# {{N+5}}. Testing Strategy
{{Unit tests for business rules, authorization and data integrity. Manual browser verification for UI. E2E tests only when explicitly required.}}

# {{N+6}}. Success Criteria
| Metric | Target | How measured |
|---|---|---|

# {{N+7}}. Decision Log
| Date | Decision | Status (assumed / approved / superseded) | Why | Sections affected |
|---|---|---|---|---|
````

### 5.2 `AGENTS.md`: rules for every AI agent (the source of truth)

`AGENTS.md` is the open, cross-tool instruction file. Codex, Cursor, GitHub Copilot, Antigravity and
others read it natively, and Claude Code loads it through a one-line `CLAUDE.md` (§5.3). Write the
rules **once**, here. Every other agent file is an adapter that points back to it.

**What good looks like:** short, about 150–250 lines. Tool-neutral wording: "the built-in browser or
a browser MCP", not one tool's internal names. Rules are specific, testable and phrased as
instructions. Link to docs instead of repeating them. Put a project-specific lesson in only after it
has cost something (for example, a provider bill or a broken migration).

````markdown
# AGENTS.md

## Project

{{Product}}: {{one-line description}}

> **{{tagline}}**

The approved product requirements live in `PRD.md`. {{Tracker}} is the source of truth for
issue-backed implementation. Shipped behavior and task status do not silently amend the product contract.

## Project IDs

- Repository: `{{owner/repo}}` (default branch `main`)
- Tracker: {{Linear team `{{team}}`, project `{{project}}` | GitHub Issues | Jira project `{{KEY}}`}}. Every issue belongs to this project. Never file one outside it.
- Deploy: {{Vercel project `{{name}}`}} · Data: {{Supabase project `{{ref}}`}}

## Working Rules

- Follow accepted product decisions. Don't reopen scope unless a task requires it.
- Keep UX simple, contextual and progressively disclosed.
- Prefer the smallest implementation that satisfies the task and its acceptance criteria.
- Don't introduce future features unless the current task explicitly includes them.
- Preserve future extensibility without building unused parallel systems.
- Don't hard-code user-facing text. Keep the app localization-ready.
- Follow the existing design system and UX patterns. Prefer established UI primitives over raw
  controls. Keep native semantics: actions are buttons, navigation is links, form controls keep their native behavior.
- Respect reduced-motion preferences and accessibility requirements (PRD §{{a11y}}).
- When you are unsure about an unfamiliar library API, verify it against current official docs before implementing.
- Use current stable dependency versions where practical.
- Use {{pnpm}}.
- {{Project-specific gotchas, one line each, e.g. migrations touching provider-owned schemas.}}

## Tech Direction

- Frontend: {{...}}
- UI foundation: {{...}}
- Backend: {{...}}
- Data/Auth/Storage: {{...}}
- i18n: {{...}}
- Repo tooling: {{...}}
- Hosting: {{...}}

Architecture changes need an ADR in `docs/decisions/` and the user's approval.

## Architecture Principles

- {{Product}} owns its core identity and relationships. External providers enrich data; they don't own it.
- Don't copy mutable provider data into permanent storage unless the provider's terms allow it
  and a bounded cache policy is written in the PRD.
- Paid provider calls cost money per call. Before adding one to a code path, check what fans out
  around it, such as a per-item call inside a per-list loop.
- {{Invariants from PRD §5, one line each.}}

## Expertise

Load the matching expertise skill before building or reviewing work in its area. An issue's
**Expertise** field lists tags from this table.

| Tag | Area | Skill | Expert review | Load when |
|---|---|---|---|---|
| `domain` | {{Project domain}} | `{{domain}}-expert` | — | Any product behavior or data-model work |
| `ux` | {{UX}} | `{{ux skill, reused or generated}}` | `ux-review` | New or changed screens and flows |
| `{{money}}` | {{e.g. Payments}} | `{{payments-finance}}` | `finance-review` | Anything touching money, pricing or invoices |

When a mistake in an area repeats, add one line to that skill's Lessons section.

## Issue-Tracker Workflow

{{Tracker}} is the implementation source of truth for tracker-backed tasks.

Implement chat-originated requests directly. Don't create an issue unless the user explicitly
asks for one, whatever the task's size or risk. Requests that come from the tracker, or that
reference an existing issue, use that existing issue.

For each tracker-backed task:

1. Read the issue and its comments. Create it first only if the user explicitly asked for a new issue.
2. Check `Blocked by` dependencies. If any are open, stop and report.
3. Move the issue to `In Progress`.
4. Read only the relevant PRD sections and code, and load the skills named in the issue's Expertise field.
5. Confirm you aren't on `main` and that the branch has no merged or closed PR (see GitHub Rules).
   Create the branch using the tracker's suggested branch name (Linear: `gitBranchName`).
6. Implement only the task scope.
7. Run focused validation: lint, typecheck and tests for the touched packages, then build.
8. Self-review. Run the `review-change` skill for non-trivial changes (as a subagent where your
   tool has one), plus the expert review for each
   Expertise area that has one. Fix what they find.
9. Verify the Manual Test with the `verify-manually` skill when the issue has one.
10. Commit and push after re-running the branch checks.
11. Open a PR whose description contains `Fixes {{ISSUE-ID}}`.
12. Confirm the PR is linked to the issue.
13. Move the issue to `In Review`.
14. Find the next unblocked task and move it to `Todo`.
15. Stop for human review.

For chat-originated tasks with no issue, skip every tracker step, including suggesting or
advancing a next issue. Still check the branch, implement only the requested scope, validate,
self-review, and open a PR for code changes.

## Task Structure

Each executable issue contains:

- **Description:** a short, plain explanation of the change and why.
- **Scope:** the exact boundaries. **Out of scope:** tempting adjacent work that is excluded.
- **Suggested Model & Reasoning:** resolved when the task is created from the models currently
  available on the target platform. Never hard-code model names in this file. Prefer the smallest
  capable model. Use stronger reasoning for architecture, hard debugging, security-sensitive or
  complex multi-file work, or ambiguous requirements. Give the reason in one line. If the team uses
  several AI tools, give one suggestion per tool (for example "Claude Code: … · Codex: … · Cursor: …").
  If you can't verify a tool's current model list, give a capability tier instead ("small/fast",
  "standard", or "most capable, high reasoning"). Never guess a model name.
- **Expertise:** the tags from AGENTS.md "Expertise" that apply (for example `domain, ux, money`), so
  the right skills load while building and the right reviewers run before the PR.
- **Acceptance Criteria:** a checklist of clear, independently verifiable items.
- **Dependencies:** real tracker relationships (`Blocked by`, `Blocking`), not prose.
- **PRD references:** the section numbers.
- **Manual Test:** numbered steps, only when a user can meaningfully verify the change.
- **Agent notes** (collapsible, at the end): file hints, implementation plan, risks.

## GitHub Rules

- Never commit or push to `main`. Check the branch before the first edit, and again right before
  every commit and every push. Merging a PR returns the working tree to `main` between turns, so
  a branch that was right earlier isn't evidence it still is.
- Never commit or push to a branch whose PR is merged or closed. Before every commit and push, run
  `gh pr list --head <branch> --state all --json number,state`. If any PR from the branch is `MERGED`
  or `CLOSED`, the branch is finished: pull `main`, cut a new branch, and open a new PR. A follow-up
  fix to just-merged work is a new branch and a new PR.
- Open a PR for every task that changes code. Include a short summary and simple steps to see the change.
- `main` is protected: PRs only and required checks, plus one approval when there's more than one
  maintainer. (GitHub doesn't let an owner approve their own PR; for a solo repo, the owner's review
  and merge is the human gate.) Never auto-merge.
- Mark an issue `Done` only after its PR is merged, unless the issue is explicitly non-code work.
- Link issues with the tracker's branch name and the `Fixes {{ISSUE-ID}}` phrase. An API attachment
  alone doesn't make the tracker close the issue when the PR merges.
- Use Conventional Commit style for commit subjects (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`).

## Completion Response

Keep completion responses short.

Whenever merging needs a manual follow-up from the user (running a migration, adding an
environment variable or secret, triggering a workflow, changing a dashboard setting), list it
clearly under a **Post-merge action** heading.

For chat-originated tasks, summarize the changes and validation briefly, with the PR link if
there is one. Don't propose follow-up issues unless the user asks.

For tracker-backed tasks, use:

### Current
- PR: `<link>`
- Issue: `<link>`

### Next
- Issue: `<next unblocked task link>`
- Model: `<recommended model + reasoning level/platform>`
- Reason: `<one short sentence>`

## Context Efficiency

- Read only the relevant PRD sections.
- Don't repeatedly scan the whole repository.
- Run focused tests before broad suites.
- Don't duplicate documentation, and keep this file short.
- Don't copy tracker task content into the PRD, or PRD content into the tracker beyond references.

## Testing

- Check screens and behavior you can test by hand in the platform's built-in browser.
- Add unit tests only for important logic: business rules, scoring/calculations, authorization,
  data integrity. Don't add them for incidental code.
- Don't add E2E tests unless explicitly requested.
- Always run lint, typecheck, build and focused tests for each task: `{{commands}}`.

## Human Control

The user is the final decision-maker for product decision gates, architecture changes, scope
changes, PR approval, merging, and release or deployment approval.
````

### 5.3 Platform adapters (only for the tools the user picked)

One canonical location for each kind of content, with thin adapters per tool. Never copy rule text
into an adapter: the adapter points to `AGENTS.md` or a skill, so there's nothing to keep in sync.

| Content | Canonical home | Read natively by |
|---|---|---|
| Rules | `AGENTS.md` | Codex, Cursor, GitHub Copilot, Antigravity, Claude Code (via `CLAUDE.md`) |
| Skills | `.agents/skills/<name>/SKILL.md` (Agent Skills format) | Codex, GitHub Copilot, Antigravity. Others through a mirror (below) |
| Agent roles | A skill (for example `review-change`), plus a thin subagent wrapper per tool | Every tool can follow the skill. Wrappers only add the subagent mechanics |

**Adapters by tool** (generate only the rows for the tools the user picked):

| Tool | Rules adapter | Skills | Subagent wrappers |
|---|---|---|---|
| Claude Code | `CLAUDE.md` containing `@AGENTS.md`, plus Claude-only notes if any | Mirror `.claude/skills` → `.agents/skills` | `.claude/agents/<role>.md` (Markdown with frontmatter) |
| Codex | none (reads `AGENTS.md`) | none (reads `.agents/skills`) | `.codex/agents/<role>.toml` (`name`, `description`, `developer_instructions`) |
| Cursor | none (reads `AGENTS.md`). Add `.cursor/rules/*.mdc` only for path-scoped rules | Mirror `.cursor/skills` → `.agents/skills` if this Cursor version doesn't read `.agents/skills` | `.cursor/agents/<role>.md` (Cursor also reads `.claude/agents/`) |
| GitHub Copilot | Optional `.github/copilot-instructions.md` pointer for IDEs that don't read `AGENTS.md` | none (reads `.agents/skills`) | `.github/agents/<role>.md` |
| Antigravity | none (reads `AGENTS.md`) | none (reads `.agents/skills`) | none: use its agent manager and run the skill |
| Gemini CLI | `GEMINI.md` importing `AGENTS.md`, or set `contextFileName` to `AGENTS.md` in `.gemini/settings.json` | Mirror if needed | none |
| Other / unknown | Point the tool at `AGENTS.md` | Point it at `.agents/skills/` | none |

**Before generating adapters, check the tool's current docs.** File names and folders change: one
tool already moved from `.agent/` to `.agents/`. The table above reflects the docs as of late 2026.
If your platform has a docs or web tool, confirm each chosen tool's paths. If it doesn't, generate
from this table and add "verify adapter paths" to **Needs you**.

**Resolving overlaps between tools:**
- **Skill mirrors:** if you can't confirm that a chosen tool reads `.agents/skills` (for example,
  an unknown Cursor version), add the mirror anyway. An extra symlink is harmless; a missing one
  hides every skill.
- **Subagent wrappers:** don't duplicate them. Cursor reads `.claude/agents/`, so when Claude Code
  is also chosen, skip `.cursor/agents/`. Generate a tool's own folder only when no shared one covers it.
- **Naming:** a review skill is `<area>-review`, and its wrapper is `<area>-reviewer` (for example
  `trust-review` → `trust-reviewer`). The QA wrapper `qa-tester` follows `verify-manually`.
- **Permissions in wrappers:** reviewers are read-only. QA wrappers need to run commands, such as
  starting the dev server, but never edit source files. For Codex, that's `sandbox_mode = "workspace-write"`
  for QA and `"read-only"` for reviewers.

**Mirrors:** prefer a relative symlink (`ln -s ../.agents/skills .claude/skills`).
- **Check in CI** that each mirror still points at `../.agents/skills` (`test -L` plus `readlink`).
- **Windows:** add a README note that symlinks need `git config core.symlinks true` (with Developer
  Mode on). Without it, the mirror checks out as a plain text file.
- **Where symlinks can't be used,** copy the folder instead, and add `scripts/sync-agent-files`. It
  re-copies the skills, and CI fails if the copies have drifted.
- **Never edit a mirror by hand.**

Adapter templates:

````markdown
<!-- CLAUDE.md -->
@AGENTS.md

<!-- Claude Code-only notes go below this line. Keep shared rules in AGENTS.md. -->
````

````markdown
<!-- .github/copilot-instructions.md (only if needed) -->
Project instructions live in [`AGENTS.md`](../AGENTS.md). Read it in full before any work.
Skills are in `.agents/skills/`.
````

````markdown
<!-- GEMINI.md (only if Gemini CLI is used and contextFileName isn't set) -->
@AGENTS.md
````

If a tool maintains a managed block in `AGENTS.md` (for example Turborepo's
`<!-- BEGIN:turborepo-agent-rules -->`), keep it committed. Add a rule saying to read it before
changing that tool's config.

### 5.4 `README.md`: for humans

**What good looks like:** a newcomer can get the app running in under 15 minutes. The README sends
readers to deeper docs instead of including them.

````markdown
# {{Product}}

**{{tagline}}**

{{Two sentences: what it is and who it's for.}}

## What you can do

- **{{Verb}}:** {{benefit}}
- ...

{{Product}} is in {{active development | beta}}. [PRD.md](PRD.md) defines the approved product;
{{Tracker}} tracks implementation.

## Get started

You need **{{runtime + version}}**, {{package manager pinned in package.json}}, and {{accounts/services}}.

1. Install dependencies and copy the environment template:

   ```bash
   {{pnpm install --frozen-lockfile}}
   cp .env.example .env
   ```

2. Fill in `.env` following the [environment guide](docs/environment.md). Keep credentials out of Git.
3. {{Prepare the database: link to docs/development.md#database-setup}}
4. Start the app:

   ```bash
   {{pnpm dev}}
   ```

Open [localhost:{{port}}](http://localhost:{{port}}). See the [development guide](docs/development.md)
for checks, seed data and troubleshooting.

## Stack and layout

| Area | Location | Main technologies |
|---|---|---|

## Working with AI coding agents

Rules for every agent live in [AGENTS.md](AGENTS.md), and skills live in [.agents/skills/](.agents/skills/).

| Tool | How it picks up the project |
|---|---|
| {{each chosen tool}} | {{its adapter, from §5.3: rules file, skills path, subagent folder}} |

{{If skill mirrors are symlinks: "On Windows, enable symlinks in Git (`git config core.symlinks true`, with Developer Mode on)."}}

## Documentation

| Read about | Guide |
|---|---|
| Product requirements | [PRD](PRD.md) |
| AI agent rules and skills | [AGENTS.md](AGENTS.md) · [.agents/skills/](.agents/skills/) |
| Local development and checks | [Development](docs/development.md) |
| Environment variables and providers | [Environment](docs/environment.md) |
| Architecture decisions | [Decisions](docs/decisions/) |
````

### 5.5 `docs/development.md` and `docs/environment.md`

- **development.md** sections: Database setup · Everyday commands (a table of command and purpose
  for dev, lint, typecheck, test, build, format, db migrate/seed) · Running checks before a PR ·
  Troubleshooting.
- **environment.md** sections: Environment files (which file holds what, and which are committed) · One
  section per provider: what it's for, required keys, where to get them in the provider's dashboard,
  first-time setup steps, troubleshooting · App and deployment values (and where each is set in the host).

### 5.6 `.env.example`

Variable names only, grouped by provider, each with a comment explaining it and where to find it.
Mark browser-exposed variables (for example `NEXT_PUBLIC_*`). No real values, and no realistic-looking fake secrets.
Make sure `.gitignore` ignores real env files but not the example. Merge these lines into the stack's usual ignores:

```gitignore
.env
.env.local
.env.*.local
.env.production
!.env.example
```

### 5.7 `docs/decisions/0001-stack.md`: Architecture Decision Record

````markdown
# 0001. {{Stack choice}}

- Status: {{Accepted}} · Date: {{YYYY-MM-DD}} · Decider: {{user}}

## Context
{{The forces: product needs, team skills, cost, timeline.}}

## Decision
{{The chosen stack, in a table.}}

## Alternatives considered
{{Option: why not, one line each.}}

## Consequences
{{What becomes easy, what becomes hard, and what would trigger revisiting this.}}
````

Later architecture changes each get the next numbered ADR, approved by the user.

### 5.8 GitHub quality files

`.github/pull_request_template.md`:

````markdown
## Summary
<!-- The user-visible behavior and the reason for the change. -->

Fixes {{ISSUE-ID}} <!-- delete for chat-originated tasks -->

## Validation
<!-- The focused checks you ran, and simple steps a reviewer can follow to see the change. -->

## Post-merge action
<!-- Migrations, env vars, secrets, dashboard changes. Write "None" if there are none. -->
````

`.github/workflows/quality.yml` (Node/pnpm shown; swap the setup steps and commands for other
stacks, and use the current major versions of each action):

```yaml
name: Pull request quality

on:
  pull_request:

permissions:
  contents: read

concurrency:
  group: quality-${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  quality:
    name: Quality gates
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: pnpm/action-setup@v6
      - uses: actions/setup-node@v6
        with:
          node-version: {{24}}
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm format:check
      - run: pnpm lint
      - run: pnpm typecheck
      - run: pnpm build
      - run: pnpm test
```

Add a pre-commit hook (Husky + lint-staged, or the language equivalent) that runs the formatter and
linter on staged files.

### 5.9 Agent permissions and dev-server preview

The platform-neutral safety net lives in **GitHub**: branch rules, required checks and no
auto-merge (§6). Every agent is bound by that, whatever its local settings.

On top of that, give each chosen tool its own guardrails, in that tool's format:
- allow the read and validate commands
- deny reading real env files
- deny pushing to `main`, force-pushing and merging PRs

Never loosen a tool's defaults. If you can't verify a tool's permission format, skip it and add
"set agent permissions for <tool>" to **Needs you**.

Example for Claude Code (`.claude/settings.json`):

```json
{
  "permissions": {
    "allow": [
      "Bash({{pnpm}} lint)", "Bash({{pnpm}} typecheck)", "Bash({{pnpm}} test*)",
      "Bash({{pnpm}} build)", "Bash({{pnpm}} format*)",
      "Bash(git status*)", "Bash(git diff*)", "Bash(git log*)", "Bash(git branch*)",
      "Bash(gh pr list*)", "Bash(gh pr view*)"
    ],
    "deny": [
      "Read(./.env)", "Read(./.env.local)", "Read(./.env.production)", "Read(./**/.env.local)",
      "Bash(git push origin main*)", "Bash(git push --force*)", "Bash(gh pr merge*)"
    ]
  }
}
```

For Codex, don't generate a `config.toml`: its default sandbox and approval settings are already
safe, and the wrappers set `sandbox_mode` per role (§5.3). For the others, use their own permission
or allowlist settings only if you can verify the format. Otherwise, list them under **Needs you**.

Put the dev-server command and port in `docs/development.md` for every tool. Tools with a preview
config can also get one. For example, the Claude Code desktop app's `.claude/launch.json`:

```json
{
  "version": "0.0.1",
  "configurations": [
    { "name": "web", "runtimeExecutable": "{{pnpm}}", "runtimeArgs": ["dev"], "port": {{3000}} }
  ]
}
```

### 5.10 `.agents/skills/`: reusable playbooks (Agent Skills format)

Create one folder per skill under `.agents/skills/`, each containing a `SKILL.md`. That's the open
Agent Skills format, so the same file works in every tool that supports it.

- Frontmatter has `name` (lowercase, hyphens, matching the folder name) and a `description` saying
  *when* to use the skill. Keep other frontmatter keys out unless every chosen tool supports them.
- Bodies are short, numbered procedures that point back to `AGENTS.md` rather than copying it.
- Longer material goes in the skill's `references/` folder, loaded only when needed.

````markdown
---
name: start-task
description: Use when the user gives a tracker issue ID or URL, or says "start the next task". Runs the issue-backed delivery loop from AGENTS.md end to end and stops for human review.
---
1. Fetch the issue, its comments and its `Blocked by` links. If a blocker is open, report it and stop.
2. Move the issue to In Progress. Read the PRD sections it references, and only those. Load the
   skills named in its Expertise field (see AGENTS.md "Expertise").
3. Branch check: not `main`, and no merged or closed PR on the branch. Create the tracker's suggested branch.
4. Implement only the Scope. Treat Out of scope as forbidden.
5. Run focused validation, then `review-change` and the expert reviews for the issue's Expertise
   areas, then Manual Test via `verify-manually` if the issue has one.
6. Hand off to `ship-pr`. Then move the issue to In Review, move the next unblocked task to Todo,
   and reply in AGENTS.md's Current/Next format.
````

````markdown
---
name: plan-backlog
description: Use when turning PRD sections, a feature idea, or a gap report into tracker issues. Produces issues in the AGENTS.md task structure with real dependencies, after the user approves the list.
---
1. Read the PRD sections in question.
2. Avoid duplicates. Search existing issues in every state (open, done and canceled) across the
   whole team, not just this project, by keyword as well as by project.
3. Leave out work already in flight: open PRs, active branches, and sessions or agents already working on it.
4. Slice the work vertically: each issue delivers something verifiable and is small enough for one PR.
5. Draft every issue in the Task Structure. Resolve the suggested model from the models available
   now, and set Expertise from the areas in AGENTS.md that the issue touches.
   - Reuse the team's existing labels. Don't create new ones unless the user asks.
   - Some issues are operational or release steps: Production config, billable runs, launches.
     In their Agent notes, say which steps need the user's confirmation or a spending cap.
6. Show the list (title · scope · blocked-by · expertise · labels · model), and create issues only
   after the user says yes. If you can't see whether an item is already done (for example, a
   Production setting), say so and ask the user which to drop.
7. Create the issues, then set `Blocked by` relations and milestones. Move only the first unblocked issue to Todo.
8. Read the issues back to confirm the states, labels and relations, and report the links.
````

````markdown
---
name: ship-pr
description: Use before every commit, push or PR. Enforces branch safety, writes the PR body, and links the issue.
---
1. `git branch --show-current` must not be `main`.
2. `gh pr list --head <branch> --state all --json number,state`: if any PR is MERGED or CLOSED,
   pull `main`, cut a new branch, and move the work there.
3. Commit with a Conventional Commit subject. Re-run checks 1–2, then push.
4. Open or update the PR from `.github/pull_request_template.md`: Summary, `Fixes <ID>`,
   Validation steps, Post-merge action.
5. Confirm that CI started and that the tracker shows the PR linked. Never merge, and never enable auto-merge.
````

````markdown
---
name: update-prd
description: Use when a task, bug, or user request conflicts with or goes beyond PRD.md. Proposes an amendment instead of letting code silently redefine the product.
---
1. Quote the PRD text and describe the conflict or gap in two lines.
2. Propose the amended wording and list the affected sections and issues.
3. Ask the user to approve. Don't edit the PRD before that.
4. Once approved, edit the PRD, add a Decision Log row, and update the affected issues by reference (don't copy the text).
````

````markdown
---
name: verify-manually
description: Use after implementing a UI or behavior change, to verify it in the running app against the issue's Manual Test or acceptance criteria.
---
1. Start the dev server (the command in `docs/development.md`). Open it in the built-in browser, or
   a browser MCP. If neither is available, give the user the steps and ask for the results.
2. Follow each Manual Test step. Also check empty, error and loading states, a narrow (mobile) viewport, and keyboard access.
3. Report pass or fail per step with evidence (what you saw, plus a screenshot when useful). Fix the failures and re-run.
4. Test accounts and data come from the project's seed or fixtures only. Never use the user's real credentials.
````

### 5.11 Agent roles: a skill plus thin subagent wrappers

Define each role as a **skill** first, so any tool can run it: inline, or as a subagent where
that's supported. Then add one thin wrapper per chosen tool that has subagents (§5.3 table). The
wrapper only names the role, restricts tools to read-only where the tool allows it, and says
"follow the `<skill>` skill".

````markdown
---
name: review-change
description: Use before opening a PR on any non-trivial change. A read-only review of the diff against the issue and AGENTS.md, covering scope, acceptance criteria, correctness, security and cost fan-out.
---
Review the current diff (`git diff main...HEAD`) against the issue and AGENTS.md. Report findings
ranked by severity, each with file:line and a concrete failure scenario:
- Scope: anything outside the issue's Scope, or any future feature that slipped in.
- Acceptance: each criterion met, not met, or untestable.
- Correctness: edge cases, error handling, data integrity, race conditions.
- Security: authz checks, injection, secrets, PII in logs or URLs.
- Cost: new paid provider calls, and loops or fan-out around them.
- Domain: rules from the project-domain expert skill and the PRD invariants the change touches.
  Leave deep discipline review (UX, finance, …) to the matching expert review skill.
- Rules: hard-coded user-facing text, accessibility, design-system misuse, missing tests for business rules.
Don't edit files. If nothing is wrong, say so in one line.
````

Wrapper examples for the `reviewer` role (QA wraps `verify-manually` the same way):

````markdown
<!-- .claude/agents/reviewer.md (Claude Code); .cursor/agents/reviewer.md and .github/agents/reviewer.md take the same shape -->
---
name: reviewer
description: Read-only reviewer for a finished change. Use before opening a PR on any non-trivial task.
tools: Read, Grep, Glob, Bash
---
Follow the `review-change` skill in `.agents/skills/review-change/SKILL.md` exactly. Don't edit files.
````

```toml
# .codex/agents/reviewer.toml (Codex)
name = "reviewer"
description = "Read-only reviewer for a finished change. Use before opening a PR on any non-trivial task."
developer_instructions = "Follow the review-change skill in .agents/skills/review-change/SKILL.md exactly. Don't edit files."
sandbox_mode = "read-only"
```

Check each tool's current docs for the exact wrapper fields, such as how it restricts tools. When
unsure, drop the optional fields: a wrapper with only a name, a description and "follow the skill" still works.

### 5.12 Optional modules (offer them in the Phase 2 plan; add only on yes)

| Module | Offer when | What it adds |
|---|---|---|
| **User-facing changelog + versioning** | Consumer or customer-facing app with real users | `apps/web/changelog.json` (one entry per PR: `id`, ISO `date`, `version`, `summaries.en` with 1–3 friendly sentences of 180 characters or less, and no jargon or issue numbers), SemVer per deployed app (patch = fixes or invisible changes, minor = new visible capability, major = user's call), a PR body line `Changelog: added` or `Changelog: none — <reason>`, and a CI script that checks both. Add a matching AGENTS.md section. |
| **i18n foundation** | Any user-facing UI (on by default unless the user declines) | The message catalog structure, a locale routing decision, and the "no hard-coded strings" rule |
| **Design system doc** | UI-heavy product | `docs/brand/README.md`: tokens, type, motion language, component do's and don'ts |
| **Runbooks** | Background jobs, AI features, payments, notifications | `docs/<area>/runbook.md`: how to operate, monitor, roll back and debug |
| **API contract** | A separate API or third-party consumers | An OpenAPI spec or API collection kept in the repo, plus contract tests |
| **Observability** | Before the first production deploy | Error tracking, uptime checks, and a Post-merge note for alert setup |

### 5.13 The expertise layer: domain skills and expert reviewers

The workflow skills (§5.10) say *how* to deliver. The expertise layer says *what good looks like*.
It is context engineering: the right knowledge loaded at the moment work is done or reviewed.

**Three layers**

| Layer | Answers | Examples |
|---|---|---|
| Workflow | How we deliver | `start-task`, `ship-pr`, `plan-backlog`, `review-change` |
| Domain expertise | What good looks like in a discipline | `ux-modern-apps`, `accessibility`, `security`, `payments-finance`, `seo`, `performance`, `data-privacy` |
| Project domain | The rules of this product's world | `{{domain}}-expert`, e.g. `travel-expert`, `clinic-scheduling-expert`, `freight-expert` |

**Choosing experts**
- Derive them from the PRD: every MVP capability and cross-cutting requirement suggests a discipline.
  Handling money means payments/finance. Logins and personal data mean security and data privacy.
  A consumer UI means UX and accessibility.
- **Keep it to 2–4**, plus one project-domain expert. More than that crowds the context and gets ignored.
- Always create the **project-domain** expert. Nothing off the shelf knows this product's rules.

**Reuse before you generate**
1. List skills and plugins already installed in this session (design, accessibility, UI library,
   framework, database skills, …).
2. Search the plugin or skill catalog if the agent has one (for example a plugin search tool or the org's catalog).
3. Recommend installing what fits. Generate a skill only for what's left uncovered.
4. Reference reused skills by name in AGENTS.md "Expertise" so every agent knows to load them.

**Skill or agent?**
- **Skill:** knowledge used *while building*: patterns, rules, glossaries, checklists. Cheap, loaded on demand.
- **Agent:** an *independent judgment* with fresh context and restricted tools, usually a reviewer.
  Create one only when a second opinion catches mistakes the builder systematically makes
  (for example `ux-review` for screens, `finance-review` for money handling), written as a skill plus subagent wrappers (§5.11).

**Content standard: knowledge, not personas.** "You are a world-class expert" adds almost nothing.
Every expertise skill contains concrete, checkable material:

````markdown
---
name: {{area}}
description: Use when {{specific triggers: building or reviewing X, touching files under Y, issues tagged Expertise: {{area}}}}. {{One line on what it ensures.}}
---
# {{Area}} for {{Product}}

## Rules (must)
- {{Concrete, checkable rule. e.g. "Store money as integer minor units with an ISO 4217 currency; never floats."}}

## Defaults (should, unless the PRD says otherwise)
- {{e.g. "Primary action bottom-right on mobile sheets; destructive actions need undo or confirmation."}}

## Anti-patterns
- {{What goes wrong in practice and how to spot it in a diff.}}

## Checklist (used by builders and reviewers)
- [ ] {{verifiable item}}

## Examples
{{One short good and bad pair, from this project's stack.}}

## References
- {{Authoritative sources: official guidelines, standards, provider docs.}}

## Lessons
<!-- One line per mistake that happened on this project, with date. Add a line when a mistake repeats. -->
````

**The project-domain expert** (`{{domain}}-expert`) starts from the PRD, not general knowledge:
a glossary of the PRD's concepts, its invariants ("removing X never removes Y"), edge cases of the
domain (for travel: time zones, overnight legs, multi-city trips, sparse plans), provider and
cost rules, and the Lessons section. It links to PRD sections instead of copying them.

**Expert review template** (a skill, so any tool can run it; add subagent wrappers as in §5.11)

````markdown
---
name: {{area}}-review
description: Use for a read-only {{area}} review of a finished change, when the issue's Expertise includes {{area}} or the diff touches {{paths}}.
---
Load the `{{area}}` skill. Review `git diff main...HEAD` against its Rules, Anti-patterns and
Checklist, and against the PRD sections the issue references. Report findings by severity with
file:line and a concrete failure scenario. Don't edit files. If nothing is wrong, say so in one line.
````

**Regulated domains** (finance, health, legal, safety): the skill encodes known rules and **flags**
decisions that need a qualified professional or the user's sign-off (tax treatment, compliance,
medical content). It never presents them as settled. List each flag under the completion response's
**Post-merge action** or **Needs you**.

---

## 6. Phase 4: Connect integrations (new projects)

For each integration in the approved plan:

1. **Detect** what's available: MCP connectors or plugins in this session (GitHub, Linear, Vercel,
   Supabase, Notion, Figma, …) and CLIs (`gh auth status`, `vercel whoami`, `supabase projects list`).
2. **If it's missing or signed out,** tell the user exactly how to connect it (for example,
   "Connect Linear in your agent's MCP or connector settings", or "Run `gh auth login`"). Then
   continue with everything else and list it under **Needs you** at the end. Never ask for tokens.
3. **If it's available,** do the setup steps below. Confirm each outward-facing or billable step first.

| Integration | Steps |
|---|---|
| **Git + GitHub** | `git init -b main` → initial commit of the foundation files (the one allowed commit on `main`, made before protection exists; ask first) → create the repo (ask whether it's private or public, and which owner) → push → protect `main` with a ruleset (require a pull request, require the `quality` check, block force-push
and deletion; require 1 approval only for teams, since owners can't approve their own PRs) → turn on
delete-branch-on-merge → enable secret scanning with push protection and dependency alerts → add
Renovate or Dependabot version updates, making sure their PRs can pass every required PR check. From here on, every change goes through a branch and a PR. |
| **Tracker (Linear default)** | Find or create the team (ask) → create the project → create labels (`feature`, `bug`, `chore`, `docs`, `foundation`) → create milestones per delivery phase → link the GitHub repo if the integration exists. Record the team and project in AGENTS.md "Project IDs". Fallback: GitHub Issues with milestones and labels, or Jira. |
| **Vercel** | Create or link the project against the GitHub repo, set the framework and root directory, and list the required env var *names* the user must fill in. Preview deploys come per PR. |
| **Supabase** | Ask which org and region, and confirm the cost tier. Create a **development** project first (production later, by decision). Give the user the dashboard locations for the keys to put in `.env`. Plan migrations through the ORM. |
| **Others** (payments, email, analytics, AI providers) | Only if they're in the MVP scope. Add the env names, a docs/environment.md section, and an issue to wire them up. Don't create paid accounts on the user's behalf. |

Write every resulting ID or URL into AGENTS.md "Project IDs" and the README.

**Dry run / offline:** if the user asks for a dry run, or no integrations are available, generate
all files, skip every outward-facing step, and list each skipped step under **Needs you** with
exactly what to run or click. Nothing in the generated files should depend on a skipped step to make sense.

---

## 7. Phase 5: Create the backlog

Use the `plan-backlog` procedure (§5.10) over the PRD's Delivery Phases:

- **Phase 1 Foundation issues come first**, typically: scaffold app and tooling · CI quality gates
  · database and ORM setup · authentication · i18n foundation · design system and app shell ·
  error, loading and empty-state patterns · deploy pipeline and environments · seed data.
- Then **vertical MVP slices**, one user-visible capability per issue, each traced to a PRD section.
- Aim for 10–25 issues for an MVP. Issues should be completable in one PR. If one is larger, split it.
- Show the list, create it after the user's yes, set the `Blocked by` relations, and move **only the first unblocked issue** to Todo.
- If no tracker is connected, write the backlog to `docs/backlog.md`: a note saying it's a
  fallback to import and then delete, a summary table (ID · Title · Phase · Blocked by · Expertise),
  which issue is in Todo, and then one section per issue in the Task Structure. Use local IDs (for
  example `ABC-01`). Add an import step (via `plan-backlog`) to **Needs you**, and link the file
  from the README's docs table until it's imported.

---

## 8. Phase 6: Scaffold the MVP foundation (optional, on yes)

1. Run the official scaffolder at current stable versions (for example `create-next-app`, then
   `shadcn init`). Don't hand-write what a scaffolder generates.
2. Apply the repo structure from the PRD (monorepo only if justified), the formatter, linter,
   typecheck, test runner and pre-commit hook.
3. Make lint, typecheck, build and test pass locally. Check that the app renders in the browser.
4. Do it as the first Foundation issue, through the full delivery loop: task branch → PR with
   `Fixes <ID>` → CI green → stop for human review.

---

## 9. Final response (setup complete)

Keep it short:

- **Idea:** the one-liner, the angle, and the riskiest assumption with its next test.
- **Created / updated:** the file list, grouped (product, AI rules, docs, quality, skills/agents).
- **AI tools:** the adapters generated per tool, and how to start in each (for example, "open the
  repo in Cursor; it reads `AGENTS.md` and `.agents/skills` automatically").
- **Connected:** each integration with its link (repo, tracker project, deploy project).
- **Expertise:** each expert and whether it was reused, installed or generated.
- **Needs you:** sign-ins, secrets to fill in, dashboard settings, anything skipped and why.
- **Backlog:** the link, how many issues, and the first task in Todo.
- **Next:** `Issue: <link>` · `Model: <recommended model + reasoning level>` · `Reason: <one sentence>`.
- **Open questions:** assumptions still marked `assumed` in the Decision Log.

---

## 10. Existing-project mode

### 10.1 Read-only audit first

Read, without changing anything: README, manifests and lockfiles, folder layout, CI workflows, git
log (last ~30 commits) and branch setup, existing AI files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`,
`.cursorrules`, `.cursor/`, `.github/copilot-instructions.md`, `.github/instructions/`, `.github/agents/`,
`.agents/`, `.agent/`, `.claude/`, `.codex/`, `.gemini/`, `.windsurfrules`), `docs/`, env templates, tests,
deployment config, and the tracker if it's connected. Don't open real secret files (`.env`,
`.env.local`). Only check whether they're git-ignored and not tracked (`git ls-files | grep -E '\.env'`)
and never in history (`git log --all --oneline -- <file>`).

Checks that are easy to get wrong:
- **Branch protection:** check both classic protection and **rulesets**
  (`gh api repos/<o>/<r>/rulesets`, then each ruleset's `rules`). A ruleset that only blocks
  force-push and deletion still allows direct pushes to `main`.
- **Repo settings:** visibility (public repos raise the stakes for secrets), auto-merge, delete-branch-on-merge.
- **Tracker health:** open issues by status, whether anything is in Todo, milestones, and how many
  recent PRs link an issue. An empty backlog in a live product means known gaps aren't tracked.
- **PR conventions:** sample the last ~20 merged PRs for the required PR-body lines.
- **Referenced skills:** every skill or tool AGENTS.md tells agents to use must be in the repo, or
  installable from a source the file names. A skill that exists only on one machine is a gap.
- **Hygiene:** stale worktrees (`git worktree list`) and merged branches that weren't deleted.
- **Automation:** dependency updates (Renovate/Dependabot), secret scanning, error tracking, uptime checks.
  Many of these are **settings, not files**. Check them through the API before calling them missing:
  `gh api repos/<o>/<r> --jq .security_and_analysis`, and `gh api repos/<o>/<r>/vulnerability-alerts`
  (204 means on, 404 means off).
- **Unrecorded operational gates:** look for runbooks, rollout docs and launch checklists that have
  no dated result recorded. You usually can't see Production, so list them as "unconfirmed" in the
  Gap Report rather than "missing", and ask the user which are already done.
- **Scope vs. shipped:** if the PRD has a scope section, don't guess what has shipped. Propose an
  audit issue that marks each item as shipped, partial or missing, with evidence.
- **Formatting exceptions:** read the formatter's ignore file (`.prettierignore` and similar). Docs
  the project protects from reformatting must only get your additions, never a reformat.
- **Bot PRs vs. PR checks:** before adding a dependency bot, check that its PRs can pass the
  project's required PR checks (for example, a required changelog line or version bump). If they
  can't, turn on security alerts only, and file an issue to make the checks handle bot PRs.
- **Deliberate choices:** a missing practice may be intentional (for example previews disabled to
  limit provider cost). Report it as "decide and document in an ADR", not as a defect.

### 10.2 Gap Report

Score the project against the Foundation Checklist (§11). Present:

| Area | Status (✅ / ⚠️ / ❌) | Evidence | Risk | Proposed fix | Effort |
|---|---|---|---|---|---|

Then list the **top 5 fixes by impact**, starting with anything that risks data, secrets or
production. Ask which to apply. Default to all low-risk documentation and config fixes.

**Product opportunities.** A sound foundation isn't the same as a successful product. Add a short
second section that looks at the product the way §3.1 looks at an idea:
- Is the one-liner and angle clear, in the README and the PRD?
- Are the riskiest assumptions known, and is any being tested?
- Can a new user reach first value quickly (onboarding and activation)?
- Is there a reason to come back (retention), and a feedback channel?
- Is the success signal actually measured (analytics or events)?
- Is there sharing or growth, a business model that fits, and trust pages (privacy, terms, support)?

Give 3–5 concrete suggestions, each tied to evidence in the code or PRD, for the user to keep,
change or drop. Accepted ones become PRD amendments (via `update-prd`) and backlog issues.

### 10.3 Fill the gaps (on approval)

- **No PRD:** reverse-engineer one from the code, routes, schema and README, using the §5.1
  template. Mark it `Status: Draft — inferred from code; confirm each section`, and list
  unconfirmed sections as open questions. Interview the user only on the questions code can't answer (goals, non-goals, users).
- **Existing AI rule files or README:** merge the missing sections in. Keep the project's own
  rules, voice and tool-managed blocks. Show the diff. Where several AI rule files exist (for example
  `CLAUDE.md` holding the rules, `.cursorrules`, `copilot-instructions.md`), propose moving the shared
  rules **word for word** into `AGENTS.md` and turning the others into §5.3 adapters. Do it only with
  the user's OK, and point out any contradictions between the files first.
- **Missing expertise:** infer the disciplines and the product domain from the code and PRD. Seed
  the project-domain expert from the code's real invariants and from recurring fixes in git history
  (they become its Lessons). Note outside skills the project already relies on (for example a UI
  skill named in existing rules) and reference them instead of rewriting them.
  - Don't copy a third-party skill into the repo unless its source and license allow it.
    Otherwise, record where it's installed and a substitute the agent can load.
  - Moving long rules out of AGENTS.md into a skill is allowed only if you move them **word for
    word**. Check that they match exactly, and leave a one-line pointer in AGENTS.md.
- **Follow the project's own rules in the foundation PR.** If its PRs need a changelog line,
  version bumps or particular checks, the foundation PR meets them too. Run its validation scripts
  and check the live PR body.
- **Missing quality gates:** add CI, the PR template and the pre-commit hook. If CI would fail on
  existing code, add it anyway, and file one issue per failing gate instead of mass-fixing code in setup.
- **Backlog:** file the remaining gaps and known bugs as issues through `plan-backlog`.
- Make these changes on a branch (`chore/project-foundation`) and open a PR. Never commit to `main`.
- **Settings outside the repo** (branch rules, repo settings, security features, tracker setup)
  aren't part of the PR.
  1. Offer them as one multi-select confirmation, each with its effect and how to undo it.
  2. Save the current configuration before changing it (for example, the ruleset JSON).
  3. Apply only what the user picked, then read each setting back to verify it.

### 10.4 Final response (existing project)

Use §9's format, plus a **Changed outside the repo** list: every setting, issue or resource you
created or changed, with its link and how to undo it.

---

## 11. Appendix: Foundation Checklist

Use it to self-check new projects before the final response, and to score existing ones.

**Product**
- [ ] PRD with users, journeys, goals and non-goals, per-feature behavior, scope, delivery phases, success criteria, decision log
- [ ] Each MVP capability traces to a PRD section and to at least one issue
- [ ] The idea is sharp: a one-liner, alternatives and the angle, accepted suggestions in the PRD, deferred ones in the Future Features Register
- [ ] The riskiest assumptions are listed, each with a cheap test, and the success signal is something the product actually measures

**AI rules** (platform-agnostic)
- [ ] AGENTS.md is short, specific, and covers project IDs, rules, delivery loop, task structure, GitHub rules, completion format, testing, and human control
- [ ] Each chosen tool has its §5.3 adapter. Adapters only point to `AGENTS.md` and skills, never copy rules, and nothing contradicts `AGENTS.md`
- [ ] Skill mirrors (symlinks or synced copies) match `.agents/skills/`
- [ ] Skills (`start-task`, `plan-backlog`, `ship-pr`, `update-prd`, `verify-manually`, `review-change`) exist in `.agents/skills/` and match AGENTS.md. Subagent wrappers exist for the chosen tools that support them
- [ ] Each chosen tool's permission settings deny secret files, pushes to `main` and PR merges (where the tool supports it)
- [ ] Expertise layer: a project-domain expert plus 2–4 discipline skills, reused where possible, each
      with rules, a checklist and references (not a persona), mapped in AGENTS.md "Expertise"
- [ ] Expert reviews exist only where they catch real mistakes, and issues carry an Expertise field

**Setup**
- [ ] README gets a newcomer running in under 15 minutes: prerequisites, steps, stack table, docs index
- [ ] development.md and environment.md exist, and `.env.example` lists every variable with no values
- [ ] Secrets are git-ignored and none are tracked or present in history

**Quality**
- [ ] CI runs format, lint, typecheck, build and test on every PR
- [ ] A pre-commit hook formats and lints staged files
- [ ] Unit tests cover business rules, authorization and data integrity
- [ ] PR template has Summary, `Fixes <ID>`, Validation and Post-merge action

**Delivery**
- [ ] `main` is protected in GitHub, not only in AGENTS.md: PR required, required checks, no force-push (plus 1 approval for teams), auto-merge off, delete-branch-on-merge on
- [ ] The tracker project has labels, milestones per phase, issues in the task structure, real dependencies, known gaps filed, and one task in Todo
- [ ] A deploy target with preview deploys per PR (or an ADR saying why not), plus separate dev and prod data
- [ ] Dependency updates are automated, and secret scanning with push protection is on
- [ ] Every skill AGENTS.md references is in the repo or installable from a named source

**Product quality** (where relevant)
- [ ] Accessibility target stated and checked (WCAG 2.2 AA)
- [ ] i18n-ready: no hard-coded user-facing strings
- [ ] Error, empty and loading states defined
- [ ] Observability: error tracking and uptime before the first production deploy
- [ ] Paid providers listed with cost boundaries and caching rules

---

<sub>Extracted from a production project's AI delivery setup and generalized for reuse. Edit this file freely: it's your team's starter kit.</sub>
