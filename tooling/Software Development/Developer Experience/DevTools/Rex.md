---
date_created: 2026-11-02
date_modified: 2026-12-01
site_uuid: 2dfd0d8d-6fe4-40c2-a796-959db8b26230
publish: true
title: Rex
slug: rex
at_semantic_version: 0.0.0.1
product_of: "[[Tooling/AI-Toolkit/Agentic AI/Agentic Workspaces/Superlogical|Superlogical]]"
tags:
  - MPS-Favorites
  - Influencer-Favorites
  - Lossless-Toolkit
url: https://www.superlogical.com/
og_title: An announcement from Superlogical
og_description: Building the multiplexer for all work.
og_image: https://www.superlogical.com/og.webp
og_favicon: data:image/svg+xml,%3csvg%20width='208'%20height='208'%20viewBox='0%200%20208%20208'%20fill='none'%20xmlns='http://www.w3.org/2000/svg'%3e%3ctitle%3eSuperlogical%3c/title%3e%3c!--%20The%20fill%20attribute%20is%20the%20light-mode%20value%20and%20what%20rasterisers%20see;%20the%20media%20query%20flips%20it%20in%20browsers%20that%20honour%20prefers-color-scheme%20inside%20an%20SVG%20favicon%20(Chrome,%20Edge,%20Firefox).%20Others%20fall%20back%20to%20the%20PNGs.%20--%3e%3cstyle%3e%20@media%20(prefers-color-scheme:%20dark)%20{%20path%20{%20fill:%20%23F8F8F8;%20}%20}%20%3c/style%3e%3cpath%20d='M133.465%2084.9314L112.128%20138.08C102.781%20161.003%2082.6631%20175%2059.2941%20175H28L33.893%20147.614H54.6203C68.8449%20147.614%2080.2246%20139.5%2086.7273%20123.474L108.471%2069.92C117.818%2046.9971%20137.936%2033%20161.305%2033L180%2033L174.107%2060.3857H165.979C151.754%2060.3857%20140.171%2068.5%20133.465%2084.9314Z'%20fill='%23202020'/%3e%3c/svg%3e
og_site_name: Superlogical
og_type: website
og_last_fetch: 2026-12-01T07:20:35.586Z
for_clients:
  - Laerdal
  - Edviro
  - Param
  - Tonguc
  - AI-Camp
  - FullStackVC
  - Ynteract
cf_last_run: 2026-12-01T07:24:24.110Z
cf_last_run_model: Perplexity sonar-pro
cf_retrieved_source_count: 1
cf_last_run_retrieval: 2026-12-01T07:24:24.110Z
---

[[concepts/Explainers for Tooling/Terminal Multiplexers|Multiplexer]]
[[Tooling/AI-Toolkit/Agentic AI/Agentic Workspaces/Superlogical|Superlogical]]


Rex is [[Tooling/AI-Toolkit/Agentic AI/Agentic Workspaces/Superlogical|Superlogical]]’s cross-platform terminal and work multiplexer, described as “the multiplexer for all work.” It combines persistent terminal sessions, remote access, automation, and agent control while supporting self-hosted operation and no required account. [^78vdlh]

## Value Proposition & Features

Rex is intended as a drop-in replacement for a conventional terminal, adding persistent sessions, responsive remote connections, activity status, and a unified interface for local and remote work. [^b8a90l] Its positioning fits the broader concept of [[concepts/Explainers for Tooling/Terminal Multiplexers|Terminal Multiplexers]], but extends beyond terminal multiplexing into automation and human–agent collaboration.

- **Persistent sessions and session restore:** Rex restores sessions, tabs, panes, labels, and full terminal history after a client or server restart. [^zq0p7j]
- **Remote servers:** Rex can run as a server on Linux, FreeBSD, and Windows so clients can access remote hosts. [^78vdlh] [^dcpm62] [^ddy4n8]
- **Cross-platform clients:** macOS is available to testers; iOS and Windows applications are in testing, while a Linux client is not yet in testing. [^dcpm62]
- **CLI administration:** The `rex` CLI can create sessions, split panes, list clients, and disconnect clients. [^hw3k07]
- **Lua automation:** The CLI includes a Lua scripting interface for automation. [^hw3k07]
- **Agent integration:** Rex provides an agent skill for tools such as Claude Code and Codex to open tabs, split panes, inspect terminal screens, and control connected applications. [^78vdlh]
- **Program activity status:** Applications can communicate whether they are idle, working, waiting, finished, or failed through a generic terminal protocol. [^a2i7vl]
- **Self-hosting and privacy:** Rex clients and servers can be self-hosted, require no account, and are designed not to share user data. [^b8a90l]

## Screenshots

