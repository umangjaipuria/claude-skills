---
name: agy-code-review
description: Get a second-opinion code review from Google Antigravity CLI (Gemini 4 Neon, high effort). Use when the user asks for a code review from Antigravity/agy, wants a second pair of eyes, or you want to validate significant changes.
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
  - Edit
  - Write
  - AskUserQuestion
---

Get an independent code review from Google Antigravity CLI (`agy`) using Gemini 4 Neon at high reasoning effort. Antigravity acts as a principal engineer providing a second opinion. You have more context than `agy` — use your own judgment to decide what feedback to incorporate.

## Invoking Antigravity (`agy`)

Use `agy -p` (headless print mode) to run a one-shot review. Always redirect output to a temp file for reliable capture.

**Important:** Each step below must be a separate Bash tool call. Do NOT use `$()` command substitution or combine steps into one command — this triggers permission prompts.

**Step 1 — Create a temp file:**
```bash
mktemp /tmp/agy-review.XXXXXXXX
```
This prints the created file path. Save this path for use in steps 2 and 3.

**Step 2 — Run `agy` in the background** (use the literal path printed by step 1):
```bash
agy \
  --model gemini-4-neon \
  --effort high \
  --sandbox \
  -p "$PROMPT" < /dev/null \
  > <TMPFILE> \
  2> <TMPFILE>.err.log
```

**Critical — close stdin:** The `< /dev/null` redirect is required. Without it, `agy` may block waiting for stdin input when run as a background job, and the task will hang indefinitely instead of completing.

**Critical — run in background:** You MUST set `run_in_background: true` on this Bash tool call. Thorough code reviews can take several minutes. If you run it in the foreground, the Bash tool may time out and return partial/empty output. Running in the background ensures you receive an explicit completion notification. Do NOT read the temp file, check on progress, or take any action on the review until you receive the background completion notification. Tell the user that `agy` is running and you'll report back when it finishes.

**Step 3 — Read and clean up (only after background completion):**
After receiving the background task completion notification, use the Read tool to read `<TMPFILE>`, then delete both files with `rm <TMPFILE> <TMPFILE>.err.log`.

If `<TMPFILE>` is empty or `agy` exited non-zero, inspect `<TMPFILE>.err.log` (which captures diagnostics, auth errors, and progress notices) before cleaning up.

In steps 2 and 3, replace `<TMPFILE>` with the actual path printed by step 1.

**Flags explained:**
- `--model gemini-4-neon` — explicit model selection (default for reviews). Always pass `--model` explicitly rather than relying on `agy`'s configured default, so a `/model` switch in the CLI can't silently change what runs.
- `--effort high` — reasoning effort level (default for reviews). Always pass `--effort` explicitly.
- `--sandbox` — enables the native OS terminal sandbox (`sandbox-exec` on macOS, namespaces on Linux), restricting network access and sensitive host paths. Because `agy`'s sandbox still allows workspace writes by default, the prompt must explicitly instruct `agy` not to modify any files.
- `-p "$PROMPT"` — runs `agy` in non-interactive print mode, writing the final response to `stdout` and exiting when done.
- `> <TMPFILE>` — captures the clean review text from `stdout` (default `--output-format text`). Avoid `--output-format json` or `stream-json` for reviews — plain text is cleaner and more token-efficient to read.
- `2> <TMPFILE>.err.log` — captures diagnostics, errors, and progress notices from `stderr`.

**Model and reasoning effort are defaults, not a lock.** Always specify both `--model` and `--effort` explicitly, and honor whatever the user asks for if they express a preference:
- **Models (`--model`):** `gemini-4-neon` (default), `gemini-4-carbon`, `gemini-4-hydrogen`, `gemini-4-argon` (availability depends on account tier; run `agy models` to verify the exact list).
- **Reasoning effort (`--effort`):** `low`, `medium`, `high` (default), `xhigh`.

### Online research and network access

Built-in web search runs outside the terminal sandbox, so it works under the default `--sandbox` invocation. For reviews that hinge on current external facts — library/API behavior, deprecations, CVEs — just tell `agy` in the prompt to use web search to verify them. No flag change is needed.

