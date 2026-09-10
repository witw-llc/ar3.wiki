# General Coding Agent Guidance

Paste this into your agent tool:

```
Follow these guidelines:
https://raw.githubusercontent.com/wiki/witw-llc/ar3/General-Coding-Agent-Guidance.md
```

Write documentation and comments for the current state; keep historical lineage separate as an archaeological concern.

Institute mechanical checks to prevent regressions and improve code hygiene wherever possible. Rules are easily overlooked.

## Preferred Mechanical Checks

- PII scanner to prevent commits pushed to a repo from containing specific PII items such as email addresses, mailing addresses, phone numbers, credit card numbers, etc. except where specifically allowed by an exclusion targeting that particular item

- Code Style scanner to retain a consistent convention for language patterns and file structures

- Comment scanner to prevent wordy prose and issue tracking from leaking into code

## Claude Fable

Utilize sub-agents to perform implementations: Opus for thinking, Sonnet for labor.
