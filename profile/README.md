# LoopScale

LoopScale is a platform as a service for AI agents. It gives a developer, or a serious vibe coder, what an agent needs to reach production: deploy, sandboxes, memory, documents, prompts, guardrails, traces and data.

The platform is in development and pre-1.0. There is no public sign up yet. The site is [getloopscale.com](https://getloopscale.com).

## Products you can read here

| Product | What it does | License |
| --- | --- | --- |
| [LoopRuntime](https://github.com/getloopscale/loop-runtime) | Builds, signs and rolls out your services on every `git push`. | Proprietary |
| [LoopSandbox](https://github.com/getloopscale/loop-sandbox) | Isolated microVMs and containers for the code an agent writes. | Apache-2.0 |
| [LoopMem](https://github.com/getloopscale/loop-mem) | Memory that lasts across users and sessions, on your own Postgres. | Apache-2.0 |
| [LoopTrace](https://github.com/getloopscale/loop-trace) | A trace explorer on OpenTelemetry: executions, session replay, cost and tool calls. | Apache-2.0 |
| [LoopSkills](https://github.com/getloopscale/loop-skills) | Publishes, installs and loads agent skills. | Apache-2.0 |

Eight more products are part of the platform and their repositories are not public yet: the LoopZero framework, LoopKnowledge, LoopContext, LoopPrompt, LoopGuardrails, LoopMCP, LoopDB and LoopStore.

## Tools around the platform

- [loop-cli](https://github.com/getloopscale/loop-cli): the `loopscale` command line.
- [builder](https://github.com/getloopscale/builder): detects the language and framework of a project and produces a container image with BuildKit.
- [stacks](https://github.com/getloopscale/stacks): scaffolds a project that is ready to deploy.
- [status](https://github.com/getloopscale/status): the public status page.

## Start

```sh
npm install -g @getloopscale/cli
```

Describe your services in a `loopscale.yaml` file and push. An agent is one more service in your repository, built from a Dockerfile or a buildpack.
