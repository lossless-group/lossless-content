---
site_uuid: 004c8d72-5395-45a4-9c09-dd23fc9467f0
publish: true
title: Agentic SDLC
slug: agentic-sdlc
at_semantic_version: 0.0.0.1
date_created: 2026-12-03
date_modified: 2026-12-07
tags:
  - Agentic-Engineering
  - Graph-Engineering
url: https://www.agentic-sdlc.org/
og_title: Agentic-SDLC.org
og_description: Journaling the journey to agentic software development — the challenges, the wins, and the patterns that work.
og_image: https://www.agentic-sdlc.org/opengraph-image?e95708c2f45ec7aa
og_favicon: https://www.agentic-sdlc.org/icon.png?icon.2x3ogz7uxyid-.png
og_last_fetch: 2026-12-04T01:43:38.154Z
cf_last_run: 2026-12-05T01:42:28.526Z
cf_last_run_model: Perplexity sonar-pro
---

[[concepts/Software Development Lifecycle|Software Development Lifecycle]]

# Defining and Describing Agentic SDLC

![Diagram showing the Agentic SDLC cycle from specification and context engineering through agent execution, evaluation, deployment, and continuous governance](https://media.licdn.com/dms/image/sync/v2/D5627AQFfI0hdwO-Vmg/articleshare-shrink_800/B56Z3EAbd5KoAI-/0/1777109940762?e=2147483647&v=beta&t=Lu0sXVuE4aTmdnmwXFNi1GWDubnwt65RHPsncq9kFSY)

_Agentic SDLC is software delivery reorganized around AI agents that can reason, use tools, and execute work across the development lifecycle._

The term describes a lifecycle in which agents contribute to requirements analysis, architecture, implementation, testing, deployment, and maintenance, while humans provide intent, oversight, evaluation, and approval.[1][4] Unlike conventional SDLC models that generally assume predictable execution, Agentic SDLC treats prompts, context, model behavior, tools, and changing environments as sources of uncertainty requiring continuous observation and correction.[1] Its central shift is from automating isolated coding tasks to orchestrating software development as a governed system of context, workflows, specialized agents, evaluations, and human control.[2][6]

```mermaid
flowchart LR
    S["Intent and specification"] --> C["Context and constraints"]
    C --> A["Agent planning and execution"]
    A --> E["Evaluation and verification"]
    E --> H{"Human approval?"}
    H -->|Yes| D["Deployment and delivery"]
    H -->|No| R["Revision and correction"]
    R --> A
    D --> G["Monitoring and governance"]
    G --> C
```

## Uses in Context

- **Lifecycle redesign:** “Agentic Development Lifecycle” refers to a model for systems in which AI agents sit at the core of product behavior rather than merely accelerating developer productivity.[1]
- **Workflow orchestration:** The term is used to describe an orchestration and automation layer that treats development “as a system, not a collection of interactions.”[2]
- **Human–agent role separation:** Human engineers are framed as orchestrators, reviewers, and decision-makers, while agents perform substantial implementation and delivery work.[4]
- **Governed automation:** Organizations use the term for workflows combining reusable agent skills, explicit hand-offs, approval gates, shared context, and playbooks.[3]
- **Enterprise platform design:** Agentic SDLC platforms are described as providing context management, workflow orchestration, agent management, and governance for scaling AI across engineering.[7]

## History of Use

### Origins

The phrase **“Agentic SDLC”** has no single coiner or first publication. It grew out of practitioner and vendor writing about how to apply autonomous, tool-using agents to software delivery,[1][2] and by April 2026 Cisco's Outshift was describing it as a new evolution in software engineering.[10] Current definitions converge on a lifecycle in which conventional SDLC phases are performed partly by collaborating, role-specialized agents under human oversight.[6]

### Evolution

- **2025:** Practitioner descriptions expanded the idea beyond coding agents by emphasizing orchestration and automation across the development system.[2]
- **2026:** Lifecycle models formalized distinct phases such as preparation, scope framing, agent architecture, simulation, implementation with evaluations, testing, deployment, and continuous governance.[1]
- **2026:** Enterprise implementations increasingly emphasized context engineering, specification-driven development, reusable skills, evidence collection, and approval checkpoints before code generation or release.[5][9]

## Best Real-World Examples

- [dCoder at dLocal](https://www.port.io/case-study/dlocal) — an internal agent reportedly handles 45% of engineering tickets end to end, from ticket interpretation through deployment of a reviewed pull request.[7]
- [Payworks’ governed agentic delivery workflow](https://www.softserveinc.com/en-us/case-study/agentic-delivery-with-control-intact) — uses role-specific skills, reusable playbooks, shared context, human approval gates, and explicit hand-offs across live production work.[3]
- [Fortified Health Security’s AI-rebuilt SDLC](https://www.softserveinc.com/en-us/case-study/how-fortified-health-security-rebuilt-its-entire-sdlc-around-ai) — combines context engineering with specification-driven development and a research–plan–execute workflow.[5]
- [Lemberg Solutions’ digital-bank implementation](https://lembergsolutions.com/case-study/agentic-sdlc-implementation-improve-delivery-process-digital-bank-product-team) — organizes work through skills that define task context, expected outputs, operating rules, verification, and human approval responsibilities.[9]
- [Deloitte Ascend Agentic SDLC](https://www.deloitte.com/us/en/what-we-do/case-studies/a-banks-software-developers-cant-get-by-on-speed-alone.html) — applies agents to requirements, user stories, flow diagrams, unit tests, and integration tests within banking workflows.[8]
- [Overcut’s orchestration model](https://overcut.ai/blog/the-agentic-software-development-lifecycle/) — illustrates the independent-practitioner and startup-oriented view that agentic development requires a system-level automation layer rather than a series of ad hoc assistant interactions.[2]

## Case Studies

**dLocal and dCoder.** dLocal built an internal agent called dCoder on top of a platform that served as the source of truth across engineering systems.[7] The agent reads tickets, performs routine engineering work, and can deploy a reviewed pull request; the reported outcome is that it handles 45% of engineering tickets from start to finish.[7] The case shows that Agentic SDLC depends less on the agent alone than on the surrounding harness: centralized context, workflow orchestration, management of agents, and guardrails.[7]

**Payworks.** Payworks developed a governed workflow for live payroll delivery using Claude and Claude Code, with role-specific skills supporting analysis, requirements and specifications, bounded implementation, and test generation.[3] A production sprint ticket moved through the workflow with shared context, explicit role hand-offs, human approval gates, and reusable playbooks.[3] The result illustrates a key distinction between uncontrolled autonomy and Agentic SDLC: agents may execute across the lifecycle, but production delivery remains bounded by review, governance, and organizational ownership.[3]

**Fortified Health Security and the digital-bank implementations.** Fortified rebuilt its SDLC around context engineering and specification-driven development, using version-controlled architecture, standards, and agent guidelines as a shared context layer and placing governance checkpoints before code generation.[5] In a separate digital-bank implementation, Lemberg Solutions structured agent behavior through skills that specify tasks, required context, outputs, rules, verification steps, and human approval points.[9] Together, these examples show how Agentic SDLC shifts engineering practice toward explicit operational knowledge: the quality of agent work depends on the specifications, evidence, tests, and controls surrounding execution rather than on model capability alone.[5][9]


***

# Sources

[1]: 2026, Feb 04. [epam.com](https://www.epam.com/). [Agentic Development Lifecycle (ADLC) - AI ...](https://www.epam.com/insights/ai/blogs/agentic-development-lifecycle-explained). Updated: 2026, Oct 27. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[2]: 2025, Dec 28. [overcut.ai](https://overcut.ai/). [The Agentic Software Development Lifecycle - Overcut](https://overcut.ai/blog/the-agentic-software-development-lifecycle/). Updated: 2026, Nov 30. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[3]: [softserveinc.com](https://www.softserveinc.com/). [Agentic Delivery, With Control Intact](https://www.softserveinc.com/en-us/case-study/agentic-delivery-with-control-intact). Updated: 2026, Dec 04. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[4]: 2026, Apr 30. [palo-it.com](https://www.palo-it.com/). [What is ADLC? How It's Making Traditional Software Delivery Obsolete](https://www.palo-it.com/en/blog/what-is-adlc). Updated: 2026, Oct 26. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[5]: [softserveinc.com](https://www.softserveinc.com/). [How Fortified Health Security Rebuilt Its Entire SDLC Around AI](https://www.softserveinc.com/en-us/case-study/how-fortified-health-security-rebuilt-its-entire-sdlc-around-ai). Updated: 2026, Oct 16. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[6]: [emergentmind.com](https://www.emergentmind.com/). [Agentic SDLC: Autonomous Software Engineering](https://www.emergentmind.com/topics/agentic-software-development-lifecycle-a-sdlc). Updated: 2026, Nov 13. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[7]: [port.io](https://www.port.io/). [How dLocal built and scaled AI agents across the SDLC with Port](https://www.port.io/case-study/dlocal). Updated: 2026, Nov 29. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[8]: [deloitte.com](https://www.deloitte.com/). [A Bank’s Software Developers Can’t Get By on Speed Alone](https://www.deloitte.com/us/en/what-we-do/case-studies/a-banks-software-developers-cant-get-by-on-speed-alone.html). Updated: 2026, Dec 02. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[9]: [lembergsolutions.com](https://lembergsolutions.com/). [Case study: AI SDLC implementation for digital bank team | Lemberg Solutions](https://lembergsolutions.com/case-study/agentic-sdlc-implementation-improve-delivery-process-digital-bank-product-team). Updated: 2026, Dec 02. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[10]: 2026, Apr 14. [outshift.cisco.com](https://outshift.cisco.com/). [Agentic SDLC: A new evolution in software engineering](https://outshift.cisco.com/blog/ai-ml/agentic-sdlc-new-evolution-in-software-engineering). Updated: 2026, Nov 14. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