![Rex screenshot 1](https://www.superlogical.com/rex/docs/og/reference/mac-settings.webp)
*Source: [superlogical.com](https://www.superlogical.com/rex/docs/reference/mac-settings)*

# History and Origin Story

The available sources describe Rex as a Superlogical product entering public testing, initially limited to its macOS application, with the macOS app able to self-host a Rex server and connect to other Rex servers. [^b8a90l] The available results do not identify Rex’s founders, founding date, or key historical inflection points.

# Market Sizing

## Category, Market Size, and Category Growth

Rex fits the categories of terminal multiplexer, remote-development tool, developer-experience software, and agentic workspace infrastructure. The available results do not provide a credible market-size or category-growth estimate specific to these categories or to Rex.

# Competitive Landscape

## Who it's for, who it's not for

Rex is aimed at developers and technical teams running long-lived local or remote terminal work, coding agents, builds, deployments, and other processes that benefit from persistent sessions, session recovery, scripting, and multi-client access. [^78vdlh] [^hw3k07] [^a2i7vl]

It is not a strong fit for users seeking a conventional terminal with no server component, no automation layer, or no beta-testing constraints; several clients and servers remain limited to testers. [^dcpm62] [^ddy4n8]

## Viable Alternatives

- **tmux:** A mature terminal multiplexer for persistent sessions and pane management, but without Rex’s integrated graphical clients and documented agent-control layer.
- **GNU Screen:** A traditional terminal multiplexer suited to persistent shell sessions, with a more limited modern interface.
- **iTerm2:** A macOS terminal with extensive local terminal features, but not a direct equivalent to Rex’s cross-platform client/server model.
- **Zellij:** A modern terminal multiplexer focused on pane and tab workflows, making it a close alternative for users primarily seeking structured terminal sessions.
- **WezTerm:** A cross-platform terminal emulator with multiplexing capabilities, suitable for users who want a terminal-first alternative rather than Rex’s broader work-multiplexer model.

## Competitor Table

| Competitor | Description |
|---|---|
| [tmux](https://github.com/tmux/tmux) | Mature terminal multiplexer centered on persistent sessions, windows, and panes. |
| [GNU Screen](https://www.gnu.org/software/screen/) | Established terminal multiplexer for persistent shell sessions. |
| [Zellij](https://zellij.dev/) | Modern terminal workspace emphasizing panes, tabs, layouts, and extensibility. |
| [iTerm2](https://iterm2.com/) | Feature-rich macOS terminal emulator with local session and pane workflows. |
| [WezTerm](https://wezterm.org/) | Cross-platform terminal emulator with multiplexing and scripting features. |


***

# Sources

[^78vdlh]: [superlogical.com](https://www.superlogical.com/). [www.superlogical.com](https://www.superlogical.com/rex/docs/llms.txt). Updated: 2026, Nov 27. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^b8a90l]: [superlogical.com](https://www.superlogical.com/). [Superlogical Devlog](https://www.superlogical.com/updates/rss.xml). Updated: 2026, Nov 04. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^dcpm62]: [superlogical.com](https://www.superlogical.com/). [Installation · Rex Docs](https://www.superlogical.com/rex/docs/installation?ref=t01.li). Updated: 2026, Nov 20. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^ddy4n8]: [superlogical.com](https://www.superlogical.com/). [Installing on Windows · Rex Docs](https://www.superlogical.com/rex/docs/windows/installation). Updated: 2026, Nov 24. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^hw3k07]: [superlogical.com](https://www.superlogical.com/). [www.superlogical.com](https://www.superlogical.com/rex/docs/automate/cli.md). Updated: 2026, Nov 27. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[6]: [superlogical.com](https://www.superlogical.com/). [Running on Windows · Rex Docs](https://www.superlogical.com/rex/docs/windows/running). Updated: 2026, Nov 28. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[7]: [superlogical.com](https://www.superlogical.com/). [www.superlogical.com](https://www.superlogical.com/rex/docs/freebsd/installation.md). Updated: 2026, Nov 24. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^zq0p7j]: 2026, Nov 25. [superlogical.com](https://www.superlogical.com/). [Features Session Restore - Rex Docs - Superlogical](https://www.superlogical.com/rex/docs/features/session-restore). Updated: 2026, Nov 28. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^a2i7vl]: [superlogical.com](https://www.superlogical.com/). [llms-full.txt - Superlogical](https://www.superlogical.com/rex/docs/llms-full.txt). Updated: 2026, Nov 30. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[10]: 2026, Nov 27. [superlogical.com](https://www.superlogical.com/). [Resume Rules · Rex Docs - superlogical.com](https://www.superlogical.com/rex/docs/customize/resume-rules). Updated: 2026, Nov 28. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.

[^cvx69s]: 2026, Oct 22. "[Rex, the Superlogical terminal: persistent sessions, native Tailscale and tabs on the left - Café con Codely ﹤🍍﹥ Codely | Codely](https://codely.com/en/cafe/rex-terminal-t02c)". Javi and Rafa · Café con Codely. [Codely](https://codely.com).

[^v9w16l]: 2026, Nov 12. "[Rex: Mitchell Hashimoto's New Terminal Built for AI Coding Agents | MindStudio](https://www.mindstudio.ai/blog/rex-terminal-mitchell-hashimoto)". Mitchell Hashimoto. [MindStudio](https://www.mindstudio.ai).

## Sources (retrieved)

[^E1]: [superlogical.com](https://www.superlogical.com/). [Superlogical](https://www.superlogical.com/). Generated: 2026, Dec 01. [Exa.ai](https://exa.ai) API response.
