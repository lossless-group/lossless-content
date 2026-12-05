---
url: https://goose-docs.ai/
date_created: 2026-08-10
date_modified: 2026-12-02
github_repo_url: https://github.com/aaif-goose/goose
og_title: Your open source AI agent
og_description: Your native open source AI agent. Desktop app, CLI, and API — for code, workflows, and everything in between.
og_image: https://goose-docs.ai/img/home-banner.png
og_favicon: https://goose-docs.ai/img/favicon.ico
og_last_fetch: 2026-08-10T05:54:45.676Z
site_name: goose
site_uuid: c5ca8826-d92a-4565-9e7f-c2df6c378348
publish: true
title: Goose
slug: goose
at_semantic_version: 0.0.0.1
tags:
  - AI-Workspaces
  - Desktop-Apps
  - Cross-Platform
  - Best-in-Class
  - Open-Source-Alternatives
  - Influencer-Favorites
  - Check-It-Out
  - AI-Toolkit
cf_last_run: 2026-12-02T07:11:06.554Z
cf_last_run_model: Perplexity sonar-pro
for_clients:
  - Edviro
  - Laerdal
  - FullStackVC
  - Lossless
aliases:
  - goose
---
https://youtu.be/D-DpDunrbpo?si=VSOzhhdB8Mv_v1Vr

## Value Proposition & Features

Goose is an extensible, open-source AI agent for automating software-development tasks, with installation, [[Vocabulary/Large Language Models|LLM]] configuration, and [[concepts/Explainers for AI/Model Context Protocol|MCP]]-server integration documented in its quickstart. [^svjsb8] It is positioned as a native agent that can be used through a prebuilt application or embedded into other applications through its reusable runtime and [[Agent Client Protocol]] (ACP). [^8m59s6] [^azjz1o]

- **Coding automation:** Can inspect directories, run shell commands, and maintain conversations across turns and application restarts. [^h6z5ch]
- **Model flexibility:** Supports configurable model providers, including [[Tooling/AI-Toolkit/AI Interfaces/Chat GPT|ChatGPT]] credentials, [[Tooling/AI-Toolkit/AI Infrastructure/Tetrate|Tetrate]]’s Agent Router, and [[Tooling/AI-Toolkit/AI Interfaces/AI Workspaces/OpenRouter|OpenRouter]]. [^svjsb8]
- **MCP extensions:** Adds tools through Model Context Protocol servers without requiring every tool to be implemented directly in Goose. [^svjsb8] [^h6z5ch]
- **Composable runtime:** `oi-kit` provides Rust crates for agent execution, provider types, ACP integration, and language bindings. [^8m59s6]
- **State-machine execution:** Agent behavior is modeled as ordered operations and inference steps that can inspect sessions, produce effects, execute tools, or yield control. [^yw4je9] [^8m59s6]
- **Multiple interfaces:** The same workflows can be exposed through command-line and desktop applications, as demonstrated by GooseBusters. [^08xdmv]
- **ACP integration:** External applications can launch the Goose binary and communicate with it over ACP while retaining model, tool, and conversation capabilities. [^azjz1o]

# History and Origin Story

The available results do not identify Goose’s founders, founding date, or original launch story. They do show a transition toward a broader developer platform: `oi-kit` supplies reusable agent components, while ACP lets applications consume a prebuilt Goose agent rather than assemble one from scratch. [^8m59s6] [^azjz1o] This architecture fits the vault’s “one interface for every tool” pattern, where MCP extensions unify built-in and external capabilities: [[specs/Lasso-Self-Generating-Content-Farm-for-Content-Marketing|Lasso-Self-Generating-Content-Farm-for-Content-Marketing]].

## Market Sizing

### Category, Market Size, and Category Growth

Goose fits the categories of open-source coding agents, developer automation tools, and embeddable agent runtimes. The available results do not provide credible analyst estimates for the size or growth of those markets, so no reliable Goose-specific market-sizing figure can be reported.

## Pricing

| Tier | Price | Notes |
|---|---:|---|
| Goose | No public pricing | Goose itself is documented as open source; model providers may charge separately. [^svjsb8] [^h6z5ch] |

The documentation warns that model requests may incur charges. [^h6z5ch]

## Revenue Trajectory Estimates

No reliable source found for Goose revenue or ARR.

## Competitive Landscape

### Who it's for, who it's not for

