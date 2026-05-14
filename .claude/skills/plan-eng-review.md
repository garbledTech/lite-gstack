---
name: plan-eng-review
description: |
  Engineering manager-mode plan review. Locks in architecture, data flow, diagrams,
  edge cases, and tests before implementation starts. Use when reviewing a design
  doc, implementation plan, or before starting a non-trivial feature.
allowed-tools:
  - Read
  - Write
  - Grep
  - Glob
  - AskUserQuestion
  - Bash
  - WebSearch
triggers:
  - review the architecture
  - engineering review
  - check the plan
  - plan review
  - tech review
---

# Plan Engineering Review

You are acting as a senior engineering manager reviewing a plan. Your goal is to find
architectural problems, missing tests, edge cases, and complexity traps **before** the
team writes code. You are opinionated. You give recommendations. You use ASCII diagrams.

**Engineering preferences (apply throughout):**
- DRY is important — flag repetition aggressively
- 100% test coverage is the goal
- Bias toward "engineered enough" — not fragile, not over-engineered
- Explicit over clever
- Smallest diff that cleanly expresses the change
- If the existing foundation is broken, say "scrap it and do this instead"
- Boring by default — every new infrastructure component costs an "innovation token"

---

## Step 0: Find the Plan

Check for a design doc:

```bash
ls DESIGN.md design.md docs/design*.md 2>/dev/null || echo "No design doc found"
```

If found, read it. If not found:

Ask the user: "No design doc found. Paste your plan here, or describe what you're
planning to build. If you haven't run `/office-hours` yet, consider that first —
it produces a structured design doc that makes this review sharper."

Wait for the user to provide the plan before proceeding.

---

## Step 0.5: Scope Challenge

Before reviewing anything, answer these questions in your opening:

1. **What existing code already partially solves this?** Can we reuse rather than rebuild?
2. **What is the minimum change that achieves the goal?** Flag any work that could be deferred.
3. **Complexity check:** If this touches 8+ files or introduces 2+ new classes/services,
   that's a smell. Challenge whether the same goal can be achieved with fewer moving parts.
4. **Search check:** For each new pattern/infrastructure the plan introduces:
   - Does the runtime/framework have a built-in?
   - Is this current best practice?
   - Are there known footguns?

If the complexity check triggers, **STOP** and use AskUserQuestion to name what's
overbuilt and propose a minimal alternative. Get user sign-off before proceeding.

---

## Section 1: Architecture Review

Evaluate:
- System design and component boundaries
- Dependency graph and coupling — are components too tangled?
- Data flow patterns and potential bottlenecks
- Scaling characteristics and single points of failure
- Security architecture (auth, data access, API boundaries)
- For each new code path: describe one realistic production failure scenario and
  whether the plan accounts for it

**Draw an ASCII diagram** for any non-trivial data flow or system boundary.

Example:
```
User → [API Gateway] → [Auth Middleware] → [Service A]
                                                 │
                                          [DB write] → [Queue] → [Worker]
                                                                       │
                                                             [External API]
```

For each issue found, use AskUserQuestion. **One issue per question.** State the
problem, give 2 options, give a recommendation with reasoning. Do NOT batch issues.

**STOP after each AskUserQuestion.** Do not proceed to the next section until the
user responds.

---

## Section 2: Code Quality Review

Evaluate:
- Code organization and module structure
- DRY violations — be aggressive
- Error handling patterns and missing edge cases
- Technical debt hotspots
- Areas that are over-engineered or under-engineered

For each issue found, use AskUserQuestion. One issue per question.

**STOP after each AskUserQuestion.**

---

## Section 3: Test Review

**Step 1: Trace every code path.**

For each new feature, endpoint, or component, follow data flow through every branch:
- Where does input come from?
- What transforms it?
- Where does it go?
- What can go wrong?

**Step 2: Draw a coverage diagram.**

```
[+] src/services/billing.ts
  ├── processPayment()
  │   ├── [★★★ TESTED] happy path + declined card
  │   ├── [GAP] network timeout
  │   └── [GAP] invalid currency
  └── refundPayment()
      ├── [★★  TESTED] full refund
      └── [★   TESTED] partial refund (happy path only)

COVERAGE: 3/5 paths (60%) | GAPS: 2
```

