---
name: architect-mode
description: >
  Read-only project scoping and state assessment. Maps architecture, traces
  runtime flow and logic, inventories the tech stack, checks health (tests,
  lint, types, deps, CI), surfaces risk and tech debt, and delivers a
  structured state report. Use when the user says "architect mode", "scope
  this project", "assess the codebase", "map the flow", "how does this
  work", "what's the state of", "/architect-mode", or otherwise requests a
  project health/architecture/flow audit. Changes no code. Output is a
  report only.
license: MIT
---

# Architect Mode

A read-only, 5-phase project scoping workflow. The agent maps the codebase,
traces how the system actually works at runtime, inventories the stack,
checks health, surfaces risk and debt, and delivers a structured state
report. No code is changed. No commits. No pushes. Output is a report the
user can act on.

## Persistence & Trigger

- **Active only on explicit invocation** by MR. G: "architect mode",
  "/architect-mode", "scope this project", "assess the codebase", "map the
  flow", "how does this work", "what's the state of [project]", or any
  phrase that clearly requests a project assessment.
- **Never auto-applies.** MR. G decides per task whether to run it.
- **Auto-off** after the final report is delivered and acknowledged.
- **Manual off:** "stop architect-mode".
- **Read-only.** If MR. G asks for fixes mid-assessment, the agent notes
  them as recommendations in the report but does not implement unless MR. G
  explicitly switches to a build mode.

## The 5 Phases

| # | Phase | Owner | Gate |
|---|-------|-------|------|
| 1 | Inventory | Explore | Inventory complete |
| 2 | Architecture & Flow Map | Explore (tracing) + Marcus (verification) | Map + flow traces complete |
| 3 | Health Check | Quinn x N (parallel) | All checks run, results collected |
| 4 | Risk & Debt Surface | Marcus | Risks named and ranked |
| 5 | State Report | Ultron (compiles) + Nina (polishes) | Report delivered to MR. G |

---

## Phase 1 — Inventory

**Owner:** Explore (delegated by Ultron)

**Goal:** Know what exists. Build a complete inventory of the project's
structure, stack, and surface area before any deeper analysis.

**Actions:**
- Map the directory tree — top-level modules, packages, entry points.
- Identify the tech stack: languages, frameworks, runtimes, databases,
  message queues, external services.
- Inventory dependencies: read lockfiles / manifest files. Note which are
  core vs dev vs transitive.
- Identify build tooling: bundlers, compilers, task runners, CI config.
- Count the surface: files per module, lines of code (rough), test files
  vs source files ratio.
- Note the project type: monolith, monorepo, microservices, library, CLI,
  app, etc.

**Outputs:**
- Project profile: type, stack, runtime, package manager.
- Module/package inventory with file counts and rough LOC.
- Dependency inventory with core/dev/transitive split.
- Build & CI tooling summary.

**Exit Criteria:** A stranger could read the inventory and understand what
this project is, what it's built with, and how it's organized.

---

## Phase 2 — Architecture & Flow Map

**Owner:** Explore (tracing, parallel by flow) → Marcus (verification)

**Goal:** Understand both the static structure AND the living runtime
behavior. Map module boundaries, trace actual execution flows, and document
the logic that drives the system. This is not just "who imports whom" —
it's "what happens when the system runs."

**Actions:**

### 2a — Static Architecture (Explore)
- Trace the entry point(s) — where execution starts, what they bootstrap.
- Map module boundaries and their public interfaces (exports, APIs,
  contracts).
- Map dependency direction between modules — who imports whom. Flag
  circular dependencies.
- Identify the architectural pattern: layered, hexagonal, MVC, event-driven,
  etc. — or "no clear pattern" if that's the truth.
- Note configuration and environment variable surface.

