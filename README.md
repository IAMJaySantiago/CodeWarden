# noodle-doctrine

A Claude Code skill that enforces security-first, elegance-focused standards whenever you write Rust or Python.

## What it does

Every time Claude writes or reviews code in scope, it applies two non-negotiable pillars:

**Security** — six hard rules that block common vulnerabilities before they ship:
- No hardcoded secrets (use env vars or a secrets manager)
- Validate all external input before use
- Least privilege on files, network, and system access
- Explicit error handling — no silent failures
- No dynamic code execution (`eval`, `shell=True`, etc.)
- Minimal, justified dependencies

**Elegance** — keeps code readable and maintainable:
- Appropriate file length (~100 lines is a question mark, 200 is a problem)
- Meaningful variable names, no dead code, no unnecessary abstractions
- One function, one job

After every code block, Claude writes a **Security & Design Explainer** — a short decision log covering what rules applied and why.

## Install

```bash
mkdir -p ~/.claude/skills/noodle-doctrine
curl -sL https://raw.githubusercontent.com/r4m3nj33zu5/noodle-doctrine/master/SKILL.md \
  -o ~/.claude/skills/noodle-doctrine/SKILL.md
```

Claude Code picks it up automatically on next launch.

## Languages in scope

- Rust
- Python

## Usage

The skill is applied automatically whenever Claude writes, reviews, or generates code in either language — no explicit invocation needed. You can also trigger it manually with `/noodle-doctrine`.
