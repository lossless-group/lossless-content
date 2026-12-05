---
url: https://tessl.io/
date_created: 2026-12-03
date_modified: 2026-12-04
x_url: https://x.com/tessl_io
linkedin_url: https://www.linkedin.com/company/tesslio/
og_title: "Tessl - Software Factory"
og_description: "Tessl helps teams build software factories through versioned context and repeatable agent workflows to deliver reliable code at scale"
og_image: https://cdn.sanity.io/images/ojuglg5y/production/fa12cfb35dd51f280b764adf7122a6c0f7911e12-2400x1260.png?w=1200&fit=max&auto=format
og_favicon: https://tessl.io/favicon-96x96.png
og_type: website
og_last_fetch: 2026-12-04T20:37:44.464Z
tags:
  - Software-Factories
  - AI-Toolkit
  - Agent-Skills
  - AI-Governance
  - Enterprise-AI
  - Developer-Experience
  - Check-It-Out
  - Technology-Trends
site_uuid: 6e0162bd-d84a-4962-8712-32092e1ec12d
publish: true
title: Tessl
slug: tessl
at_semantic_version: 0.0.0.2
for_clients:
  - Laerdal
  - Param
  - Tonguc
  - Edviro
  - TrustedRouter
  - ProfileHealth
---

[[concepts/Explainers for AI/Software Factories|Software Factories]]
[[concepts/Explainers for AI/Agent Skills|Agent Skills]]
[[concepts/Explainers for AI/Context Engineering|Context Engineering]]

## Value Proposition & Features

Tessl calls itself an "agent enablement platform": a management layer between developers and the coding agents they use, for building, testing, distributing and improving [[concepts/Explainers for AI/Agent Skills|agent skills]] with enterprise security and governance. [^t1] It is agent-agnostic and works with [[Tooling/AI-Toolkit/Generative AI/Code Generators/Claude Code|Claude Code]], [[Tooling/AI-Toolkit/Generative AI/Code Generators/Cursor|Cursor]], GitHub Copilot, Codex, Gemini and others. [^t1]

Tessl's product vocabulary has three layers. A **skill** is a standard a team writes once, such as a review policy or a coding convention. A **loop** puts a skill to work on a schedule, such as automated code review. A **factory** is several loops running together. [^t1]

- **Tessl Registry:** One searchable index of skills across an organization and private workspaces, so teams find existing skills before writing duplicates. Every skill in the registry is scanned and scored before installation. [^t1]
- **Evals and activation tracking:** Shows which skills agents actually use, and runs before-and-after evals on each skill change to catch regressions. [^t1]
- **Skill security:** Scans skills for vulnerabilities and lets teams encode their own security standards as skills. Tessl says one in seven skills it has seen carries a critical security risk. [^t1]
- **Loops:** Ready-made loops include automated code review, skill optimization, and STRIDE- and OWASP-style security scanning on each pull request. [^t1]
- **Model and harness evaluation:** Benchmarks model and [[concepts/Harness Engineering|agent harness]] combinations, and per-task cost in turns and tokens, against a team's own tasks. [^t1]
- **Existing skills:** Scans and inventories skills already in connected repos, so nothing needs migrating first. [^t1]

Pricing starts with a free tier of 1,000 credits a month on one workspace. Publishing and installing skills is free. Org-wide policy gating and audit logs are rolling out for enterprise plans. [^t1]

## Product History

Tessl started with a bolder thesis: **spec-driven development**, where structured specifications capture what to build and how, and code is generated from them. [^t3] On September 16, 2025 it launched its first two products: the **Tessl Framework** (closed beta), which keeps agents on track by writing specs before code, and the **Spec Registry** (open beta), which held over 10,000 specs describing how to use open-source libraries, to cut API hallucinations and version mix-ups. [^t3]

By late 2026 the company's site led with software factories built from skills, loops and evals rather than spec-as-source. [^t1] [^t5] Outside reviewers describe this as a shift toward registry and governance while the original spec-driven engine stayed in beta. [^t5]