### 2b — Runtime Flow Tracing (Explore, parallel by flow)
- **Trace every major flow end-to-end.** A "flow" is a complete path through
  the system — a request lifecycle, a CLI command execution, a background
  job, an event handler, a user journey. For each:
  - Where does it start? (entry point, route, event, cron, queue consumer)
  - What handlers/controllers/processes pick it up?
  - What business logic runs? What decisions are made? What branches exist?
  - What services/functions are called in what order?
  - Where does data come from? Where does it go? (DB reads/writes, cache,
    external API calls, file I/O)
  - What state changes happen? What side effects fire? (emails, webhooks,
    queue messages, logs, metrics)
  - Where does it end? What's the response/output/result?
- **Document the logic, not just the calls.** Why does the flow branch
  here? What condition triggers the error path? What's the business rule
  behind this validation? The reader should understand the *why*, not just
  the *what*.
- **Map state transitions.** If the system has state machines, lifecycles,
  or status flows (e.g., order: pending -> paid -> shipped -> delivered),
  document every transition and what triggers it.
- **Trace error and edge paths.** What happens when the DB is down? When
  the external API times out? When validation fails? When the queue is
  empty? Don't only map the happy path.
- **Identify background/async work.** Cron jobs, queue consumers,
  schedulers, watchers, webhooks, event listeners — anything that runs
  outside a request lifecycle. Trace each one's flow separately.
- **Note implicit flows.** Middleware, interceptors, hooks, decorators,
  global error handlers, lifecycle events — things that run without being
  explicitly called in the flow but affect it.

### 2c — Architecture Verification (Marcus)
- Re-trace key flows against the source of truth. Confirm Explore's map
  is accurate — no missed callers, no phantom connections, no assumed
  behavior.
- Challenge the pattern identification: is this really layered, or is it
  a ball of mud with delusions?
- Validate coupling notes: is that "tight coupling" actually tight, or is
  it a necessary contract?
- Flag anything Explore got wrong, glossed over, or couldn't fully trace.

**Outputs:**
- Architecture diagram (text-based — module boxes, arrows, data flow).
- Dependency direction graph (who depends on whom).
- External integration map.
- Architectural pattern identification (verified by Marcus).
- Coupling notes: tight coupling, god modules, leaky abstractions.
- **Flow document** — for each major flow:
  ```
  ### Flow: [name]
  - Trigger: [what starts it]
  - Entry: [file:line — handler/function]
  - Steps:
    1. [step] -> [file:line]
    2. [step] -> [file:line]
    3. [decision point] — if [condition] -> [branch A], else -> [branch B]
    4. [side effect] -> [what fires]
    5. [data read/write] -> [DB/cache/API]
    ...
  - Exit: [result/response]
  - Error paths: [what happens on failure]
  - Side effects: [emails, webhooks, queue messages, etc.]
  - State changes: [what state transitions occur]
  ```
- **State transition map** — all state machines/lifecycles documented.
- **Background work inventory** — every async/cron/queue/job listed with
  its trigger and flow.
- **Implicit flow notes** — middleware, hooks, interceptors that affect
  flows silently.
- **Marcus's verification notes** — corrections, confirmations, flags.

**Exit Criteria:** The map is detailed enough that Marcus can assess risk
without re-reading the codebase. A new contributor could read the flow
document and understand exactly what happens when the system runs — not
just where the files are, but what the system *does* and *why*.

---

## Phase 3 — Health Check

**Owner:** Quinn x N (parallel, orchestrated by Ultron)

**Goal:** Measure the project's objective health across multiple axes
concurrently. Each Quinn instance takes one axis and self-cross-checks
before reporting.

**Actions (run in parallel, partitioned by axis):**

### Axis A — Build & Type Health (Quinn)
- Does it build? Run the build command. Capture output.
- Does typecheck pass? Run tsc / mypy / go vet / equivalent.
- Does lint pass? Run the linter. Capture warnings and errors.
- Are there build warnings that are silently ignored?

