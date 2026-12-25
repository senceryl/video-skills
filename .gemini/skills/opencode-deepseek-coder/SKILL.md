---
name: opencode-deepseek-coder
description: Delegates code-writing and implementation tasks to OpenCode CLI using the free DeepSeek V4.1 Flash model (opencode/deepseek-v4.1-flash-free). Use during the coding/implementation stage to offload feature implementation, boilerplate, unit tests, or refactors—especially when the user asks for DeepSeek/OpenCode or to conserve main-model/Codex quota.
---

# OpenCode DeepSeek Coder Delegation

Use OpenCode CLI (`opencode.cmd`) with `opencode/deepseek-v4.1-flash-free` (`DeepSeek V4.1 Flash 1214 Free`, 200k context, 32k max output, tool-calling enabled) as a free coding subagent during the implementation stage.

## When to Use

- **Code-writing / Implementation stage:** After requirements or a plan are clear, delegate writing new files, functions, UI components, refactors, or unit tests to `opencode/deepseek-v4.1-flash-free`.
- **Quota conservation alongside Codex:** Use the main agent or `codex-subagent` for hard architecture, planning, and deep bug diagnosis, and offload routine/heavy code generation to `opencode/deepseek-v4.1-flash-free`.
- **Explicit request:** Whenever the user asks to use DeepSeek or OpenCode for coding.

## When NOT to Use

- Trivial 1–2 line edits (edit directly with `edit_file`).
- If OpenCode returns a free-tier rate-limit error (`Free usage limit reached` / `Free usage exceeded`): do not loop-retry with other `*-free` models (they share the same limit); fall back to `codex-subagent` or direct execution, or inform the user.

## Windows Invocation Rules (Verified)

1. **Use `opencode.cmd`**, never bare `opencode` in PowerShell (`.ps1` scripts are blocked by PowerShell ExecutionPolicy).
2. **Close `stdin`** with `$null | opencode.cmd run ...` so the CLI does not wait for piped input.
3. **Run inside the target project directory** (`Set-Location <project_dir>` or run from workspace root) so OpenCode's `build` agent edits the right files.
4. **Use `NotificationTimeoutSeconds`** (e.g. `120`–`300`) on `run_command` for multi-file implementation tasks instead of polling.

## Command Template (Coding / Implementation)

```powershell
$null | opencode.cmd run -m opencode/deepseek-v4.1-flash-free @"
Implement <feature or change> in <target files/paths>.
Requirements:
- Follow existing project conventions and types.
- Keep changes minimal and clean.
- Run <relevant test/build command> if applicable and report exact results.
- List all modified/created files and summarize changes.
"@
```

### Quick Model / Auth Check
```powershell
opencode.cmd --version
opencode.cmd models
```

## Delegation & Verification Workflow

1. **Provide a concrete spec:** Pass exact file paths, function/class names, constraints, and acceptance criteria in the prompt. OpenCode does not see this conversation's history.
2. **Verify everything independently:** After `opencode.cmd run` finishes, read the modified/created files and run the project's tests/linters yourself before claiming completion.
3. **Review with Codex if critical:** For high-risk or complex changes, optionally run a `read-only` review via `codex-subagent` after DeepSeek finishes writing the code.