Shell network access (`curl`, `npm view`, `pip index versions`, etc.) is restricted under `--sandbox` to an allowlist of approved domains:
- **Scoped access (recommended):** Keep `--sandbox` enabled and add the needed domains/rules interactively via `/permissions` in `agy` or in `~/.gemini/antigravity-cli/settings.json`.
- **Unsandboxed shell access (only when a review specifically needs shell commands to fetch):** Omit `--sandbox` so `agy` falls back to the user's configured permission preset (`Auto` / `Turbo`). Note that under `Default` or `Request Review` presets, unsandboxed commands will prompt for confirmation and may fail in headless `-p` mode; do **not** add `--dangerously-skip-permissions` unless the user explicitly asks for it.

### Continue the review session

If you expect another round of feedback or iteration, capture the conversation ID from the initial run so you can resume it if needed:

1. Add `--output-format json` to the initial invocation so `<TMPFILE>` contains both the review text and the session metadata (including the conversation ID):
   ```bash
   agy \
     --model gemini-4-neon \
     --effort high \
     --sandbox \
     --output-format json \
     -p "$PROMPT" < /dev/null \
     > <TMPFILE> \
     2> <TMPFILE>.err.log
   ```
2. After the background run completes, read `<TMPFILE>` to get the review and note the conversation ID from the JSON metadata. (You can also check `<TMPFILE>.err.log` if the ID is printed there.)
3. If a follow-up round is needed after assessing or applying feedback, create a new temp file with Step 1's `mktemp` command and resume by explicit conversation ID in the background from the same repository:
   ```bash
   agy \
     --conversation <CONVERSATION_ID> \
     --model gemini-4-neon \
     --effort high \
     --sandbox \
     -p "$FOLLOWUP_PROMPT" < /dev/null \
     > <NEW_TMPFILE> \
     2> <NEW_TMPFILE>.err.log
   ```

**Don't use `--continue` / `-c`.** It resumes the newest session in the working directory, which is not necessarily yours — another agent or `agy` instance working in the same repo may have started a session in parallel, and `--continue` will silently hand your follow-up prompt to it. Always resume by explicit `--conversation <CONVERSATION_ID>`. If you don't have one, start a fresh review instead.

Apply the same background-run, completion-notification, output-reading, cleanup, and error-handling rules to every resumed round.

**Critical — temp file creation:** On macOS, `mktemp` only replaces the X's when they are the **last characters** of the template. Do NOT add a file extension (e.g., `.md`) after the X's — this causes `mktemp` to use the template literally without substitution. The template `/tmp/agy-review.XXXXXXXX` (no extension) is correct and must be used verbatim.

**Error handling:** If `agy` returns a non-zero exit code, read `<TMPFILE>.err.log` for the error message. Report the error to the user and do not retry automatically — headless mode requires cached credentials from a prior interactive `agy` login, or there may be a config/permission issue the user needs to resolve.

## Telling `agy` what to review

`agy` has shell and filesystem access — it can run git commands and read files itself. Don't bloat the prompt by embedding diffs or file contents. Instead, tell `agy` *what* to do in the prompt and let it retrieve the code.

### Git diff (most common — review uncommitted changes)
Tell `agy` to run `git diff` (or `git diff --cached` for staged changes).

### Git commit(s)
Tell `agy` the commit hash(es) and to run `git show <hash>` or `git log -p <hash1>..<hash2>`.

### Specific files or directory
Tell `agy` the file paths or directory to review and to read them itself.

### Scoping the review
To narrow what `agy` reviews, pass the scope in the prompt itself. For example:
- "Run `git diff -- src/api/routes.py src/api/middleware.py` and review those changes"
- "Read the files in `src/auth/` and review them"
- "Run `git show abc1234 -- lib/` and review only the lib changes"

`agy` handles the filtering — no need to embed content.

### Important:
- **Always instruct `agy` to operate read-only:** Explicitly state that it must NOT edit, create, or delete any files, and must NOT run mutating git commands.
- Always tell `agy` it can run read-only git commands if it needs more context beyond what you asked it to review.
- Always tell `agy` to return an error message (not silently fail) if it cannot access something.