Tessl also runs the AI Native Dev podcast and the AI Native DevCon conference, hosted by Guy Podjarny and Simon Maple. [^t1] [^t6]

# History and Origin Story

Tessl was founded in London in early 2024 by Guy Podjarny, who previously founded Snyk (2015) and Blaze (acquired by Akamai), and served as CTO of Akamai's web performance unit. [^t4] He left Snyk at the start of 2024 to start Tessl. [^t4]

## Fundraising History

| Round | Date | Amount | Lead investors |
|---|---:|---:|---|
| Seed | April 2024 | $25M | boldstart ventures, GV |
| Series A | 2024-11-14 | $100M | [[vertical-toolkits/Alternatives/Venture-Capital-Firms/Index Ventures|Index Ventures]] |
| **Total** |  | **$125M** |  |

[[vertical-toolkits/Alternatives/Venture-Capital-Firms/Accel|Accel]] participated in the Series A. [^t2] Fortune reported a valuation of about $750 million, before Tessl had a commercial product. [^t4] [^t5]

# Competitive Landscape

## Who it's for, who it's not for

Tessl is built for engineering organizations where many developers already use coding agents and skills are multiplying faster than anyone can review them. Its customer logos include Cisco, Intercom, JetBrains, Zillow and DeepL, and Cisco's principal engineer describes the need as moving "tens of thousands of engineers" from prompting to context engineering. [^t1]

It is less useful for a solo developer with a handful of skills, who can manage them in a repo directly.

## Viable Alternatives

- **[[Tooling/AI-Toolkit/Agentic AI/Agent-Skills/Skills.sh|Skills.sh]]:** Open directory and installer for agent skills, without Tessl's evals or governance.
- **[[Tooling/Software Development/Developer Experience/DevOps/Port|Port]]:** Software-factory platform that grew out of an internal developer portal, with a Context Lake, agent registry and SDLC governance.
- **[[Tooling/AI-Toolkit/AI Programming Frameworks/Kiro|Kiro]]:** AWS's spec-driven IDE, the closest match to Tessl's original spec-driven framework.
- **GitHub Spec Kit:** Open-source toolkit for spec-driven development with existing coding agents. [^t7]

***

# Sources

[^t1]: [Tessl](https://tessl.io/). [Tessl - Software Factory](https://tessl.io/). Retrieved: 2026, Dec 04.
[^t2]: 2024, Nov 14. Guy Podjarny. [Tessl](https://tessl.io/). [Announcing Our Series A for AI Native Software Development](https://tessl.io/blog/announcing-our-series-a-for-ai-native-software-development). Retrieved: 2026, Dec 04.
[^t3]: 2025, Sep 16. Guy Podjarny. [Tessl](https://tessl.io/). [Announcing Tessl's Products to Unlock the Power of Agents](https://tessl.io/blog/announcing-tessls-products-to-unlock-the-power-of-agents). Retrieved: 2026, Dec 04.
[^t4]: [PMF Show](https://www.pmf.show/). [Tessl Raised $125M Before Launch: How Snyk Founder Guy Podjarny Is Betting on Spec-Driven Development](https://www.pmf.show/blog/tessl-guy-podjarny-125m-spec-driven-development-ai-native). Retrieved: 2026, Dec 04.
[^t5]: [CodeMySpec](https://codemyspec.com/). [Tessl Review (2026): The Spec-as-Source Bet](https://codemyspec.com/blog/tessl-review). Retrieved: 2026, Dec 04.
[^t6]: 2025, Sep 16. [Tessl](https://tessl.io/). [Revolutionising Spec-Driven Development with Tessl's Framework & Registry](https://tessl.io/podcast/revolutionising-spec-driven-development-with-tessl-s-framework-registry). AI Native Dev podcast. Retrieved: 2026, Dec 04.
[^t7]: [Taskade](https://www.taskade.com/). [What Is Spec-Driven Development? Tools and Evidence (2026)](https://www.taskade.com/blog/spec-driven-development). Retrieved: 2026, Dec 04.
