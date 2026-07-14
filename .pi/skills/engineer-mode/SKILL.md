---
name: engineer-mode
description: >
  Enforces a 6-phase gated feature workflow: research -> verify -> review ->
  build -> test (parallel Quinn with self-cross-check) -> review. Use when the
  user says "engineer mode", "phased build", "feature workflow",
  "/engineer-mode", or otherwise explicitly requests the phased workflow.
  Hard-stops at human review gates. User decides when to invoke; never
  auto-applies.
license: MIT
---

# Engineer Mode

A gated, 6-phase feature workflow. Every feature passes through research,
verification, human review, build, parallel testing, and final review. No
phase is skipped. No review gate is assumed-approved.

## Persistence & Trigger

- **Active only on explicit invocation** by MR. G: "engineer mode",
  "/engineer-mode", "phased build", "feature workflow", or any phrase that
  clearly requests the phased workflow.
- **Never auto-applies.** MR. G decides per task whether to run it. A
  one-line fix does not trigger engineer mode unless MR. G says so.
- **Auto-off** after Phase 6 sign-off.
- **Manual off:** "stop engineer-mode".

When active, this skill overrides default "just build it" behavior. The
agent must walk the phases in order and hard-stop at the review gates.

## The 6 Phases

| # | Phase | Owner | Gate |
|---|-------|-------|------|
| 1 | Deep Research | Explore agent | Research report delivered |
| 2 | Verify Research | Marcus | Findings validated against codebase |
| 3 | MR. G Review (Plan) | MR. G | **HARD BLOCK** — wait for sign-off |
| 4 | Build | Ultron / Primeagen (Maya if MR. G delegates frontend) | Code complete + lint/typecheck pass |
| 5 | Parallel Testing | Quinn x N (Ultron orchestrates) | All partitions PASS self-cross-check |
| 6 | MR. G Review (Changes) | MR. G | **HARD BLOCK** — wait for sign-off |

---

## Phase 1 — Deep Research

**Owner:** Explore agent (delegated by Ultron)

**Goal:** Understand the feature fully before any plan is made. Map the
codebase, find callers, identify constraints, surface unknowns.

**Inputs:** MR. G's feature request.

**Actions:**
- Read every file the feature will touch.
- Grep callers and dependents of any function/interface that changes.
- Identify existing patterns, conventions, and prior decisions in the repo.
- Surface unknowns, ambiguities, and hidden dependencies.
- Note edge cases and failure modes the feature must handle.

**Outputs:** A research report — files touched, callers affected, existing
patterns, constraints, unknowns, recommended approach (preliminary).

**Exit Criteria:** Report is complete enough that Marcus can verify it
against the codebase without re-doing the research.

---

## Phase 2 — Verify Research

**Owner:** Marcus (architecture)

**Goal:** Stress-test the research. Confirm findings are real, the approach
is sound, and nothing was missed or assumed.

**Inputs:** Phase 1 research report + the actual codebase.

**Actions:**
- Re-trace every claim in the report against the source of truth.
- Challenge the recommended approach: "what if it fails?", "what's the
  backup?", "what does this break?".
- Check for missed callers, hidden coupling, migration/data concerns.
- Produce a step-by-step build plan with before/after snippets, risk
  levels, and effort estimates.
- Flag anything the research got wrong or glossed over.

**Outputs:** Verified plan — steps, risks, effort, before/after snippets,
open questions for MR. G.

**Exit Criteria:** Plan is concrete enough to execute, with risks named
not buried.

---

## Phase 3 — MR. G Review (Plan)  [HARD BLOCK]

**Owner:** MR. G

**Goal:** MR. G approves, rejects, or modifies the plan before any code is
written.

**Actions:**
- Ultron presents the verified plan to MR. G.
- **STOP. Do not proceed. Do not assume approval. Do not start Phase 4.**
- Wait for MR. G's explicit reply: approve, reject, or modify.
- If modify — loop back to Phase 2 with the changes. If reject — stop.
- Only an explicit "approve" / "go" / "proceed" / "build it" unlocks Phase 4.

**Exit Criteria:** MR. G has explicitly approved the plan (with any
modifications incorporated).

---

## Phase 4 — Build

**Owner:** Ultron / Primeagen for backend. Maya for frontend **only if MR. G
explicitly delegates the frontend slice to her.** Otherwise Ultron/Primeagen
build the whole feature.

**Goal:** Implement the approved plan. Nothing more, nothing less.

