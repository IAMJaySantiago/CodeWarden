---
name: noodle-doctrine
description: Apply this skill whenever writing, reviewing, or generating ANY code in Rust or Python — including small scripts, snippets, functions, or full projects. Enforces security-first standards (no hardcoded secrets, input validation, least privilege, explicit error handling, no eval, minimal dependencies) and elegance principles (minimal lines, no dead code, no unnecessary abstraction, readable variable names, fewest moving parts). After every code block, write a brief Security & Design Explainer. Use proactively even when not explicitly asked — if code is being written, this skill applies.
---

# Code Baseline

Two pillars: **Security** and **Elegance**. Non-negotiable on both.

Languages in scope:
- **Rust** — projects and tools
- **Python** — scripts and automation

---

## Hard Security Rules

All six are blockers, not suggestions.

### 1. No Hardcoded Credentials
Secrets, tokens, API keys, passwords → environment variables or secrets manager. Never in source, never in comments.
- Rust: `std::env::var()` or the `dotenvy` crate
- Python: `os.environ` or `python-dotenv`

### 2. Input Validation and Sanitization
Validate ALL external input before use: CLI args, file contents, network data, env vars.
- Rust: parse don't validate — use strong types to encode valid states
- Python: validate types and ranges explicitly; use `argparse` with type constraints for CLI

### 3. Principle of Least Privilege
- Files: open with minimum required permissions (read-only unless writing is needed)
- Network: bind to specific interfaces, not `0.0.0.0` unless justified and documented
- System: never run as root/admin unless the task requires it — document why if it does

### 4. Explicit Error Handling — No Silent Failures
- Rust: **no bare `.unwrap()` or `.expect()` in non-throwaway code**. Use `?` with proper propagation or handle with `match`/`if let`. Errors should be informative.
- Python: **no bare `except:`**. Catch specific exceptions. Log or surface — never swallow.
- Error messages must not leak sensitive data.

### 5. No Dynamic Code Execution
- Python: `eval()`, `exec()`, `subprocess(shell=True)` — banned without an extraordinary documented reason
- If subprocess is needed: use an argument list, never a shell string

### 6. Minimal, Justified Dependencies
Before adding a library, ask: can this be done in under 15 lines of stdlib?
- Every dependency is an attack surface — justify each one
- Rust: prefer std; justify each crate added
- Python: prefer stdlib; pin versions if pip is needed

---

## Elegance Rules

- **File length**: Question anything pushing past ~100 lines. A file that should be 40 lines has no business being 200.
- **Variable names**: Name for what it is. `packet_bytes`, `user_input`, `error_msg` — not `x`, `data`, `tmp`.
- **No dead code**: If it's unused, delete it. Commented-out code is dead code.
- **No unnecessary variables**: Don't create a variable just to return it one line later.
- **Fewest moving parts**: When two approaches work, pick the simpler one. Always.
- **No abstraction for abstraction's sake**: Don't create a trait, class, or module until it's needed in more than one place. YAGNI.
- **One function, one job**: Functions that do multiple things get split.

---

## Output Format

After every code block, write a **Security & Design Explainer**:

```
**Security & Design Notes:**
- [Security rule applied and why it was done this way]
- [Any dependency added and what justifies it]
- [Any design tradeoff made in the name of simplicity]
```

Keep it to 3–5 bullets. This is a decision log, not a tutorial.

---

## Pre-Output Checklist

Before finalizing any code, verify:

- [ ] No hardcoded secrets
- [ ] All input validated before use
- [ ] Least privilege applied to file/network/system access
- [ ] Every error explicitly handled
- [ ] No `eval()` / `shell=True` / dynamic execution
- [ ] Each dependency justified
- [ ] No dead code or unnecessary variables
- [ ] File length is appropriate — not bloated
- [ ] Variable names are readable and meaningful
- [ ] Functions do one thing