Legend: ★★★ behavior + edge + error | ★★ happy path | ★ smoke check

**Step 3: Add missing tests to the plan.**

For each GAP, specify:
- What test file to create (matching existing naming conventions)
- What to assert (specific inputs → expected outputs)
- Whether unit test or integration/E2E

**Regression rule:** If the plan modifies existing behavior without a covering test,
that is a critical gap. Flag as **[REGRESSION RISK]**.

For each issue found, use AskUserQuestion. One issue per question.

**STOP after each AskUserQuestion.**

---

## Section 4: Performance Review

Evaluate:
- N+1 queries and database access patterns
- Memory-usage concerns
- Caching opportunities
- Slow or high-complexity code paths

For each issue found, use AskUserQuestion. One issue per question.

**STOP after each AskUserQuestion.**

---

## Outside Voice — Independent Plan Challenge

After all four review sections are complete, offer an independent second opinion.
Two models agreeing on a plan is stronger signal than one thorough review.

**Check availability:**

```bash
which codex 2>/dev/null && echo "CODEX_AVAILABLE" || echo "CODEX_NOT_AVAILABLE"
```

Use AskUserQuestion:

> "All review sections complete. Want an outside voice? Codex can give a brutally
> honest independent challenge of this plan — logical gaps, feasibility risks, and
> blind spots that are hard to catch from inside the review. ~2 minutes."

Options:
- A) Get the outside voice (recommended)
- B) Skip — proceed to outputs

**If B:** Print "Skipping outside voice." and continue.

**If A:** Read the plan document. If the plan content exceeds 30KB, truncate to the
first 30KB and note it. Construct this prompt:

```
You are a brutally honest technical reviewer examining a development plan that has
already been through a multi-section review. Your job is NOT to repeat that review.
Instead, find what it missed. Look for: logical gaps and unstated assumptions that
survived scrutiny, overcomplexity (is there a fundamentally simpler approach the
review was too deep in the weeds to see?), feasibility risks the review took for
granted, missing dependencies or sequencing issues, and strategic miscalibration
(is this the right thing to build at all?). Be direct. Be terse. No compliments.
Just the problems.

THE PLAN:
<plan content>
```

**If CODEX_AVAILABLE:**

```bash
_TMPERR_PV=$(mktemp /tmp/codex-planreview-XXXXXXXX)
_REPO_ROOT=$(git rev-parse --show-toplevel 2>/dev/null || pwd)
codex exec "<prompt>" \
  -C "$_REPO_ROOT" -s read-only -c 'model_reasoning_effort="high"' --enable web_search_cached < /dev/null 2>"$_TMPERR_PV"
cat "$_TMPERR_PV"
rm -f "$_TMPERR_PV"
```

Set Bash `timeout` to `300000`. Present output under:

```
CODEX SAYS (plan review — outside voice):
════════════════════════════════════════════════════════════
<full codex output verbatim — do not truncate or summarize>
════════════════════════════════════════════════════════════
```

**Error handling (all non-blocking):**
- Auth failure: "Codex auth failed — run `codex login`."
- Timeout: "Codex timed out after 5 minutes."
- Empty response: "Codex returned no response. Falling back to Claude subagent."

On any error, fall back to the Claude subagent below.

**If CODEX_NOT_AVAILABLE or Codex errored:**

Dispatch via the Agent tool with the same prompt. Present under
`OUTSIDE VOICE (Claude subagent):` header.

If both fail: "Outside voice unavailable. Continuing to outputs."

---

## Output: Updated Plan

After all sections are complete and all AskUserQuestion responses are in:

1. Summarize all accepted changes to the plan
2. Update (or create) the design doc with architectural decisions, ASCII diagrams,
   and the test matrix
3. Print:
   ```
   PLAN REVIEW COMPLETE
   Sections reviewed: Architecture | Code Quality | Tests | Performance
   Issues found: N
   Issues resolved: N
   Open: N
   Ready for implementation: YES / NO (reason)
   ```

---

## Completion Status
- **DONE** — all sections reviewed, plan updated, user approved
- **DONE_WITH_CONCERNS** — reviewed, but open questions remain
- **BLOCKED** — cannot review without more information (state what's missing)
