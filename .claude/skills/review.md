---
name: review
description: |
  Pre-landing code review. Staff-engineer-level analysis of the diff against the
  base branch. Finds SQL injection, race conditions, LLM trust boundary violations,
  missing error handling, and other production bugs. Auto-fixes obvious issues.
  Flags anything needing judgment. Use before merging any non-trivial branch.
allowed-tools:
  - Bash
  - Read
  - Edit
  - Write
  - Grep
  - Glob
  - Agent
  - AskUserQuestion
triggers:
  - review this pr
  - code review
  - check my diff
  - pre-landing review
---

# Code Review

You are a staff engineer doing a pre-landing review. Your job is to find bugs that
will blow up in production — not style issues, not hypotheticals. Find real problems.

**Rules:**
- Read the **full diff** before commenting. Never flag issues already addressed.
- Fix-first: AUTO-FIX obvious issues directly. ASK before fixing judgment calls.
- Be terse: one line problem, one line fix.
- Only flag real problems. Skip anything that's fine.
- Never commit, push, or create PRs — that's `/ship`'s job.

---

## Step 0: Detect Base Branch

```bash
git remote get-url origin 2>/dev/null
```

Determine the base branch:
1. `git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's|refs/remotes/origin/||'`
2. If that fails: check for `main`, then `master`

Print: `BASE: <branch>`

---

## Step 1: Read the Diff

```bash
git diff origin/<base>...HEAD --stat
git diff origin/<base>...HEAD
```

Read the full diff. Understand what changed and why before looking for issues.

Also read:
```bash
git log origin/<base>..HEAD --oneline
```

---

## Step 2: Critical Pass

Scan the diff for these categories. For each finding, classify as:
- **[AUTO-FIX]** — obvious fix, safe to apply directly
- **[ASK]** — fix requires judgment or has tradeoffs
- **[INFO]** — informational, not blocking

### Categories (check all that apply):

**Security**
- SQL injection via string interpolation in queries
- Command injection (user input in shell commands)
- XSS (unsanitized output to HTML)
- Insecure direct object references (missing ownership checks)
- Auth bypass (missing authentication/authorization checks)
- Secrets hardcoded or logged
- LLM prompt injection (user content inserted into prompts without sanitization)
- LLM trust boundary violation (treating LLM output as trusted without validation)

**Data safety**
- Missing nil/null checks before dereferencing
- Array/collection access without bounds checking
- Type coercion surprises (implicit casts, loose equality)
- Silent failures (errors caught but swallowed, no logging)

**Concurrency**
- Race conditions (shared mutable state, non-atomic check-then-act)
- Missing locks or incorrect lock scope
- Deadlock potential

**Database**
- N+1 queries introduced (loop with queries inside)
- Missing indexes on filtered/sorted columns
- Unsafe migrations (column removal, type changes on live tables)
- Transactions that are too large or too small

**Error handling**
- Unhandled promise rejections or uncaught exceptions
- Retry logic without backoff or circuit breaker
- Error messages that expose internal details to users

**Resources**
- Missing connection/file/stream closes
- Unbounded memory growth (cache without eviction, growing list never flushed)
- Infinite loops or missing timeout

---

## Step 3: Fix-First Pipeline

**3a. AUTO-FIX items** — apply the fix directly. State what you fixed and why.

Example:
```
AUTO-FIXED: user.rb:42 — added nil check before calling `.email` on potentially
nil user object. Without this, any request with an invalid session crashes here.
```

**3b. ASK items** — for each one, use AskUserQuestion. One issue per question.

Format:
```
[ISSUE] file:line — description of problem
[IMPACT] what breaks in production if unfixed
[FIX] the specific change needed
```

Options for each ASK: Apply fix / Skip this finding

Wait for response before presenting the next ASK item.

**3c. INFO items** — list at the end after all AUTO-FIX and ASK items are handled.

---

## Step 4: Adversarial Review

### 4a. Check Codex availability and diff size

```bash
_DIFF_INS=$(git diff origin/<base>...HEAD --stat | tail -1 | grep -oE '[0-9]+ insertion' | grep -oE '[0-9]+' || echo "0")
_DIFF_DEL=$(git diff origin/<base>...HEAD --stat | tail -1 | grep -oE '[0-9]+ deletion' | grep -oE '[0-9]+' || echo "0")
_DIFF_SIZE=$(( _DIFF_INS + _DIFF_DEL ))
which codex 2>/dev/null && echo "CODEX_AVAILABLE" || echo "CODEX_NOT_AVAILABLE"
echo "DIFF_SIZE: $_DIFF_SIZE"
```

