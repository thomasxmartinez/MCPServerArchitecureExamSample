# mcp_starter

Chapter 6 MCP setup plus the Chapter 10 trust-enforcement middleware.

## Trust enforcement

- `operator_policy.yaml`: the operator allowlist (the ceiling), read once at process start.
- `trust_enforcement_middleware.py`: scopes `ClaudeAgentOptions` to that ceiling, applies the user's permission mode, screens input, and writes refusals to `audit.log`.
- `test_scenario_a.py`, `test_scenario_b.py`, `test_scenario_c.py`: disallowed action refused, allowlisted read succeeds, prompt injection caught at the screen.

Run the scenarios (needs `uv`, Node, and a logged-in Claude Code):

```bash
uv run --with claude-agent-sdk --with pyyaml --with pytest pytest -v test_scenario_a.py test_scenario_b.py test_scenario_c.py
```