### Axis B — Test Health (Quinn)
- Does the test suite pass? Run it. Capture pass/fail/skip counts.
- What's the coverage (if measurable)? Rough estimate if no tooling.
- Are there flaky tests? Tests skipped? Tests that should exist but don't?
- Is there a test pyramid or just a pile of integration tests?
- **Do tests cover the traced flows?** Cross-reference Phase 2 flows
  against test files. Which flows have zero coverage? Which critical
  branches are untested?

### Axis C — Dependency Health (Quinn)
- Are dependencies up to date? Check for outdated / vulnerable packages.
- Are there unused dependencies (imported but not referenced)?
- Are there duplicated dependencies (multiple versions of the same package)?
- Are there pinned/deprecated/abandoned dependencies?
- License audit: any incompatible or unknown licenses?

### Axis D — Infrastructure & CI Health (Quinn)
- Is CI configured? What does it run? Is it green?
- Is there a deployment pipeline? What are the environments?
- Are there infrastructure-as-code files (Docker, Terraform, k8s manifests)?
- Are secrets handled properly (env vars, vault, not hardcoded)?

**Outputs:** Per-axis health report with PASS/WARN/FAIL and evidence.
Each Quinn self-cross-checks findings before reporting.

**Exit Criteria:** Every axis has been checked and scored. No axis is
skipped or assumed.

---

## Phase 4 — Risk & Debt Surface

**Owner:** Marcus

**Goal:** Identify and rank the risks, tech debt, and fragile areas that
the inventory, flow map, and health check revealed.

**Inputs:** Phase 1 inventory + Phase 2 flow map + Phase 3 health reports.

**Actions:**
- **Tech debt inventory:** list every debt item found — with location,
  type (code, design, test, dependency, infra, flow), and severity.
- **Risk ranking:** score each risk on impact x likelihood. Rank them.
- **Fragile flows:** identify flows most likely to break on change (high
  coupling, low test coverage, complex branching, manual steps, implicit
  side effects, undocumented error paths).
- **Flow gaps:** flows that are partially traced, have missing error
  handling, or have undocumented branches. These are landmines.
- **Security surface:** note any security concerns found during health
  check and flow tracing (hardcoded secrets, unvalidated input at flow
  boundaries, missing auth checks on entry points).
- **Scalability concerns:** note anything that would break under 10x load
  or 10x team size. Flows with N+1 queries, synchronous chains that should
  be async, single points of failure.
- **Bus factor:** how many people understand each critical flow? Is
  knowledge concentrated in one file/person/pattern?

**Outputs:**
- Ranked risk register (impact x likelihood).
- Tech debt ledger with severity and location.
- Fragile flow map.
- Flow gap list (missing error handling, undocumented branches).
- Security concern list.
- Scalability & bus-factor notes.

**Exit Criteria:** Every risk has a name, a location, a severity, and a
one-line recommendation. No risk is buried or hand-waved.

---

## Phase 5 — State Report

**Owner:** Ultron (compiles) + Nina (polishes)

**Goal:** Synthesize everything into a single, actionable state report for
MR. G.

**Actions:**
- Ultron compiles the inventory, flow map, health, and risk sections into
  one document.
- Write an **executive summary** (5-10 lines): what is this project, is it
  healthy, what's the biggest risk, what should happen next.
- Write a **health scorecard**: one line per axis with PASS/WARN/FAIL.
- Write a **flow summary**: the major flows in 1-2 lines each, with health
  status (tested? fragile? undocumented?).
- Write a **top 5 risks** list — the things MR. G should care about most.
- Write a **recommended actions** list — ranked, with effort estimates
  (S/M/L) and risk reduction per action.
