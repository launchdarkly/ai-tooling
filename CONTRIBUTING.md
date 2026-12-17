# Contributing to LaunchDarkly Agent Skills

Thanks for contributing! This repo is a public collection of LaunchDarkly agent skills and playbooks.

## Where Skills Are Edited

Skills under `skills/` are published from LaunchDarkly's MCP server repository, and each publish replaces `skills/` and `skills.json`. Open an issue or a PR with your proposed change; a maintainer applies it at the source, and it reaches this repo with the next publish.

The plugin manifests, `.mcp.json`, and the rest of this repo are edited here directly.

## Skill Naming Guidelines

- Use lowercase and hyphens only.
- Keep names under 64 characters.
- Make descriptions explicit and keyword-rich.
- If skill is specific to a launchdarkly domain (i.e feature flags, ai configs, etc), please enclose the skills in a directory with the domain name. 

## Asking the User Questions

While a question tool's dialog is open (such as `AskUserQuestion`), the user may see only the dialog: its header, question, and option labels. The message above it can be hidden. So a question must carry everything the user needs to answer it.

- When a skill shows something and then asks about it (a command to run, a plan to approve, a diff, a summary of a change), tell the agent to put that content in the question too: in the option's `preview` when the tool has one, or else in the question text. The message can show it as well, but the question cannot depend on it.
- This applies to confirm questions ("Make this change", "Looks right") and to "Run this command" questions. A confirm question names what it changes, not only "Proceed?".

## Local Testing

Point your agent client at the `skills/` directory. Specific setup depends on the client.

## Documentation

Keep `SKILL.md` under 500 lines. If you need more space, add reference documents.

## Versioning

Update `metadata.version` in `SKILL.md` when the skill behavior changes.
See `docs/versioning.md` for details.

## License

By contributing, you agree that your contributions will be licensed under the Apache-2.0 License.
