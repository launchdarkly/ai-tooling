# LaunchDarkly Config Online Evaluations Skill

An Agent Skill for attaching judges to config variations for automatic LLM-as-a-judge evaluation.

## Overview

This skill teaches agents how to:
- Create custom judge configs with evaluation criteria
- Attach judges to config variations via API
- Configure sampling rates for cost control
- Monitor evaluation results in the dashboard

## Installation (Local)

Copy `skills/agentcontrol/online-evals/` into your agent client's skills path.

## Prerequisites

- LaunchDarkly API access token with `ai-configs:write` permission
- Existing config with variations (use `configs-create` skill)
- For custom judges: understanding of LLM-as-a-judge methodology

## Usage

```
Attach security and API contract judges to the model-selector config at 100% sampling
```

```
Create a custom judge that checks for scope creep in code changes
```

## Structure

```
online-evals/
├── SKILL.md
└── README.md
```

## Related

- [config Create](../configs-create/) - Create configs first
- [config Targeting](../configs-targeting/) - Enable targeting on judges
- [config Variations](../configs-variations/) - Manage variations
- [Online Evaluations Docs](https://launchdarkly.com/docs/home/agentcontrol/online-evaluations?utm_source=github&utm_medium=sdk_readme&utm_campaign=devrel&utm_term=agent_control&utm_content=ai_tooling_readme)

## License

Apache-2.0
