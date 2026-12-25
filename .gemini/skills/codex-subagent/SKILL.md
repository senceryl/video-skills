---
name: codex-subagent
description: Delegates complex, long-running coding, architecture/diagram design, deep codebase analysis, and bug-hunting tasks to OpenAI Codex CLI (GPT) as a subagent. Use when the user explicitly requests GPT/Codex (with or without usage instructions), or proactively when the main agent faces hard multi-file engineering, deep root-cause analysis, or complex design tasks that benefit from a strong second model.
---

# Codex CLI (GPT) Subagent Delegation

Use OpenAI Codex CLI (`codex.cmd`) to delegate heavy engineering, analysis, or design work to GPT as a background worker or subagent.

## When to Delegate

### 1. Explicit User Request
- Activate immediately whenever the user asks to use **GPT**, **Codex**, or **Codex CLI**—even if they do not specify flags, sandbox mode, or invocation details.

### 2. Proactive Main-Agent Delegation
Launch Codex as a subagent on hard tasks where a strong reasoning/coding model adds high value:
- **Long-running or complex coding:** Multi-file implementations, intricate refactors, algorithm design, or tough migrations.
- **Design & diagramming ("çizim" / architecture):** Complex system diagrams (Mermaid, SVG, ASCII), technical specs, or UI/layout code generation.
- **Deep analysis & bug detection:** Hard-to-reproduce bugs, race conditions, security/logic audits, performance bottlenecks, or second-opinion code reviews.

### When NOT to Delegate
- Quick 1–2 step edits, simple file reads, or trivial Q&A (do these directly to avoid CLI startup overhead).
- If `codex.cmd login status` is not authenticated (do not attempt interactive login or bypass auth; ask the user to run `codex.cmd login`).

## Windows Invocation Rules (Verified)

On this Windows environment, PowerShell's execution policy blocks `.ps1` shims (`codex.ps1`) and `codex exec` hangs if `stdin` remains open. Always follow these rules:

1. **Use `codex.cmd`**, never bare `codex` in PowerShell.
2. **Close `stdin`** with `$null | codex.cmd exec ...` so it does not hang at `Reading additional input from stdin...`.
3. **Handle non-git folders:** Pass `--skip-git-repo-check` when the working directory is not a trusted Git repository (or check `Test-Path .git`).
4. **Pick the least-privileged sandbox:**
   - Analysis, bug hunting, review, diagrams/specs: `--sandbox read-only`
   - Code edits / implementation: `--sandbox workspace-write`
5. **Run asynchronously for long tasks:** Set `NotificationTimeoutSeconds` (e.g. `180`–`300`) on `run_command` or wrap the execution inside an `invoke_subagent` (`self`) worker so the main session stays responsive without polling.

## Command Templates

### Read-Only Analysis / Bug Detection / Design
```powershell
$gitFlag = if (Test-Path .git) { "" } else { "--skip-git-repo-check" }
$null | codex.cmd exec --sandbox read-only $gitFlag @"
Analyze <target files or module> for <bugs / architecture / design>.
Constraints:
- Do not modify files.
- Cite exact file paths and line numbers for every finding.
- Return a concise summary with severity, root cause, and recommended fix.
"@
```

### Coding / Implementation (`workspace-write`)
```powershell
$gitFlag = if (Test-Path .git) { "" } else { "--skip-git-repo-check" }
$null | codex.cmd exec --sandbox workspace-write $gitFlag @"
Implement <task> in <target paths>.
Requirements:
- Keep changes minimal and consistent with existing patterns.
- Run relevant tests/checks and report exact command results.
- List all modified files and summarize behavior changes.
"@
```

### Pre-flight Check (If Unsure About Auth)
```powershell
codex.cmd --version; codex.cmd login status
```

## Delegation Workflow

1. **Frame a self-contained prompt:** Include exact file paths, goal, constraints, and expected output format. Codex does not see your prior chat history.
2. **Choose execution mode:**
   - Direct `run_command` with `NotificationTimeoutSeconds` for a single focused Codex run.
   - `invoke_subagent` (`TypeName: "self"`, `Role: "Codex GPT Specialist"`) when you want a subagent to orchestrate multiple Codex calls or iterate and test locally.
3. **Verify outputs independently:** Never trust claims blindly. After Codex finishes, inspect modified files or run tests/linters yourself before reporting completion to the user.
