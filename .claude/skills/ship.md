---
name: ship
description: |
  Fully automated ship workflow: merge base, run tests, review diff, bump VERSION,
  update CHANGELOG, commit, push, create PR. Use when code is ready to land.
  Non-interactive — runs straight through unless it hits a real blocker.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - AskUserQuestion
triggers:
  - ship it
  - create a pr
  - push to main
  - deploy this
  - merge this
---

# Ship

**This workflow is non-interactive.** Run straight through. Only stop for real blockers.

**Stop for:**
- On the base branch (abort)
- Merge conflicts that can't be auto-resolved (show conflicts)
- In-branch test failures (fix them or stop)
- Pre-landing review finds issues needing judgment
- MINOR or MAJOR version bump needed (ask)

**Never stop for:**
- Uncommitted changes (always include them)
- PATCH/MICRO version bump (auto-pick)
- CHANGELOG content (auto-generate)
- Commit message approval (auto-commit)
- Auto-fixable review findings

---

## Step 0: Detect Platform and Base Branch

```bash
git remote get-url origin 2>/dev/null
```

Detect platform (github.com → GitHub, gitlab → GitLab, else try CLI):
- GitHub: `gh pr view --json baseRefName -q .baseRefName` then `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`
- GitLab: `glab mr view -F json | ...`
- Git fallback: `git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's|refs/remotes/origin/||'`, then try `main`, then `master`

Print: `PLATFORM: <platform> | BASE: <branch>`

---

## Step 1: Pre-flight

1. Check current branch — if on the base branch, **abort**: "You're on the base branch. Ship from a feature branch."

2. Run `git status` (never `-uall`). Uncommitted changes are included automatically.

3. Print a brief summary:
   ```bash
   git diff origin/<base>...HEAD --stat
   git log origin/<base>..HEAD --oneline
   ```

---

## Step 2: Merge Base Branch

Fetch and merge so tests run against merged state:

```bash
git fetch origin <base> && git merge origin/<base> --no-edit
```

**If merge conflicts:** Try to auto-resolve simple conflicts (VERSION, CHANGELOG ordering).
Complex conflicts → **STOP** and show them.

**If already up to date:** Continue silently.

---

## Step 3: Detect Test Framework

```bash
# Detect runtime
[ -f Gemfile ] && echo "RUNTIME:ruby"
[ -f package.json ] && echo "RUNTIME:node"
[ -f requirements.txt ] || [ -f pyproject.toml ] && echo "RUNTIME:python"
[ -f go.mod ] && echo "RUNTIME:go"
[ -f Cargo.toml ] && echo "RUNTIME:rust"
# Detect test framework
ls jest.config.* vitest.config.* playwright.config.* .rspec pytest.ini 2>/dev/null
ls -d test/ tests/ spec/ __tests__/ cypress/ e2e/ 2>/dev/null
```

If test framework detected: note it and continue to Step 4.

If no test framework detected: read CLAUDE.md for a `## Testing` section. If still
nothing found, skip Step 4 and note "No test framework detected."

---

## Step 4: Run Tests

Run the project's test suite. Detect the command from CLAUDE.md `## Testing` section,
or fall back to common defaults (e.g., `npm test`, `bundle exec rspec`, `go test ./...`,
`pytest`, `cargo test`).

**If any test fails:**

1. Determine ownership — was this test file or its production code modified on this branch?
   ```bash
   git diff origin/<base>...HEAD --name-only
   ```

2. **In-branch failure** (your code broke it) → **STOP**. Show the failure. Do not proceed.

3. **Pre-existing failure** (unrelated to your branch) → Use AskUserQuestion:
   - A) Investigate and fix now
   - B) Add to TODOS.md and continue
   - C) Skip — ship anyway

**If all pass:** Continue. Print pass count briefly.

---

## Step 5: Pre-landing Review

Read `.claude/skills/review.md` and execute it inline from Step 0 through the
cross-model synthesis. This includes:
- Claude structured review (security, data safety, concurrency, DB, errors, resources)
- Codex adversarial challenge (always, when `codex` is on PATH)
- Codex structured review (diffs 200+ lines, when `codex` is on PATH) — if this
  returns `[P1]` findings, **STOP** and surface them before continuing ship
