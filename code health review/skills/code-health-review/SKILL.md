---
name: "code-health-review"
description: "Review and refactor code for bugs, security (OWASP + Trail of Bits methods), performance (loops, memory, third-party calls), redundancy and readability. Use for a full sweep at a project midpoint or end, a security review or audit, a diff/PR review, or as light checks after each feature while building."
---

# Code Health Review

Five lenses, applied in priority order: **Bugs → Security → Efficiency → Redundancy → Readability**. Never trade correctness or security for speed or brevity.

Security depth lives in `modules/` (loaded on demand, see Module router). Do not read modules you don't need.

## Pick a mode

- **Sweep**: user says "sweep", "audit", "security review", "review the codebase", "we're halfway/done", or invokes this skill directly. Whole project (or named dir).
- **Diff**: user gives a PR, branch, commit, or "review my changes". Review the diff only, with blast radius.
- **Continuous**: while building. After each feature/logical chunk lands (not every edit), run the Checkpoint on files touched in that chunk only. Stay quiet unless something is found.

If unclear: Sweep when invoked directly, Continuous otherwise.

## Lens checklists

### 1. Bugs
- Off-by-one, wrong bounds, empty/null/undefined inputs, unhandled edge cases
- Unhandled errors/rejections; swallowed exceptions; missing `await`
- Race conditions, shared mutable state, stale closures
- Wrong types/coercion, float equality, timezone/date mistakes
- Resource leaks (files, connections, listeners, timers not cleared)
- Logic that contradicts names/comments/tests

### 2. Security
Quick screen on every pass (details in modules):
- **Client exposure:** no credentials, API keys, tokens, private keys, DB connection strings, or other secrets in client-side code, build output, source maps, public env vars (`NEXT_PUBLIC_*`, `VITE_*`, `REACT_APP_*`), or committed `.env` files. Sensitive operations belong behind authenticated server-side endpoints. Verify the production bundle/artifacts, not just source.
- Injection (SQL/NoSQL/command/template/XSS), unescaped user input, SSRF, path traversal
- Missing or client-only authn/authz; IDOR; broken session/cookie settings
- Insecure defaults: fallback secrets, default creds, fail-open switches, debug flags, weak crypto, permissive CORS/ACLs
- Risky dependencies: unpinned, abandoned, typosquats, install scripts
- CI/CD: untrusted input in GitHub Actions expressions, `pull_request_target` checkouts, AI agent actions with broad tools
- LLM/agent features: prompt injection, excessive agency, unsafe output handling

### 3. Efficiency
- **Loops:** nested loops over same data → map/set lookup; repeated `.find`/`.includes` in loop; work that can be hoisted out; multiple passes that can merge into one
- **Space:** copying large structures needlessly; holding whole datasets when streaming/iterating works; unbounded caches/arrays
- **Third-party / network / DB calls:** calls inside loops (N+1) → batch; same call repeated → cache/memoize; sequential independent calls → parallelize; refetching unchanged data; missing pagination limits; heavy dependency used for one trivial function
- Only flag hot paths or measurable wins; no micro-optimizing cold code.

### 4. Redundancy
- Duplicated logic (≥2 copies) → extract shared function
- Dead code: unused functions, imports, vars, params, feature flags, commented-out blocks
- Reimplemented stdlib/existing-util behavior
- Over-abstraction: wrappers/layers with one caller that add nothing

### 5. Readability
- Unclear names; magic numbers/strings → named constants
- Long functions (>~40 lines) or deep nesting (>3) → early returns, extraction
- Inconsistent patterns/style across files
- Comments that restate code (remove) vs. missing "why" comments (add)

## Module router (security depth)

Read a module's `GUIDE.md` only when the trigger fires. Paths relative to this file. Each GUIDE links its own `references/` files; read those only as the guide directs. GUIDEs written for standalone use may mention plugin commands, subagents, or workflows that don't exist here: ignore those, follow the method inline. `{baseDir}` in a GUIDE means that module's own folder.