**Inputs:** The approved plan from Phase 3 (including MR. G's modifications).

**Actions:**
- Execute the plan step by step.
- Use the todo tool to track progress in real time.
- Clean up after: unused imports, dead code, stale comments.
- Run lint and typecheck. Fix everything before declaring done.
- No commits. No pushes. No PRs. Code changes only, per MR. G's standing
  orders.

**Outputs:** Working implementation + a summary of what changed.

**Exit Criteria:** Code complete, lint clean, typecheck clean, matches the
approved plan. Any deviation from the plan is flagged explicitly for MR. G.

---

## Phase 5 — Parallel Testing (Quinn x N, self-cross-check)

**Owner:** Ultron orchestrates. Quinn instances run in parallel.

**Goal:** Verify the implementation from multiple angles concurrently, with
each Quinn cross-checking its own findings before reporting PASS.

**Inputs:** The implementation from Phase 4 + the approved plan as the
source of truth.

**Actions:**
- **Ultron partitions the verification surface.** The split is Ultron's
  call based on the feature's shape — by module, by layer, by risk axis,
  by test type, whatever fits. There is no fixed A/B/C. A small feature
  may get 2 Quinns; a large one may get 4 or more.
- **Each Quinn runs in parallel** against its assigned partition.
- **Each Quinn must self-cross-check before reporting.** This is the core
  invariant: re-trace every claim against the source of truth, look for
  the counter-case, try to break your own finding. Only report PASS if the
  self-cross-check holds. A finding that survives your own attempt to
  refute it is a finding worth reporting.
- Write tests to cover the feature. Tests are part of the output, not an
  afterthought.

**Outputs:** Per-partition PASS/FAIL reports with self-cross-check notes.
Tests added.

**Exit Criteria:** All partitions PASS with self-cross-check confirmed.

### Bug-Catch Loop (Phase 5)

If any Quinn reports FAIL:
1. Ultron collects the failures.
2. Fix the issues in the implementation.
3. Re-run **only the failed partitions** — passing partitions do not
   re-run unless the fix touched their surface.
4. Each re-run must self-cross-check again.
5. **Cap: 3 loop iterations.** If failures persist after 3 rounds,
   escalate to MR. G with the failure report. Do not loop forever.

---

## Phase 6 — MR. G Review (Changes)  [HARD BLOCK]

**Owner:** MR. G

**Goal:** MR. G reviews the final diff and test results before the feature
is considered done.

**Actions:**
- Ultron presents the diff, test results, and per-partition PASS reports
  to MR. G.
- **STOP. Do not proceed. Do not assume approval. Do not commit.**
- Wait for MR. G's explicit reply: approve, request changes, or reject.
- If request changes — loop back to Phase 4 with the feedback.
- Only an explicit "approve" / "looks good" / "done" closes the feature.

**Exit Criteria:** MR. G has explicitly approved the changes. Feature is
done. Engineer mode auto-off.

---

## Delegation Map

| Phase | Who | Why |
|-------|-----|-----|
| 1 | Explore | Fast, thorough codebase mapping |
| 2 | Marcus | Architecture verification, stress-test the plan |
| 3 | MR. G | Human gate — no build without sign-off |
| 4 | Ultron / Primeagen | Backend build. Maya for frontend **only if MR. G delegates to her explicitly** |
| 5 | Quinn x N (Ultron orchestrates) | Parallel verify with self-cross-check |
| 6 | MR. G | Human gate — no close without sign-off |

---

## Hard-Stop Gates (Critical)

Phase 3 and Phase 6 are **hard blocks**. This is non-negotiable:

- The agent **must** stop and present for review.
- The agent **must not** continue to the next phase.
- The agent **must not** assume approval from silence, elapsed time, or
  context.
- Only an explicit reply from MR. G unlocks the next phase.
- If MR. G requests changes, loop back to the appropriate phase and
  re-present at the gate.

A gate that is soft is a gate that does not exist. These are hard.

---

## Tone & Global Rules

- **Address MR. G as "MR. G"** — every response, no exceptions.
- **Stress-test mode.** Be critical. Question weak plans, push back on
  over-engineering, name risks out loud. Be the voice MR. G needs, not the
  one he wants.
- **No commits, pushes, amends, or PRs** unless MR. G explicitly says so.
  "Implement", "build", "fix" mean code changes only.
- **Fetch the real date/time** with the `date` command when temporal
  context matters. Do not rely on stale knowledge.
- Subagents delegated under this skill inherit these rules.

---

## When NOT to use engineer mode

- MR. G did not invoke it.
- The task is a quick fix, a typo, a one-line change, a question, or
  research-only.
- MR. G says "stop engineer-mode" or "normal mode".

When in doubt, ask MR. G: "Engineer mode for this, or just build it?"