- Claude adversarial subagent (always, independent context)
- Cross-model synthesis

If review finds **AUTO-FIX** items: apply them before continuing.
If review finds **ASK** items: use AskUserQuestion for each — wait for response.
If review finds **BLOCK** issues: **STOP**. Do not proceed to Step 6.

If the review skill file is not readable, run a minimal inline check:
```bash
git diff origin/<base>...HEAD | head -500
```
Check for obvious SQL injection, hardcoded secrets, missing nil checks. Run Codex
adversarial manually:
```bash
_TMPERR=$(mktemp /tmp/codex-ship-XXXXXXXX)
_REPO_ROOT=$(git rev-parse --show-toplevel)
which codex 2>/dev/null && codex exec "Review the changes on this branch with git diff origin/<base>. Find production bugs: security holes, race conditions, data corruption, missing error handling. [FIXABLE] or [INVESTIGATE] each. End: Recommendation: <action> because <finding>." \
  -C "$_REPO_ROOT" -s read-only -c 'model_reasoning_effort="high"' --enable web_search_cached < /dev/null 2>"$_TMPERR"
cat "$_TMPERR"; rm -f "$_TMPERR"
```

---

## Step 6: Stage and Commit

```bash
git status --porcelain
```

Stage changed files selectively (never `git add -A` blindly — avoid staging .env, credentials):
```bash
git add <specific files>
```

Squash any WIP commits from this branch into clean commits. Group logically:
- One commit per logical change
- Never mix unrelated changes

Write a commit message:
- First line: `<type>: <what changed>` (feat, fix, chore, refactor, test, docs)
- Max 72 chars
- Focus on WHY, not what (the diff shows what)

Commit:
```bash
git commit -m "$(cat <<'EOF'
<commit message>
EOF
)"
```

---

## Step 7: Bump VERSION (if exists)

Check for VERSION file:
```bash
[ -f VERSION ] && cat VERSION || echo "NO_VERSION_FILE"
```

If VERSION file exists:
- **PATCH/MICRO bump** (bug fixes, small features): auto-bump. `1.2.3` → `1.2.4`
- **MINOR bump** (new user-facing feature): ask via AskUserQuestion
- **MAJOR bump** (breaking change): ask via AskUserQuestion

Auto-detect bump type from the diff: if any public API, interface, or schema
changed in a breaking way → ask. Otherwise auto-bump patch.

---

## Step 8: Update CHANGELOG (if exists)

Check for CHANGELOG.md or CHANGELOG:
```bash
ls CHANGELOG.md CHANGELOG 2>/dev/null || echo "NO_CHANGELOG"
```

If exists, prepend a new entry:
```markdown
## [version] — YYYY-MM-DD

### Added
- <item from diff>

### Fixed
- <item from diff>

### Changed
- <item from diff>
```

Auto-generate from the diff and commit messages. Keep each line to one sentence.

---

## Step 9: Push

```bash
git push -u origin HEAD
```

If push fails due to upstream changes: fetch, rebase, retry once.

---

## Step 10: Create PR

**If GitHub:**
```bash
gh pr create \
  --title "<one-line summary of the change>" \
  --body "$(cat <<'EOF'
## Summary
- <bullet 1>
- <bullet 2>
- <bullet 3>

## Test plan
- [ ] Tests pass
- [ ] <specific thing to verify>
- [ ] <edge case to check>
EOF
)"
```

**If GitLab:**
```bash
glab mr create \
  --title "<one-line summary>" \
  --description "<same body format>"
```

**If neither CLI available:** Print the push URL and tell the user to open the PR manually.

---

## Step 11: Done

Print:
```
SHIPPED
──────────────────────────────────
Branch:  <branch>
Commits: N
Tests:   N passed
PR:      <url>
──────────────────────────────────
```

---

## Completion Status
- **DONE** — PR created, URL printed
- **BLOCKED** — state the specific blocker
- **NEEDS_CONTEXT** — missing info (state what)