| Trigger | Module |
|---|---|
| Any security review/sweep (the core workflow, triage rubric, report format) | `modules/owasp/GUIDE.md` (+ `modules/owasp/reference/*` as it directs) |
| Unfamiliar codebase; need to understand assumptions/trust boundaries before hunting | `modules/tob-audit-context-building/GUIDE.md` |
| Reviewing a PR/commit/diff; blast radius; does the change reintroduce a fixed bug | `modules/tob-differential-review/GUIDE.md` |
| A candidate finding needs a TRUE/FALSE POSITIVE verdict | `modules/tob-fp-check/GUIDE.md` |
| A bug was just found; hunt other instances of the same root cause | `modules/tob-variant-analysis/GUIDE.md` |
| Reviewing API/config/library design for footguns (JS/TS, Python, Go, crypto, auth, config) | `modules/tob-sharp-edges/GUIDE.md` |
| Dependencies, lockfiles, npm/pip supply-chain risk | `modules/tob-supply-chain-risk-auditor/GUIDE.md` |
| `.github/workflows/*` or any AI agent action (Claude Code Action, Gemini CLI, Codex) in CI | `modules/tob-agentic-actions-auditor/GUIDE.md` |
| Automated scan wanted and `semgrep` is installed (or installable) | `modules/tob-semgrep/GUIDE.md` |
| Parsing/merging SARIF output from any scanner | `modules/tob-sarif-parsing/GUIDE.md` |
| Fallback secrets, default credentials, fail-open, weak crypto, debug leakage, permissive access | `modules/tob-insecure-defaults/references/*.md` (pick the matching file; no GUIDE, use as a checklist corpus) |

Tool availability: semgrep and the supply-chain scripts need CLI tools. Check with `which`; if absent and not installable, do the same review manually and say the scan was not run.

## Sweep procedure

1. **Map:** list files, entry points, dependencies, tests. Note language/framework conventions and lint/format config. For security, list where attacker-controlled data enters and where authn/authz is enforced (OWASP guide step 1). On unfamiliar code, use the audit-context-building module.
2. **Baseline:** run existing tests/linter/type-checker. Record failures before touching anything. Run `semgrep` if available.
3. **Review:** go file by file through the five lenses. For large projects, review modules in parallel (subagents) and merge findings. Security lens: follow the OWASP guide workflow and checklist; dependencies/CI via their modules.
4. **Triage before reporting:** every security candidate must pass the OWASP "Before Reporting a Finding" rubric (attacker-controlled input, reachable sink, no existing mitigation, real impact). Uncertain High findings → `tob-fp-check`. A confirmed finding → `tob-variant-analysis` for siblings.
5. **Report before editing:** table of findings:
   `| # | Severity (Critical/High/Med/Low) | Lens | File:line | Issue | Proposed fix |`
   Critical = exploitable security flaw or secret exposure; High = bug or data risk; Med = clear perf/redundancy win or defense-in-depth gap; Low = readability.
   Ask which to apply (default: all Critical + High + Med). Skip asking if user said "just fix it".
6. **Apply:** smallest safe change per finding, one concern at a time. Preserve public APIs/behavior unless the finding is a bug. Don't mix refactors with bug fixes in the same edit. If a secret was exposed, say it must be rotated (removing it from code is not enough).
7. **Verify:** rerun tests/linter/type-checker/scan; compare to baseline. Add a regression test for each bug fixed when a test setup exists. For client-exposure fixes, rebuild and grep the production artifacts. Revert any change that breaks something you can't explain.
8. **Summary:** fixed / deferred / needs-decision, counts per lens, measurable gains (calls removed, O(n²)→O(n), lines cut).

## Diff mode

1. Get the diff and base. Follow `tob-differential-review` (risk-classify files, blast radius by caller count, test coverage of changed code, git blame for removed security code).
2. Run the five lenses on changed lines plus direct callers.
3. Report with the same table; do not edit pre-existing code outside the diff.

## Continuous checkpoint

After finishing a feature/chunk:
1. Re-read only the diff/files touched.
2. Run the five lenses quickly; also check new code duplicates something existing elsewhere (grep for similar names/logic). Security quick-screen: new secrets/env vars exposed to client, new input sinks, new auth-less routes, new dependencies.
3. Fix Critical/High issues immediately, then note it in one line. Fix obvious Med/Low issues in code you just wrote without asking. For issues in pre-existing code, list them instead of changing them.
4. Run relevant tests if present.
5. Keep a running `## Deferred` list in the chat (or `REVIEW_NOTES.md` if the user wants a file); surface it at the next sweep.
6. Output nothing if clean. No "all good" noise.

## Rules
- Evidence over guesses: cite file:line; don't report speculative issues as bugs (label "possible"). A pattern match is not a vulnerability: trace it.
- Don't change behavior silently. Any behavior change gets called out.
- Respect project conventions over personal preference.
- No rewrite-from-scratch unless asked; incremental edits only.
- Never print or log discovered secret values in full; show a redacted prefix.
- If no tests exist, say so and recommend the 2–3 most valuable to add.
- Load the minimum modules needed; prefer the OWASP guide as the default security workflow and add Trail of Bits modules only on their triggers.

## Attribution
`modules/owasp/` is from agamm/claude-code-owasp (MIT). `modules/tob-*` are from trailofbits/skills (CC BY-SA 4.0, see `NOTICE.md`), repackaged as reference guides.
