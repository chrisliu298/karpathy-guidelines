# Karpathy Guidelines

**A skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and [Codex](https://github.com/openai/codex) that reduces common LLM coding mistakes.**

> *Based on [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) about what goes wrong when LLMs write code: overcomplication, bloated abstractions, dead code, wrong assumptions, and 1000-line solutions that should be 100 lines.*

Four rules that bias your agent toward caution:

1. **Think Before Coding** — surface assumptions, ask when uncertain, push back when a simpler approach exists
2. **Simplicity First** — minimum code that solves the problem, nothing speculative (no unrequested docstrings, type annotations, or defensive edge-case handling)
3. **Surgical Changes** — touch only what you must, match existing style, clean up only your own mess
4. **Goal-Driven Execution** — define success criteria, verify with tests, loop until done

The guidelines apply automatically to all coding tasks once installed. They bias toward caution over speed — use judgment for trivial tasks.

## Usage

Invoke with `/karpathy-guidelines` (Claude Code) or `$karpathy-guidelines` (Codex) to remind your agent of the rules mid-session. The skill also activates automatically when loaded.

## Installation

Clone into your agent's skills directory:

**Claude Code:**

```bash
git clone https://github.com/chrisliu298/karpathy-guidelines.git ~/.claude/skills/karpathy-guidelines
```

**Codex:**

```bash
git clone https://github.com/chrisliu298/karpathy-guidelines.git ~/.codex/skills/karpathy-guidelines
```

## Development

Iteratively refined using the [skill-creator](https://github.com/anthropics/skill-creator) eval framework. Benchmarked with-skill vs without-skill across 5 eval prompts (config reader, cache decorator, todo list, ambiguous request, email validator) over 3 iterations. Key improvement: added explicit rules against speculative docstrings, type annotations, and defensive edge-case handling — the most reliably observed failure modes in without-skill runs.

## Contributors

- [@chrisliu298](https://github.com/chrisliu298)
- **Claude Code** — eval-driven refinement and rule calibration
