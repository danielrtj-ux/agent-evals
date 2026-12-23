# Agent Evals — practical evaluation cases for AI agent operations

A small, opinionated collection of evaluation practices for people running AI agents in real operations (retail, e-commerce, customer service), where a wrong number is worse than no answer.

## What is here

- `agent-evals/SKILL.md` — a portable skill (plain Markdown) describing how to build evals from real cases: expected result written before running, binary criteria where possible, automatic-failure rules, and regression runs whenever a skill, prompt, or model changes.

## Why

Agents without evals are opinions. Each important agent role needs test cases taken from real work, with the correct output — and especially what the output must never contain — written down before the run. Otherwise every answer "looks good" and the error only shows up in front of a customer, a price, or a dashboard.

## License

MIT. Use it, adapt it, ship it.
