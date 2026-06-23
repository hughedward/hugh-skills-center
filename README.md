# Hugh Skills Center

Public, reusable skills for AI coding agents.

## Skills

| Skill | Purpose |
| --- | --- |
| [agentcore-agent-builder](skills/agentcore-agent-builder/) | Guide a user from a natural-language agent idea to a reviewed local project, local quality gates, and an optional Amazon Bedrock AgentCore deployment. |

## Install for Codex

```bash
git clone git@github.com:hughedward/hugh-skills-center.git
cp -R hugh-skills-center/skills/agentcore-agent-builder ~/.codex/skills/
```

Restart Codex if it does not discover the new skill in the current session.

## Use

```text
$agentcore-agent-builder I want to build an agent that ...
```

The skill conducts requirement discovery one question at a time, presents a reviewed implementation brief, generates a locally owned agent project and quality suite after approval, and requires explicit confirmation before creating AWS resources.

## License

[MIT](LICENSE)
