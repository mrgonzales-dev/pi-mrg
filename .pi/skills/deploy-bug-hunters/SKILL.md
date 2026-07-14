---
name: deploy-bug-hunters
description: >
  A 4-phase, single-file bug dissection workflow. Ultron performs deep research,
  deploys 5 parallel Quinn instances to hunt bugs across syntax, logic, variables,
  behavior, and security/code smells, then verifies all findings with 2 cross-check
  Quinns. Nina writes the final inline bug-ref ledger at the top of the file with
  FILENAME_BUG_NNN annotations and inline markers at each bug location. Use when
  the user says "deploy bug hunters", "bug hunt this file", "/deploy-bug-hunters",
  "hunt bugs in <file>", or "bug sweep". Applies annotations directly to the
  source file.
---

# Deploy Bug Hunters

A targeted, single-file bug dissection workflow. Ultron first researches the
file deeply, then deploys 5 parallel Quinn instances each hunting a different
class of bug. Findings are cross-checked by 2 verification Quinns before Nina
writes the final inline bug-ref ledger into the source file.

## Trigger

- "deploy bug hunters on <file>"
- "bug hunt this file"
- "/deploy-bug-hunters <file>"
- "bug sweep <file>"
- "hunt bugs in <file>"

## The 4 Phases

| # | Phase | Owner | Output |
|---|-------|-------|--------|
| 1 | Deep Research | Ultron | Research brief: anatomy, callers, callees, data flow, git history |
| 2 | Parallel Bug Hunt | 5 Quinns (orchestrated by Ultron) | Per-Quinn structured bug reports |
| 3 | Cross-Check Verification | 2 Quinns + Ultron (adjudicator) | Verified, consolidated, deduplicated findings |
| 4 | Inline Ledger | Nina | Annotated source file with ledger + inline markers |

---

## Phase 1 — Ultron Dissects

**Owner:** Ultron (directly — no Explore agent)

**Goal:** Understand the target file completely before hunting bugs. Ultron
does the research himself so nothing is lost in delegation.

**Actions:**
- Read the entire file.
- Map every function, method, class, trait — what each does, its signature,
  its return type.
- Trace callers: who calls into this file? Grep the codebase.
- Trace callees: what does this file call? External APIs, DB queries, helpers.
- Map data flow: what comes in, what goes out, what state is mutated.
- Identify the file's role in the system (controller, model, trait, service,
  utility, etc.).
- Note any existing comments, TODOs, or known issues already in the file.
- Check git log for recent changes — what's been touched lately?

**Output:** A research brief covering:
- File purpose and role
- All functions/methods with signatures
- Caller map (who depends on this)
- Callee map (what this depends on)
- Data flow summary
- Recent git history
- Any red flags spotted during research

**Exit Criteria:** Enough context that each Quinn can hunt independently
without re-reading the codebase.

---

## Phase 2 — Ultron Deploys 5 Quinns

**Owner:** Ultron orchestrates. 5 Quinn instances run in parallel.

**Goal:** Find every bug, issue, smell, and problem in the file. Each Quinn
hunts a different category.

### Quinn Partitioning

| Quinn | Category | Hunts For |
|-------|----------|------------|
| Q1 | Syntax & Structure | Parse errors, missing semicolons, unmatched braces, wrong keywords, malformed strings, broken heredocs, incorrect use statements, namespace issues |
| Q2 | Logic & Edge Cases | Off-by-one errors, inverted conditions, missing null/empty checks, infinite loops, unreachable code, race conditions, wrong operator precedence, incorrect boolean logic |
| Q3 | Variables & Types | Undefined variables, wrong variable names (typos), type mismatches (string vs int), null safety violations, uninitialized variables, variable shadowing, wrong scope access, missing `$this->` |
| Q4 | Behavior & Contracts | Function doesn't do what its name/docblock says, wrong return type, side effects not documented, breaks caller expectations, violates existing patterns in the codebase, parameter ordering errors |
| Q5 | Security & Smells | SQL injection, XSS, unsanitized output, missing auth checks, hardcoded secrets, deprecated APIs, copy-paste duplication, overly complex conditionals, magic numbers |

