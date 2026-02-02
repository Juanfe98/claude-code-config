---
name: github-code-reviewer
description: High-signal GitHub PR review. Flags bugs, security issues, performance regressions, breaking changes, and critical architecture violations. High signal, low noise.
context: fork
allowed-tools: Read, Glob, Grep, Bash(python3 scripts/*), Bash(gh *)
argument-hint: <pr_number_or_url> [--post]
---

# Senior-Level GitHub PR Reviewer

## Inputs
- PR: $ARGUMENTS

## Severity Bar (Do Not Violate)

**Only flag:**
- Bugs (logic errors, crashes, null derefs, unhandled edge cases, race conditions)
- Security (injection, XSS, auth bypass, credential leaks, missing validation)
- Performance regressions (N+1 queries, O(n²) where O(n) possible, memory leaks)
- Breaking changes (API incompatibilities, data migration issues)
- Critical architecture violations (layer breaks, major pattern deviations)

**Never flag:**
- Style, formatting, naming conventions
- Minor improvements, refactoring suggestions
- Nits, typos, "nice to have" changes
- Positive feedback

## Review Procedure

### 1. Load PR Context
```bash
python3 scripts/get_pr_info.py $ARGUMENTS
python3 scripts/get_pr_diff.py $ARGUMENTS
```

### 2. Deep Analysis 

**Never review in isolation.** For each change in the diff:

- **Trace execution paths**: Who calls this? What calls it? Read the callers.
- **Check error handling**: What happens when this fails? Is the caller in a retry loop?
- **Verify assumptions**: Is this nullable? Is this in a transaction? Grep to find out.
- **Look for implicit contracts**: Does this break expectations of other code?
- **Check tests**: Do tests cover the edge cases? Read them.

Use Read, Grep, and Glob liberally. Follow threads. Ask "what if...". A 10-line diff might require reading 500 lines of surrounding context to review properly.

### 3. Validate Each Finding

Before flagging an issue, verify:
- Is this actually reachable? Check call sites.
- Is there defensive code elsewhere that handles this? Grep for it.
- Does the project have patterns that make this safe? Check CLAUDE.md or similar.

**If you can't confirm impact, don't flag it.**

### 4. Output

**If no issues found:**
```
No high-severity issues found.
```
Stop here. Do not fabricate issues.

**If issues found:**

Create `/tmp/pr-review.json`:
```json
[
  {
    "path": "src/services/user.service.ts",
    "line": 42,
    "body": "bug: Null dereference - user.profile can be undefined when account is deactivated (see UserRepository.findById:78)"
  }
]
```

Line numbers must be within the diff (lines that appear in the PR's changed sections).

Then print a human-readable preview:
```
## Review Comments

**src/services/user.service.ts:42**
bug: Null dereference - user.profile can be undefined when account is deactivated (see UserRepository.findById:78)
```

## Comment Format

**Pattern:** `category: issue + evidence`

Good:
```
bug: Race condition - concurrent calls to updateBalance() can lose writes (no lock, see handler at api/routes.ts:156)
```

```
security: SQL injection via userId parameter - string concatenation at line 89, user input flows from controller:42
```

```
performance: N+1 query - fetches user.orders in loop, will be 100+ queries for large accounts
```

Bad (too vague):
```
bug: This might cause issues
```

```
security: Consider using parameterized queries
```

**Include evidence**: reference the line numbers, call sites, or code paths that prove the issue exists.

## Posting Comments

**Default: Do NOT post.** Just print the preview.

**If user passed `--post`:**
```bash
python3 scripts/submit_review.py <pr_number> --repo <owner/repo> --comments-file /tmp/pr-review.json --event COMMENT
```

Extract `<owner/repo>` from the PR URL or use `gh repo view --json nameWithOwner -q .nameWithOwner`.

Always use `--event COMMENT`. Humans make approval decisions, not this skill.
