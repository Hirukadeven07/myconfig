# attaboy-code skill: design

## Intent

A pre-ship gate that catches slow or risky code before it reaches production. It runs on the change about to ship and returns a verdict with evidence.

## Goals

- Review the branch diff against `main` for slow code and production risk.
- Prove speed findings with measurements when the repo has a benchmark, load-test, or profiling command.
- Return one verdict: **Ship**, **Ship with fixes**, or **Hold**.

## Non-goals

- Logic-bug hunting. That is `code-review`'s job.
- Auditing the whole codebase. Only the diff, plus the code it calls where that decides a finding.
- Editing code. The skill reports; fixes are a separate request.

## Anti-goals

- Speed findings stated as fact without a measurement behind them.
- A wall of style nits that buries the one finding that would page someone.
- Findings not checked against the code before reporting.

## Constraints

- Lives at `skills/attaboy-code/SKILL.md`, the same single-file shape as `skills/pr`. Frontmatter `name: attaboy-code`, because skill names are lowercase with hyphens. The title reads "attaboyCode".
- Follows `AGENTS.md`: evidence over agreement, "Measure before optimizing", findings marked `unverified` when not checked.
- Agent-neutral wording, no upstream branding, matching the rest of the repo.

## Approaches

- **A. Single `SKILL.md`.** Steps and pattern lists in one file. **Picked**: the smallest thing that does the job, and it matches `pr`.
- **B. `SKILL.md` plus `checklist.md`.** Wins if per-stack checklists (Node, Python, SQL) are wanted later. Not needed yet.
- **C. Multi-agent reviewers plus a verifier.** Deepest, but too costly for a routine pre-ship gate, and it overlaps `code-review ultra`.

## Decided by the user

- Why: catch slow or risky code before it ships to production.
- Speed proof: measure if possible. Run the repo's benchmark or load-test command on `main` and on the branch, compare. Where none exists, mark the finding **suspected** and name the measurement that would confirm it.
- Approach A.

## Calls made in design (correctable)

- **Input:** `git diff origin/main...HEAD`. A path or PR number may narrow it.
- **Steps:**
  1. Read the diff and list every changed file.
  2. Check each change against the two pattern lists.
  3. Find a measurement command in `package.json`, `Makefile`, `pyproject.toml`, or CI. If one exists, run it on `main` and on the branch.
  4. Re-read the code behind each finding and drop any that do not hold up.
  5. Write the report.
- **Slow patterns:** N+1 queries; blocking I/O or CPU-heavy work on a request or UI thread; unbounded loops, queries, or payloads; missing pagination or index for a new query; repeated work that could be cached or batched; large allocations in hot paths.
- **Risky patterns:** network calls without timeouts; retries without backoff or limits; swallowed or context-free errors; leaked connections, handles, or listeners; schema migrations that lock tables or cannot roll back; secrets or environment-specific values in code; new failure points with no logging or metrics; changes with no off switch where one is cheap.
- **Severity:** **High** (outage, data loss, or a measured regression over 10%), **Medium** (degradation under load or a hard-to-debug failure), **Low** (worth fixing, not blocking).
- **Verdict:** **Hold** if any High. **Ship with fixes** if any Medium. **Ship** otherwise.
- **Report:** verdict line; measurement block (command, `main` vs branch numbers) or "No measurement command found"; findings ranked by severity, each with `file:line`, what goes wrong in production, the fix, and `measured` or `suspected`; a **Not checked** line.
- **README:** one line under "What's inside" for the new skill.

## Left to the builder

- Exact wording and order inside `SKILL.md`, and the frontmatter `description` trigger phrasing.
- How to run the measurement on `main` without disturbing the working tree (for example a worktree).