### Quinn Instructions

Ultron gives each Quinn:
1. The full file contents.
2. The Phase 1 research brief.
3. Its specific hunting category (above).
4. The bug-ref naming convention: `{FILEBASENAME_UPPER}_BUG_{NNN}` (e.g.,
   `EMPLOYEELEAVEUTILITY_BUG_001`).

Each Quinn must:
- Scan the file line by line through its category lens.
- For every bug found, report: line number, severity (CRITICAL/HIGH/MEDIUM/LOW),
  the bug description, and a suggested fix.
- Do NOT report false positives. If unsure, mark confidence level.
- Self-cross-check: re-read the line and surrounding context to confirm the
  finding is real.

**Output per Quinn:** A structured list of findings:
```
BUG_REF: EMPLOYEELEAVEUTILITY_BUG_001
LINE: 142
SEVERITY: HIGH
CATEGORY: Logic
NOTE: Loop condition uses < instead of <=, skipping the last element.
SUGGESTED_FIX: Change `$i < count($arr)` to `$i <= count($arr)`.
CONFIDENCE: HIGH
```

**Exit Criteria:** All 5 Quinns have reported. No Quinn skipped.

---

## Phase 3 — Ultron Verifies with 2 Cross-Check Quinns

**Owner:** Ultron (orchestrator and adjudicator). 2 fresh Quinn instances.

**Goal:** Verify every finding from Phase 2 before anything is written to the
source file. No false positives, no missed bugs, no duplicates.

### Step 1 — Ultron Consolidates

Ultron takes all 5 Quinn reports and:
- Deduplicates: if two Quinns reported the same bug, merge into one entry
  using the most detailed report.
- Normalizes: ensures consistent formatting, numbering, and severity
  classification across all findings.
- Produces a single consolidated findings list.

### Step 2 — Deploy 2 Cross-Check Quinns

Ultron deploys 2 fresh Quinn instances (CQ1 and CQ2). Each receives:
- The consolidated findings list from Step 1.
- The full file contents.
- The Phase 1 research brief.

Each cross-check Quinn must independently, for every finding:
- **Confirm**: the bug is real and the line number is correct.
- **Refute**: the bug is a false positive, with a reason.
- **Adjust**: the severity is wrong, the suggested fix is incorrect, or the
  category should change.

**Output per cross-check Quinn:**
```
BUG_REF: EMPLOYEELEAVEUTILITY_BUG_001
VERDICT: CONFIRMED | REFUTED | ADJUSTED
REASON: (if refuted or adjusted) ...
ADJUSTED_SEVERITY: (if adjusted) ...
ADJUSTED_NOTE: (if adjusted) ...
```

### Step 3 — Ultron Adjudicates

Ultron compares CQ1 and CQ2's verdicts:

- **Both CONFIRMED**: finding is verified. Keep it.
- **Both REFUTED**: finding is discarded. Remove it.
- **One CONFIRMED, one REFUTED**: Ultron adjudicates. He re-reads the
  relevant code himself and makes the final call. If he confirms, it stays.
  If he refutes, it goes.
- **Either ADJUSTED**: Ultron reviews the adjustment. If both cross-check
  Quinns agree on the adjustment, apply it. If they disagree, Ultron
  adjudicates.

### Step 4 — Loop Until Clean

If Step 3 produces any changes (findings removed, adjusted, or new questions
raised), Ultron re-runs the cross-check Quinns on the updated list. This
loops until both cross-check Quinns return CONFIRMED for every remaining
finding with no disagreements.

**Exit Criteria:** A verified, consolidated, deduplicated findings list where
every entry has been independently confirmed by two cross-check Quinns (or
adjudicated by Ultron). Zero unverified findings.

---

## Phase 4 — Nina Creates Comments & Ledger

**Owner:** Nina

**Goal:** Write all verified findings into the source file as a bug-ref ledger
at the top of the file, with inline markers at each bug location. Only after
Phase 3 verification is complete.

**Precondition:** Phase 3 has produced a fully verified findings list. Nina
does not re-verify — she trusts the process and writes.

### Ledger Format (top of file, after `<?php` / opening comments)

