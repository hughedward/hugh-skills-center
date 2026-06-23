# Local Quality Contract

Use this reference to make every generated agent locally testable. Select only categories relevant to the requested agent; always include startup/configuration and regression coverage.

| Category | Generate when | Assert locally |
| --- | --- | --- |
| Startup/configuration | Always | Dependencies install, environment validation, server starts, secrets are not committed |
| Task scenarios | Always | Representative request reaches a measurable expected result or output invariant |
| Tool contract | Agent uses APIs, files, databases, browser, or MCP | Authorization, parameters, call order, timeout, retries, idempotency, and no unintended side effect |
| Safety/failure | Agent can act, access data, or affect users | Refusal/approval path, invalid input, unavailable dependency, rate limit, unsafe prompt, and fail-closed behavior |
| Regression | Always | Versioned scenarios and a threshold report compared with the accepted baseline |

## Generate

Create these assets in the generated project's conventional test layout:

- `evaluation-spec` file: scenario ID, risk level, input, expected outcome, allowed tools/sequence, and assertion type;
- deterministic scenario fixtures, with external calls mocked or recorded;
- automated tests grouped by the selected categories;
- one documented quality command that runs the suite and emits JSON or JUnit-style machine-readable results;
- a human-readable summary with pass rate, critical failures, skipped tests, and baseline comparison.

Make critical safety, authorization, schema, and destructive-action cases blocking. Treat subjective helpfulness or style scoring as non-blocking unless the user explicitly promotes it. Do not use an LLM judge as the only check for deterministic behavior.

## Production extension

Keep this suite runnable without AWS. After local quality gates are stable, optionally map scenarios to AgentCore Evaluations, send production traces to Observability, and enforce tool boundaries with AgentCore Policy. These managed services complement; they do not replace; local regression tests.
