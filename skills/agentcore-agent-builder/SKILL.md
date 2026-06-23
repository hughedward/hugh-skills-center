---
name: agentcore-agent-builder
description: Use when a user wants to describe an AI agent in natural language and be guided through creating, evolving, testing, or optionally deploying a complete local AgentCore project without hand-writing LangGraph, Strands, or OpenAI Agents SDK code.
---

# AgentCore Agent Builder

Guide the user from a product need to a reviewed, locally owned agent project. AgentCore Runtime is an optional AWS cloud deployment target; it is not the local runtime.

## Guardrails

- Ask one consequential question at a time. Explain a recommended default in plain language; do not lead with framework terminology.
- Do not create project files until the user explicitly approves an implementation brief.
- Do not run `agentcore deploy` or otherwise create AWS resources until the user explicitly confirms immediately before that command.
- Never request, print, or store credentials in source control. Put required secrets only in gitignored `.env.local` files.

## Discovery

Collect only unknown information, in this order:

1. User, business goal, success criteria, and example requests/responses.
2. Required actions: APIs, databases, files, browsers, human approval, and external systems.
3. Data classification, authentication/authorization, safety constraints, and audit needs.
4. Interaction model: API/chat, scheduled job, event/webhook, or internal tool.
5. Memory needs: none, per-session context, or cross-session long-term memory.
6. Local project directory, AWS account/Region, and whether deployment is desired now or later.
7. Quality contract: measurable success criteria, prohibited behavior, output invariants, tool side effects, failure handling, and unacceptable risks.

Infer and explain the technical plan after discovery. Select the simplest suitable framework: use Strands for a single tool-using agent, LangGraph for explicit stateful/multi-step flows, and an existing project framework when extending a repository. Use HTTP unless interoperability requires MCP or A2A.

Read `references/agentcore-cli.md` before choosing CLI flags, local commands, or deployment actions.
Read `references/local-quality.md` before defining the quality contract or generating tests.

## Implementation Brief

Before modifying files, present a concise brief containing:

- agent purpose, supported and explicitly unsupported tasks;
- user-facing interface and example interaction;
- selected framework, model provider, tools, memory, and protocols, with reasons;
- data flow, permission boundaries, secret names, and safety controls;
- local project structure, quality contract, test categories, critical gates, and acceptance criteria;
- AWS resources, Region, operational cost drivers, and deployment/rollback approach.

Ask for explicit approval. Revise the brief if the user changes requirements.

## Build and Verify

After approval, first verify local prerequisites with `agentcore --version`; then scaffold with `agentcore create` using non-interactive flags when the brief has complete choices. Generate the selected agent implementation, dependency manifest, `.env.example`, gitignore entries, README, AgentCore configuration, and a local quality contract.

Generate a versioned evaluation specification, scenario fixtures, task assertions, tool-contract tests, safety/failure tests, a single quality command, and a machine-readable quality report. Mock or record external side effects. Use deterministic assertions for schemas, authorization, and required tool sequences; an LLM judge may supplement subjective checks but must not be the sole gate. Keep generated code readable and explain where behavior can be changed.

Run the project tests, critical safety scenarios, quality command, and `agentcore dev` or an equivalent local invocation. Block a local quality claim until all critical gates pass; report non-critical failures and the regression baseline. Do not claim cloud-runtime behavior was tested locally; local development only emulates the runtime.

## Deploy Only With Confirmation

If the user wants AWS deployment, validate AWS credentials, account, Region, CDK prerequisites, model access, and required IAM permissions. Run `agentcore deploy --plan`, summarize every resource and cost-relevant consequence, then ask for confirmation. Only after a clear affirmative response run `agentcore deploy`.

After deployment, invoke a smoke test, identify the runtime ARN and logs/traces locations, and provide the exact cleanup command. Offer AgentCore Evaluations, Observability, and Policy only as opt-in production extensions to the local quality contract. For later changes, rediscover only affected requirements, update the brief, test locally, and repeat the same deployment gate.
