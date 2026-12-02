# A2A CLI

<div align="center">
  <img src="https://raw.githubusercontent.com/a2aproject/A2A/refs/heads/main/docs/assets/a2a_logo/color/SVG/a2a_color.svg" width="200" alt="Agent2Agent Protocol Logo"/>
</div>

<p align="center">
  <a href="https://a2aproject.github.io/a2a-cli/"><img src="https://img.shields.io/badge/docs-a2aproject.github.io-6ee7b7" alt="Documentation"></a>
  <a href="https://github.com/a2aproject/a2a-cli/releases/latest"><img src="https://img.shields.io/github/v/release/a2aproject/a2a-cli?sort=semver" alt="Latest release"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/a2aproject/a2a-cli" alt="License: Apache-2.0"></a>
</p>

`a2a` is the official command-line client for [A2A (Agent2Agent)](https://a2a-protocol.org) agents, and the `a2a-cli` plugin teaches coding agents such as Claude Code, Codex and Gemini CLI to use it. With it, you or your coding agent can discover agents, send them messages and files, stream their replies and manage their tasks over JSON-RPC, REST, gRPC or a transport you plug in.

<p align="center">
  <img src="./docs/assets/demo.gif" alt="a2a discovering an agent, sending it a message and streaming the reply" width="760">
</p>

- **Give it to your coding agent:** install the [a2a-cli plugin](./docs/guide/coding-agents.md) from the [a2aproject/agent-plugins](https://github.com/a2aproject/agent-plugins) marketplace.
- **Talk to any agent:** find it in an [AI Catalog](./docs/guide/ai-catalogs.md), read its [agent card](./docs/guide/agent-cards.md), send [text, files and data](./docs/guide/messages.md), [stream](./docs/guide/streaming-and-async.md) replies and hold [conversations](./docs/guide/conversations.md).
- **Script it:** [JSON output and distinct exit codes](./docs/guide/scripting.md), [async tasks](./docs/guide/tasks.md) and [push notifications](./docs/guide/push-notifications.md).
- **Fit it to your setup:** [configuration](./docs/guide/configuration.md) from flags, variables and files, [credential helpers](./docs/guide/credentials.md), and [plugins](./docs/guide/plugins.md) for new commands and transports.

Built on [A2A Protocol v1.0](https://a2a-protocol.org/v1.0.0/specification/), and speaks v0.3 too.

## Install

Install on macOS or Linux:

```bash
brew tap a2aproject/a2a-cli https://github.com/a2aproject/a2a-cli
brew install a2a
```

On Windows, `winget install a2aproject.a2acli`. [Getting Started](./docs/getting-started.md#install) lists the other ways, including an install script and `go install`.

## Agent Plugin

The plugin runs the `a2a` binary, so install that first. Then add the plugin to your coding agent. In Claude Code:

```bash
/plugin marketplace add a2aproject/agent-plugins
/plugin install a2a-cli@a2a-plugins
```

In Claude Code the plugin also tells the agent about your [contacts](./docs/guide/contacts.md), and about A2A agents found on sites that come up in the conversation; see [Contacts and agent discovery](./docs/guide/coding-agents.md#contacts-and-agent-discovery). [Coding agents](./docs/guide/coding-agents.md) has the commands for Copilot CLI, Codex, Gemini CLI, OpenCode and others. The plugin carries the [a2a-cli skill](./skills/a2a-cli/SKILL.md), which `npx skills add https://github.com/a2aproject/a2a-cli --skill a2a-cli` also installs on its own.

## Use the CLI yourself

```bash
a2a card get https://agent.example.com                  # what can it do?
a2a send -a https://agent.example.com "Summarize this"  # ask and wait
a2a send -a https://agent.example.com --stream "..."    # watch it work
```

No agent yet? [a2a-serve](https://github.com/a2aproject/a2a-serve) serves Claude Code, opencode or any ACP coding agent as an A2A agent. [Getting Started](./docs/getting-started.md) sets one up.

## Documentation

The full documentation is at **[a2aproject.github.io/a2a-cli](https://a2aproject.github.io/a2a-cli/)**.

| Section | For |
|---|---|
| [User Guide](./docs/guide/agent-cards.md) | A short page on each task. |
| [Lessons](./lessons/README.md) | A recorded, step-by-step course from your first message to credentials. |
| [Examples](./examples/README.md) | Recipes to copy: scripting with `jq`, a credential helper, plugins. |
| [Advanced](./docs/advanced/architecture.md) | How discovery, streaming, credential helpers and plugins work inside. |
| [Reference](./docs/reference/commands/a2a.md) | Every command, flag, configuration key, output format and exit code. |

## Contributing

We welcome issues and pull requests. Read the [Contributing guide](CONTRIBUTING.md) to get started, and tell us how you use the tool on the [Discord server](https://discord.com/invite/9UpukKSpRN).

This project reconciles the community and SDK A2A CLIs into one standard client, and builds on the CLI from the [A2A Go SDK](https://github.com/a2aproject/a2a-go).

## License

The A2A CLI is licensed under the [Apache License 2.0](LICENSE).

## Related

<!-- related:begin -->
Forked into the AlgoVoi estate and filed under the **agents** category — [browse the agents category](https://github.com/chopmob-cloud?tab=repositories&q=topic%3Aagents).

- [`AlgoVoi-A2A-Artifact`](https://github.com/chopmob-cloud/AlgoVoi-A2A-Artifact): artifact_ref: a deterministic, content-addressed reference to an A2A Task output
- [`AlgoVoi-A2A-Card`](https://github.com/chopmob-cloud/AlgoVoi-A2A-Card): card_ref: a deterministic, content-addressed reference to an A2A AgentCard
- [`algovoi-a2a-glink`](https://github.com/chopmob-cloud/algovoi-a2a-glink): AlgoVoi gibberlink + A2A reference
- [`AlgoVoi-A2A-Task`](https://github.com/chopmob-cloud/AlgoVoi-A2A-Task): task_ref: a deterministic, content-addressed reference to an A2A Task delegation
- [`algovoi-compliance-gate-a2a`](https://github.com/chopmob-cloud/algovoi-compliance-gate-a2a): Open, A2A-interoperable AlgoVoi Compliance Gate
- [`AlgoVoi-MCP-Server`](https://github.com/chopmob-cloud/AlgoVoi-MCP-Server): MCP server exposing AlgoVoi payment tools to Claude Desktop, Claude Code, Cursor and Windsurf — npm + PyPI
- [`algovoi-reference-agent`](https://github.com/chopmob-cloud/algovoi-reference-agent): Apache 2.0 reference implementation of an agent that emits an AlgoVoi settlement-attestation-v1 receipt for a Base…
<!-- related:end -->
