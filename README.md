# Agent Team

A collection of reusable multi-agent AI workflow prompts. Each agent is a specialized role in a code generation pipeline, designed to be framework-agnostic and portable across different AI coding tools.

## Agents

| Agent | Role |
|---|---|
| Agent | Role |
|---|---|
| [style-reviewer](agents/cpp/style-reviewer.md) | Enforces code style consistency, prioritizing automated formatters |
| [correctness-reviewer](agents/cpp/correctness-reviewer.md) | Iteratively reviews code correctness until all issues are resolved |
| [final-checker](agents/cpp/final-checker.md) | Final verification gate — build, lint, tests, and performance |

## Pipeline

```
Implement → style-reviewer → correctness-reviewer (loop) → final-checker
                ↑                                              │
                └──────────── (if any change made) ────────────┘
```

- **style-reviewer**: has edit permission — fixes style issues directly
- **correctness-reviewer & final-checker**: report-only — flag issues with concrete suggestions, the primary agent decides whether and how to fix
- If any step modifies code, the cycle resets to style-reviewer
- The correctness-reviewer re-reviews after each round of fixes until the issue list is empty

## Language-specific Prompts

| Language | Directory |
|---|---|
| C++ | [agents/cpp/](agents/cpp/) |

Prompts are tuned to each language's ecosystem — formatters, linters, common pitfalls, and idioms. Contributions for other languages are welcome.

## Usage

Copy the prompts into any AI coding tool that supports custom agents — such as OpenCode, Claude Code, Cursor, or GitHub Copilot — and adjust the frontmatter/permissions to match the target tool's format.
