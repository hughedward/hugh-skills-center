# AgentCore CLI Reference

Use this reference for the verified AgentCore CLI workflow. Check `agentcore --help` before commands because the CLI can change.

## Project creation

`agentcore create` scaffolds a Python project. It supports interactive use and non-interactive flags:

```bash
agentcore create --name MyAgent --framework Strands --protocol HTTP \
  --model-provider Bedrock --memory none
```

On the verified local CLI version, supported choices are:

- Language: `Python`, `TypeScript`
- Framework: `Strands`, `LangChain_LangGraph`, `GoogleADK`, `OpenAIAgents`, `VercelAI`
- Protocol: `HTTP`, `MCP`, `A2A`, `AGUI`
- Build: `CodeZip` (default) or `Container`
- Model provider: `Bedrock`, `Anthropic`, `OpenAI`, `Gemini`
- Memory: `none`, `shortTerm`, `longAndShortTerm`

The generated project contains `agentcore/project.json`, `agentcore/aws-targets.json`, gitignored `agentcore/.env.local`, an app entry point, dependency manifest, and a README. Treat the actual dry-run output as authoritative for the installed CLI version.

## Local work

Run `agentcore dev` from the project directory. It creates a virtual environment, installs dependencies, starts a local server (default port 8080), and opens an inspector. Use `agentcore dev --logs` to stream logs. This simulates the cloud Runtime but does not prove cloud IAM, network, or managed-service behavior.

## Deployment

Run `agentcore deploy --plan` before deployment. `agentcore deploy` packages agent code as a ZIP or ARM64 container image, then uses AWS CDK/CloudFormation to create resources such as runtime and IAM roles. This mutates the AWS account and needs explicit user confirmation.

Use `agentcore status`, `agentcore logs`, and `agentcore traces list` after deployment. Use `agentcore remove all` followed by `agentcore deploy` to remove configured resources; treat it as a destructive action requiring explicit confirmation.