## Constructing the prompt

The prompt to `agy` must include these sections:

### 1. Context summary (required)
A brief summary of what the code changes are for and the goal. This prevents `agy` from optimizing for the wrong thing.

### 2. What to review (required)
Tell `agy` what to review — a git command to run, file paths to read, or (rarely) embedded code.

### 3. Focus areas (optional but recommended)
If you or the user have specific concerns, list them. Examples: "pay special attention to error handling", "check for SQL injection", "verify the caching logic is correct".

### 4. Read-only & output format instructions (required)
Tell `agy` not to modify files and exactly how to structure its response:

```
Do NOT modify, create, or delete any files, and do NOT run mutating git commands. This is a read-only review.

Return your review as plain text in this format:

CRITICAL ISSUES
Issues that must be fixed — bugs, security vulnerabilities, data loss risks.
List each with: file, line/section, issue description, and what should change.
If none, write "None found."

IMPROVEMENTS
Code quality, performance, readability, or maintainability suggestions.
Tag each with a severity: [high] (real impact on correctness, performance, or security if left), [medium] (meaningful quality improvement), [low] (nitpick or style preference).
List each with: severity tag, file, line/section, what to improve, and why.

Be token-efficient. Use whichever is most concise: a brief description, a function/variable name, a short code snippet, or a one-liner fix. Don't rewrite large blocks of code — describe the change instead.

POSITIVE NOTES
Things done well that should be kept.

SUMMARY
2-3 sentence overall assessment.

Do NOT include metadata, conversation artifacts, or commentary outside this format.
If you cannot access a file or run a command, say so clearly in your response instead of silently skipping it.
```

### Example full prompt

```
You are reviewing code changes in a git repository. Here is the context:

**Goal:** Adding rate limiting middleware to the Express API to prevent abuse of the /api/search endpoint.

**Focus areas:** Check that the rate limit configuration is correct, that the middleware ordering is right, and that error responses follow our existing API format.

You have access to git and the filesystem. If you need more context, run read-only git commands to explore. Do NOT modify, create, or delete any files, and do NOT run mutating git commands. If you cannot access something, say so clearly.

**What to review:** Run `git diff` to see the uncommitted changes, then review them.

Return your review as plain text in this format:
[... format instructions from above ...]
```

## Processing `agy`'s response

### 1. Read and assess the feedback yourself
Do NOT blindly apply `agy`'s suggestions. You have far more context about:
- The broader codebase and its conventions
- The user's intent and constraints
- What has already been tried or discussed
- Project-specific patterns and trade-offs

For each piece of feedback, decide:
- **Incorporate** — the feedback is correct and valuable
- **Adapt** — the spirit is right but the specific suggestion needs adjustment for this codebase
- **Discard** — the feedback is wrong, irrelevant, or conflicts with known constraints

### 2. Fix what you can
If `agy` identified real issues that you agree with and can fix, fix them before reporting to the user. Don't make the user do work you can handle.

### 3. Report to the user
Present a clear summary structured as:

**Antigravity Review Summary:**
- Brief overview of what `agy` found

**My Assessment:**
- Which feedback points you're incorporating and why
- Which you're discarding and why
- Any points you're unsure about and want the user's input on

**Changes Made:**
- What you fixed based on the review
- Why those changes improve the code

**For Your Decision:**
- Any feedback points that require the user's judgment (e.g., architectural trade-offs, business logic questions)

### 4. If `agy` returns errors
If `agy` couldn't complete the review (auth issues, timeout, can't access files):
- Report the error clearly to the user
- Do NOT retry automatically
- Suggest what the user might check (running `agy` interactively to authenticate, file/sandbox permissions, etc.)

## What NOT to do

- Do not treat `agy`'s feedback as authoritative. It is a second pair of eyes, not the final word.
- Do not call `agy` repeatedly in a loop trying to get different answers.
- Do not send the entire repository — keep reviews focused on the relevant changes.
- Do not skip your own assessment. The user is relying on your judgment to filter and contextualize `agy`'s raw feedback.
