# LaunchDarkly Config Variations Skill

An Agent Skill for creating and managing config variations to experiment with different models, prompts, and parameters.

## Overview

This skill teaches agents how to:
- Design experiments (model comparison, prompt optimization, parameter tuning)
- Create variations using `create-agent-config` (`resource: "variation"`; pass `sourceVariationKey` to clone an existing variation)
- Verify variations exist with correct configuration via `get-agent-configs`

## Installation (Local)

Copy `skills/agentcontrol/configs-variations/` into your agent client's skills path.

## Prerequisites

This skill requires the remotely hosted LaunchDarkly MCP server to be configured in your environment.

## Usage

```
Add a GPT-4o-mini variation to test cost savings
```

```
Create variations to compare Claude vs GPT-4 for our agent
```

## Structure

```
configs-variations/
├── SKILL.md
└── README.md
```

## Related

- [config Create](../configs-create/): Create the config first
- [config Update](../configs-update/): Modify existing variations
- [config Tools](../tools/): Attach tools to variations
- [LaunchDarkly AgentControl Docs](https://launchdarkly.com/docs/home/agentcontrol?utm_source=github&utm_medium=sdk_readme&utm_campaign=devrel&utm_term=agent_control&utm_content=ai_tooling_readme)

## License

Apache-2.0