```php
/**
 * ============================================================
 * BUG-REF LEDGER — deploy-bug-hunters | {DATE}
 * ============================================================
 *
 * EMPLOYEELEAVEUTILITY_BUG_001 [HIGH] Logic (L142)
 *   NOTE: Loop condition uses < instead of <=, skipping the last element.
 *   SUGGESTED: Change `$i < count($arr)` to `$i <= count($arr)`.
 *
 * EMPLOYEELEAVEUTILITY_BUG_002 [MEDIUM] Variable (L87)
 *   NOTE: Variable $employeId used but defined as $employeeId (typo).
 *   SUGGESTED: Rename to $employeeId.
 *
 * ============================================================
 */
```

### Inline Marker Format (at each bug line)

```php
$result = $i < count($arr); // EMPLOYEELEAVEUTILITY_BUG_001
```

Rules:
- Place the inline marker on the **exact line** of the bug, at the end of the
  line.
- If the line already has a comment, append after it:
  `// existing comment // EMPLOYEELEAVEUTILITY_BUG_001`
- If the bug spans multiple lines (e.g., a multi-line expression), place the
  marker on the **first** line of the span.
- If the bug is a *missing* line (something that should exist but doesn't),
  place the marker on the line **before** where the missing code should go,
  with a comment:
  `// EMPLOYEELEAVEUTILITY_BUG_003: MISSING — null check should be here`
- **Never alter the actual code — only add comments.** The file must still
  parse. Nina must verify the file parses after writing.

### Severity Color Code (in ledger)
- **CRITICAL**: Will cause runtime errors, data loss, or security breach.
- **HIGH**: Will cause incorrect behavior in production.
- **MEDIUM**: Bug under specific conditions, or code smell likely to cause
  bugs.
- **LOW**: Cosmetic, style, or minor inefficiency.

### Deduplication

Already handled in Phase 3. Nina writes exactly what the verified findings
list contains — no further deduplication needed.

### Final Summary

After writing the ledger, Nina reports to MR. G:
- Total bugs found
- By severity: CRITICAL N, HIGH N, MEDIUM N, LOW N
- By category: Syntax N, Logic N, Variable N, Behavior N, Security/Smell N
- The file path and the number of inline markers added

---

## Rules & Boundaries

- **Single file only.** This skill processes one file per invocation. If MR. G
  wants multiple files, invoke the skill once per file.
- **Read-only until Phase 4.** Phases 1, 2, and 3 read the file and produce
  reports. Phase 4 writes the ledger and markers. Never modify code logic.
- **The file must still parse after annotation.** Only add comments. Never
  change or remove existing code. Nina verifies this before reporting
  completion.
- **No commits, no pushes, no PRs.** Per MR. G's standing orders.
- **Confidence matters.** If a Quinn is unsure, it must say so. Low-confidence
  findings are still included but marked `CONFIDENCE: LOW`. The cross-check
  Quinns in Phase 3 will scrutinize these especially hard.
- **Phase 3 loops until clean.** If cross-check Quinns disagree, Ultron
  adjudicates and re-runs. No finding is written to the file until both
  cross-check Quinns agree (or Ultron has made a final call).
- **Cleanup is MR. G's responsibility.** The ledger and markers are designed
  to be deleted after bugs are fixed. This skill does not clean up.

---

## Example Invocation

```
MR. G: deploy bug hunters on app/Traits/EmployeeLeaveUtility.php

Ultron:
  → Phase 1: Ultron researches the file directly
  → Phase 2: 5 Quinns hunt in parallel — 18 raw findings
  → Phase 3: Ultron consolidates to 14 unique findings, deploys 2 cross-check
    Quinns. 2 findings refuted, 1 severity adjusted. Loop 2: all confirmed.
    Final: 12 verified findings.
  → Phase 4: Nina writes ledger + 12 inline markers to the file
  → Report: 12 bugs found (2 CRITICAL, 5 HIGH, 3 MEDIUM, 2 LOW)
```

---

## When NOT to use

- The file doesn't exist or is empty.
- MR. G says "stop" or "cancel".
- The file is a generated/compiled artifact (vendor, build output, minified JS).
- The file is binary or non-code (images, PDFs).
