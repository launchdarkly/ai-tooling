# Onboarding Skill

An Agent Skill that onboards a project to LaunchDarkly end to end: install the SDK, create a first flag, and let the user watch it flip in their running app.

## Overview

The skill runs a fixed sequence and keeps the conversation quiet between decision points, so the user can delegate the work and come back to a finished state:

1. **Safe workspace** — create the `launchdarkly-onboarding` branch and leave every change uncommitted for the user to review.
2. **Explore** — classify the workspace from dependency manifests and entrypoints. A multi-package workspace is always ambiguous, so the skill asks which package to integrate instead of guessing. An empty workspace gets an offer to scaffold a small demo app.
3. **Account and SDK** — with no account, install `ldcli` if it is missing (npm, or Homebrew), create the account from the terminal with `ldcli signup --email`, ask the developer for the six-digit code from the email, then install with `ldcli setup --yes`. With nobody there, `ldcli signup` creates a pending account that lasts 3 days; the skill says so up front, tells the developer to run `ldcli claim` (or open the claim link, which lasts 1 hour; `ldcli claim --link` makes a new one) to keep it, checks with `ldcli claim --status`, handles the pending-account errors, and after a claim suggests rotating the keys made while pending. `setup --yes` writes the SDK key to a gitignored `.env`. With an account, hand off to [`sdk-install`](sdk-install/SKILL.md) (detect, plan, apply), or use the fast path when the app was just scaffolded. The SDK key comes from MCP when it is already configured, otherwise from a direct dashboard link.
4. **First flag** — create the flag, add a flag-gated banner to the app, start the dev server, and hand the reveal to the user so they see the banner change when the flag turns on.
5. **MCP (optional)** — offered only after the flag works, via [`mcp-configure`](mcp-configure/SKILL.md).

Notable behaviors:

- **No log or summary file.** State is detected from the repository, so "continue onboarding" resumes at the first incomplete step.
- **Drift is redirected, not refused.** When the user asks to skip ahead, the skill acknowledges the request, names the concrete consequence in one sentence, and offers the choice.
- **Observability on request.** When the prompt asks for observability or session replay, the SDK install also adds the LaunchDarkly observability plugin to the client's `plugins` option, reusing its key. Packages and wiring per stack live in [`references/sdk/observability-plugin.md`](references/sdk/observability-plugin.md).
- **The code stays with the developer.** The skill asks only the developer for the six-digit code, uses it in one command, and never writes it down or passes it to anyone else.
- **No internal leakage.** Step labels, skill file names, workflow jargon, and MCP or SDK internals never reach the user.

## Installation

If your agent supports [skills.sh](https://skills.sh), add the `onboarding` skill from `launchdarkly/ai-tooling` with the install command from the skills.sh documentation.

Or copy `skills/onboarding/` into your client's skills path.

## Prerequisites

- An MCP-capable coding agent (Cursor, Claude Code, Windsurf, GitHub Copilot, and others).
- A LaunchDarkly account, or a shell where the skill can run [`ldcli`](https://github.com/launchdarkly/ldcli#installation) to create one. Account creation needs an ldcli release with `signup --email` and `setup --yes`, which is not out yet (ldcli 3.16.0 has neither); until then the skill shares the signup link. SDK keys, client-side IDs, and mobile keys are only needed when the SDK key step runs.

## Usage

Ask the agent to onboard the project:

> Set up LaunchDarkly in my project.

## Nested skills

| Skill | Purpose |
|-------|---------|
| [`sdk-install`](sdk-install/SKILL.md) | Detect the stack, plan the integration, apply the code changes |
| [`mcp-configure`](mcp-configure/SKILL.md) | Configure the hosted LaunchDarkly MCP server |

## Evaluations

`evals/onboarding/` scores the kickoff and the early decision points: kickoff voice, monorepo ambiguity, MCP staying out of the way until the flag works, and drift handling.

```bash
cd evals && npm run eval:onboarding
```
