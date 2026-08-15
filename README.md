<p align="center">
  <img src="./assets/agent-systems-map.svg" alt="A system map connecting source-backed code facts and Pi in WSL to coding agents and inspectable sessions" width="100%" />
</p>

# Hi, I'm Guanzhw.

I build the **reliability layer around coding agents**: tools that help them understand code, cross runtime boundaries, act with guardrails, and leave behind work that people can inspect.

My current work follows one continuous path:

> **source-backed context → bounded tools → safe execution → inspectable sessions**

I'm less interested in making an agent *sound* capable than in making its claims and actions easy to verify.

## What I'm building

| Project | The question behind it |
| --- | --- |
| [**AgentSession**](https://github.com/Guanzhw/AgentSession) | **What actually happened during an agent run?** Built on [OpenSession](https://github.com/HeavyBunny19C/OpenSession), it is a local-first, multi-provider archive for searching, tracing, and replaying coding sessions—including tools, prompts, tasks, and nested agents. |
| [**CodeFacts**](https://github.com/Guanzhw/codefacts) | **What does the source code prove?** Compact, attributable structural facts for coding agents, exposed through a deliberately small read-only MCP surface. |
| [**Pi WSL MCP**](https://github.com/Guanzhw/pi-wsl-mcp) | **How can Windows-hosted agents work with Pi in WSL without flattening its runtime?** A bridge that preserves Pi's sessions, models, extensions, credentials, and read/write boundaries. |
| [**pi-access-guard**](https://github.com/Guanzhw/pi-access-guard) | **How can a local agent stay useful without getting unrestricted access?** An allow / ask / deny guardrail for filesystem and shell operations. |
| [**pi-weixin-cli**](https://github.com/Guanzhw/pi-weixin-cli) | **How can an agent meet the workflow where it already happens?** A bidirectional bridge between WeChat messages and persistent Pi sessions. |

## How I work

- **Evidence before confidence.** Source-backed facts, real protocol smokes, and live UI checks beat plausible prose.
- **Local-first by default.** Reuse the sessions, models, extensions, and credentials already present instead of copying or obscuring them.
- **Small surfaces, sharp boundaries.** Fewer tools with explicit read-only and writable paths are easier for both people and agents to understand.
- **Build from friction.** When a workflow problem repeats, I turn it into a bridge, inspector, or guardrail that can be tested and reused.

## Current thread

I'm exploring agent work as a system rather than a single chat: **codebase knowledge + delegation + runtime control + session provenance**.

<sub>Mostly building with TypeScript, Node.js, MCP, SQLite, Windows, and WSL.</sub>