Goose is aimed at developers who want an open-source coding agent that can automate shell- and code-oriented work, connect to configurable model providers, and extend its capabilities through MCP. [^svjsb8] [^h6z5ch] It also targets developers building their own agent applications with Rust, Python, Kotlin, or ACP integrations. [^8m59s6] [^azjz1o]

It is not a turnkey fit for users seeking a fully managed agent with fixed functionality and no model-provider or infrastructure decisions; the documentation requires users to configure providers and warns that model usage can incur charges. [^svjsb8] [^h6z5ch]

### Viable Alternatives

- **Custom `oi-kit` application:** Best for teams that want Goose’s agent primitives but control over tools, state, providers, and interface. [^yw4je9] [^8m59s6]
- **ACP-based agent integration:** Best for applications that want to use the prebuilt Goose agent without assembling the runtime themselves. [^azjz1o]
- **MCP-enabled coding-agent stack:** Best for teams prioritizing interoperable tool extensions rather than Goose’s complete application. [^svjsb8] [^h6z5ch]
- **A bespoke coding agent:** Best for teams needing domain-specific approval, sandboxing, persistence, or cost controls; the Hello World example explicitly leaves those concerns for the application to implement. [^h6z5ch]

### Competitor Table

| Competitor | Description |
|---|---|
| [Custom `oi-kit` applications](https://goose-docs.ai/) | Goose’s own reusable runtime components let developers build agents with application-selected providers, tools, prompts, storage, and interfaces. [^yw4je9] [^8m59s6] [^h6z5ch] |
| [ACP-integrated agents](https://goose-docs.ai/) | Applications can launch Goose or another ACP agent and delegate work through the protocol. [^azjz1o] [^lqe3bp] |
| [MCP-based coding agents](https://goose-docs.ai/) | MCP provides a tool-extension route for adding capabilities to coding workflows. [^svjsb8] [^h6z5ch] |
| [Bespoke agent implementations](https://goose-docs.ai/) | A custom implementation offers direct control over state, operations, approval, persistence, and runtime behavior. [^yw4je9] [^h6z5ch] |


***

# Sources

[^svjsb8]: [goose-docs.ai](https://goose-docs.ai/). [Quickstart | goose | Your open source AI agent](https://goose-docs.ai/docs/quickstart/?ref=aiposthub.com). Updated: 2026, Nov 20. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^yw4je9]: [goose-docs.ai](https://goose-docs.ai/). [Concepts | goose | Your open source AI agent](https://goose-docs.ai/docs/oi-kit/concepts/). Updated: 2026, Nov 20. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^08xdmv]: [goose-docs.ai](https://goose-docs.ai/). [GooseBusters | goose | Your open source AI agent](https://goose-docs.ai/docs/oi-kit/demos/goosebusters/). Updated: 2026, Nov 20. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[4]: [goose-docs.ai](https://goose-docs.ai/). [Demos | goose | Your open source AI agent](https://goose-docs.ai/docs/oi-kit/demos/). Updated: 2026, Nov 20. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^8m59s6]: [goose-docs.ai](https://goose-docs.ai/). [oi-kit Reference | goose | Your open source AI agent](https://goose-docs.ai/docs/oi-kit/reference/). Updated: 2026, Nov 20. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^h6z5ch]: [goose-docs.ai](https://goose-docs.ai/). [Hello World | goose | Your open source AI agent](https://goose-docs.ai/docs/oi-kit/hello-world/). Updated: 2026, Nov 20. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[7]: [goose-docs.ai](https://goose-docs.ai/). [goose Perception | goose | Your open source AI agent](https://goose-docs.ai/docs/oi-kit/demos/perception/). Updated: 2026, Nov 20. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[8]: [goose-docs.ai](https://goose-docs.ai/). [Operations - Your open source AI agent](https://goose-docs.ai/docs/oi-kit/concepts/operations/). Updated: 2026, Nov 20. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^azjz1o]: [goose-docs.ai](https://goose-docs.ai/). [Build an app over ACP | goose | Your open source AI agent](https://goose-docs.ai/docs/oi-kit/acp/). Updated: 2026, Nov 20. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^lqe3bp]: [goose-docs.ai](https://goose-docs.ai/). [Huddle | goose | Your open source AI agent](https://goose-docs.ai/docs/oi-kit/demos/huddle/). Updated: 2026, Nov 20. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