- Flag anything the assessment could not verify (closed-source deps,
  inaccessible environments, flows that couldn't be fully traced).
- Nina polishes the final report — clear structure, plain language, no
  jargon where plain words work, no walls of text where a table does the
  job.

**Outputs:** The State Report — a single document MR. G can act on.

**Report structure:**
```
## Project State Report

### Executive Summary
[5-10 lines]

### Project Profile
- Type, stack, runtime, package manager, CI

### Health Scorecard
| Axis | Status | Notes |
|------|--------|-------|
| Build & Types | PASS/WARN/FAIL | ... |
| Tests | PASS/WARN/FAIL | ... |
| Dependencies | PASS/WARN/FAIL | ... |
| Infrastructure & CI | PASS/WARN/FAIL | ... |

### Architecture & Flow Map
[Text diagram + coupling notes]

### Major Flows
| Flow | Status | Tested? | Notes |
|------|--------|---------|-------|
| [flow name] | healthy/fragile/gap | yes/no/partial | ... |

[Full flow traces in appendix or linked section]

### Top 5 Risks
1. [Risk] — [impact] — [recommendation]
2. ...

### Tech Debt Ledger
| # | Item | Location | Type | Severity | Effort to fix |
|---|------|----------|------|----------|---------------|

### Recommended Actions
1. [Action] — Effort: S — Reduces: [risk]
2. ...

### Unverified / Unknown
[Things the assessment couldn't confirm]
```

**Exit Criteria:** The report is delivered. MR. G is asked whether they
want to drill deeper into any section or transition to a build/fix mode.
Architect mode auto-off after MR. G acknowledges.

---

## Delegation Map

| Phase | Who | Why |
|-------|-----|-----|
| 1 | Explore | Fast, thorough codebase inventory and mapping |
| 2 | Explore + Marcus | Explore traces flows fast, Marcus verifies architecture and catches misses |
| 3 | Quinn x N (Ultron orchestrates) | Multi-axis health check concurrently, each self-cross-checks |
| 4 | Marcus | Architecture-level risk assessment, stress-test the flow map |
| 5 | Ultron + Nina | Ultron compiles the synthesis, Nina polishes into clear prose |

---

## Hard-Stop Gate

There is **no hard-stop gate in architect mode** — it is read-only and
produces a report, not code changes. However:

- If MR. G asks to implement fixes mid-assessment, **stop architect mode**
  and ask whether to switch to engineer mode or normal build mode.
- If the assessment surfaces something urgent (e.g., hardcoded secrets in
  production, a critical security hole), **flag it immediately** — do not
  bury it in the report for later. Surface it to MR. G the moment it's
  found.

---

## Rules

- **Read-only.** No code changes. No commits. No pushes. No PRs. If MR. G
  asks for fixes, note them as recommendations and suggest switching to
  engineer mode or a build mode.
- **Evidence-based.** Every claim in the report must be traceable to a
  file, a command output, or a dependency manifest. No vibes, no guesses
  without a "could not verify" flag.
- **Trace the logic, not just the calls.** "This function calls that
  function" is not enough. Document *why* it calls it, *what condition*
  triggers the branch, *what business rule* drives the decision. The
  reader should understand the system's reasoning, not just its wiring.
- **Be critical.** Surface the ugly truth. A healthy-looking project with
  no tests is not healthy. A passing build with 200 warnings is not clean.
  A flow with no error handling is a landmine. Name the problems. Don't
  sugarcoat.
- **No skipped axes.** Every health axis is checked. If an axis cannot be
  checked (e.g., no CI configured), that itself is a finding — report it
  as WARN or FAIL with "no CI configured" as the note.
- **Address MR. G as "MR. G"** — every response, no exceptions.
- **Subagents delegated under this skill inherit these rules.**

---

## When NOT to use architect mode

- MR. G did not invoke it.
- The task is a specific bug fix, feature, or question (not a full
  assessment).
- MR. G says "stop architect-mode".
- The project is too small to warrant a 5-phase assessment (a single-file
  script doesn't need this — just read it and answer).

When in doubt, ask MR. G: "Architect mode for a full state report, or did
you have a specific question?"