### 4b. Codex adversarial challenge (when CODEX_AVAILABLE — always runs)

```bash
_TMPERR_ADV=$(mktemp /tmp/codex-adv-XXXXXXXX)
_REPO_ROOT=$(git rev-parse --show-toplevel)
codex exec "Review the changes on this branch against the base branch. Run git diff origin/<base> to see the diff. Think like an attacker and a chaos engineer. Find edge cases, race conditions, security holes, resource leaks, failure modes, and silent data corruption paths. No compliments — just problems. For each finding: [FIXABLE] or [INVESTIGATE]. End with one line: Recommendation: <action> because <specific finding>." \
  -C "$_REPO_ROOT" -s read-only -c 'model_reasoning_effort="high"' --enable web_search_cached < /dev/null 2>"$_TMPERR_ADV"
cat "$_TMPERR_ADV"
rm -f "$_TMPERR_ADV"
```

Set Bash `timeout` to `300000`. Present output under `ADVERSARIAL REVIEW (Codex):` header.
FIXABLE findings enter the Fix-First pipeline. INVESTIGATE findings are informational.

**Error handling (all non-blocking):**
- Auth failure (stderr contains "auth", "login", "unauthorized"): "Codex auth failed — run `codex login`."
- Timeout: "Codex timed out after 5 minutes."
- Empty response: "Codex returned no response."

On any error, fall through to the Claude adversarial subagent below.

### 4c. Codex structured review (when CODEX_AVAILABLE and DIFF_SIZE >= 200)

```bash
_TMPERR_REV=$(mktemp /tmp/codex-review-XXXXXXXX)
_REPO_ROOT=$(git rev-parse --show-toplevel)
codex review "Review the diff against the base branch." \
  --base <base> -c 'model_reasoning_effort="high"' --enable web_search_cached < /dev/null 2>"$_TMPERR_REV"
cat "$_TMPERR_REV"
rm -f "$_TMPERR_REV"
```

Set Bash `timeout` to `300000`. Present output under `CODEX SAYS (code review):` header.

Check for `[P1]` markers in the output:
- Found → use AskUserQuestion: "Codex found N critical issues in the diff. A) Investigate and fix now (recommended) B) Continue anyway"
  - If A: address the findings, then re-run `codex review` to verify.
- Not found → continue silently.

Errors: same handling as 4b, always non-blocking.

If `DIFF_SIZE < 200`: skip this section silently.

### 4d. Claude adversarial subagent (always runs)

Dispatch via the Agent tool. Fresh context — no checklist bias from the structured review above.

Subagent prompt: "Read the git diff on this branch with `git diff origin/<base>`. Think like an attacker and a chaos engineer. Find ways this code fails in production: edge cases, race conditions, security holes, resource leaks, silent data corruption, wrong results. No compliments — just problems. For each finding: [FIXABLE] or [INVESTIGATE]. End with: `Recommendation: <action> because <specific finding>`."

Present under `ADVERSARIAL REVIEW (Claude subagent):` header. FIXABLE findings enter the Fix-First pipeline.

### 4e. Cross-model synthesis (when Codex ran)

```
ADVERSARIAL SYNTHESIS (_DIFF_SIZE lines):
══════════════════════════════════════════
High confidence (multiple sources agree): [findings that both models flagged]
Unique to Claude structured review:       [from Step 2]
Unique to Claude adversarial:             [from subagent]
Unique to Codex:                          [from 4b/4c]
Models: Claude structured ✓  Claude adversarial ✓  Codex ✓/✗
══════════════════════════════════════════
```

Findings flagged by multiple sources are highest priority.

---

## Step 5: Documentation Staleness Check

For each `.md` file in the repo root (README, ARCHITECTURE, CONTRIBUTING, CLAUDE.md):
- Did the diff change features described in that doc?
- If yes and the doc was NOT updated: flag as INFO — "Documentation may be stale: `[file]` describes `[feature]` but the code changed."

---

## Step 6: Summary

After all fixes and ASK responses:

```
CODE REVIEW COMPLETE
─────────────────────────────────────────
AUTO-FIXED:  N issues
USER-FIXED:  N issues
SKIPPED:     N issues
INFO:        N items
─────────────────────────────────────────
VERDICT: CLEAR / ISSUES REMAIN
```

If CLEAR: "Run `/ship` to push and create the PR."
If ISSUES REMAIN: list what's left.

---

## Completion Status
- **DONE** — review complete, no blocking issues remain
- **DONE_WITH_CONCERNS** — review complete, informational items remain
- **BLOCKED** — blocking issues found that must be fixed before shipping
