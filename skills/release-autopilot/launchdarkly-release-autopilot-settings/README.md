# LaunchDarkly Release Autopilot Settings Skill

An Agent Skill for configuring Release Autopilot (GitHub App auto-flagging and auto-releasing) through the LaunchDarkly MCP, and for diagnosing why a PR was not classified.

## Overview

This skill teaches agents how to:

- Diagnose "why didn't Release Autopilot classify my PR?" (mapped repo → effective repo setting → account settings, on accounts that still use them) before changing anything
- Read account-wide Release Autopilot defaults
- Confirm every write (account, map, repo override, unmap) before calling MCP
- List GitHub App install repos as `owner/name`

## Installation (Local)

- **Generic**: copy `skills/release-autopilot/launchdarkly-release-autopilot-settings/` into your client's skills path

## Prerequisites

The remotely hosted LaunchDarkly MCP server must expose the Release Autopilot settings tools (`get-automations`, `update-automations`, and `delete-automations-repo-settings`). If `get-automations` returns `githubConnectUrl`, give the user that link. This skill does not complete GitHub OAuth itself.

The endpoints behind these tools require the Release Autopilot add-on, so accounts without it enabled get 404s.

## Usage

```
Why didn't Release Autopilot classify my pull request?
```

```
Turn on auto-flagging and map launchdarkly/gonfalon to project default
```

```
Which GitHub repos are mapped for Release Autopilot, and which can I map?
```

## Related

- [LaunchDarkly Release Autopilot Onboarding](../launchdarkly-release-autopilot-onboarding/): step-by-step first-time setup
- [LaunchDarkly Flag Create](../../feature-flags/launchdarkly-flag-create/): Create flags after Release Autopilot is mapped
- [LaunchDarkly MCP Server](https://github.com/launchdarkly/mcp-server)
- [LaunchDarkly Docs](https://launchdarkly.com/docs/home?utm_source=github&utm_medium=sdk_readme&utm_campaign=devrel&utm_term=release_autopilot&utm_content=ai_tooling_readme)

## License

Apache-2.0
