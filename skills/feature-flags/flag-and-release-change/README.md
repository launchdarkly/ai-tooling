# Flag & Release a PR Change Skill

A portable Agent Skill that drives a pull request's change end to end: decide it needs a flag, create the guarding flag, wire the new code path behind it on the PR branch, and start a flag release so the change ships safely when the PR merges.

## Overview

This skill is a **PR orchestrator**. It composes three focused skills and adds only the PR workflow (clone, three-dot diff, commit/push to the branch) and the plan→implement sequencing:

| Step | Owned by |
|------|----------|
| Decide *whether* to flag | [`should-flag-change`](../should-flag-change/) (advisory, read-only) |
| Create the flag + wire the code | [`launchdarkly-flag-create`](../launchdarkly-flag-create/) |
| Record the release | [`flag-release`](../flag-release/) |

**The deploy is not the release**: the merge ships the control path (flag OFF); the release is the flag operation the flag release performs afterward. An automation harness can bypass this skill and invoke the three composed skills directly — this is the portable, human-in-the-loop path.

## Installation (Local)

Copy `skills/feature-flags/flag-and-release-change/` into your client's skills path, along with the composed skills it delegates to.

## Prerequisites

- The remotely hosted LaunchDarkly MCP server.
- A `git` CLI that can read and push to the PR's repository.
- The composed skills available: `launchdarkly-flag-create` and `flag-release`.

## Usage

```
This PR should ship behind a flag — create it, wire it on the branch, and set up
the release. Hold production until next week.
```

## Structure

```
flag-and-release-change/
├── SKILL.md
├── marketplace.json
├── README.md
└── references/
    └── pr-wiring.md
```

## Related

- [Should Flag Change](../should-flag-change/): The flag-worthiness decision
- [LaunchDarkly Flag Create](../launchdarkly-flag-create/): Flag creation + SDK guarding patterns
- [Flag Release](../flag-release/): Starting the flag release
- [LaunchDarkly Docs](https://launchdarkly.com/docs/home?utm_source=github&utm_medium=sdk_readme&utm_campaign=devrel&utm_term=growth&utm_content=ai_tooling_readme)

## License

Apache-2.0
