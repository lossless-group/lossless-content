---
site_uuid: 9e6e6860-10e4-4777-a2a5-98b9f0d482fb
publish: true
title: Self-Improving Agents
slug: self-improving-agents
at_semantic_version: 0.0.0.1
date_created: 2026-08-09
date_modified: 2026-12-03
tags:
  - Agentic-AI
cf_last_run: 2026-12-03T00:55:30.339Z
cf_last_run_model: Perplexity sonar-pro
for_clients:
  - Laerdal
  - Edviro
  - Param
  - Parslee
  - Tonguc
  - Lossless
  - FullStackVC
---

# Defining and Describing Self-Improving Agents

![Conceptual diagram showing a self-improving coding agent evaluating and revising its own tools, prompts, memory, and code](https://www.preprints.org/frontend/picture/ms_xml/manuscript/1c2bdfc61b6dd77da822024ed82315ef/preprints-223653-g013.png)

_Self-improving agents are AI systems that turn experience into measurable improvements in their own behavior, workflows, or implementation._

The concept covers agents that inspect execution results, learn from feedback, and update model-adjacent components such as prompts, memory, tools, control logic, or code. [^orba55] More ambitious systems modify their own source code and evaluate the resulting versions on held-out tasks or benchmarks. [^5x7pnc] The idea matters because it shifts agent development from one-time engineering toward iterative, partially autonomous optimization. [^v2gek9]

```mermaid
flowchart LR
I["Task experience"] --> A["Agent execution"]
A --> E["Evaluation signal"]
E --> U["Self modification"]
U --> V["Validation"]
V --> A
V --> R["Improved agent version"]
```

# Uses in Context

- In AI research, “self-improvement” describes an agent converting experience into accumulated capability gains with minimal or no human input. [^orba55]
- In software engineering, the term refers to agents that inspect traces, distinguish runtime failures from model limitations, and rewrite parts of their own harness. [^v2gek9]
- In theoretical AI, it evokes the Gödel-machine proposal: an AI that searches for self-modifications that are provably beneficial. [^5x7pnc]
- In coding-agent research, it describes systems that alter their own code and validate those changes against coding benchmarks. [^5x7pnc]
- In evaluation, recursive self-improvement is treated as an empirical question: whether an agent can autonomously design, implement, and optimize another agent or workflow. [^reb4yc]

# History of Use

## Origins

- A major theoretical precursor is Jürgen Schmidhuber’s Gödel machine, described as an AI that repeatedly searches for proofs that a self-rewrite would improve its expected utility. [^5x7pnc]
- The modern research framing treats the agent as a combination of a foundation model and an operational scaffold consisting of prompts, memory, tools, and control logic; self-improvement updates the model or scaffold using internally obtained signals. [^orba55]
- The Darwin Gödel Machine research presents a practical realization of this lineage: an agent iteratively modifies its own code, validates each modification, and maintains an archive of generated agents. [^5x7pnc]

## Evolution

- **2007 — Formal self-modification:** The Gödel-machine idea framed self-improvement as provably beneficial self-rewriting rather than ordinary parameter training. [^5x7pnc]
- **2025 — Empirical coding agents:** Zhang, Hu, Lu, Lange, and Clune introduced the Darwin Gödel Machine, combining self-referential code modification with evolutionary exploration and benchmark-based validation. [^5x7pnc] [^g0owq8]
- **2026 — System-level harnesses and evaluation:** Later work generalized self-improvement to agent harnesses that rewrite prompts, tools, memory, and control code, while new benchmarks evaluated whether agents could autonomously develop task-specific agents. [^v2gek9] [^reb4yc] [^orba55]

# Best Real-World Examples

- [Darwin Gödel Machine](https://arxiv.org/html/2505.22954) — a research system that modifies its own coding-agent implementation, evaluates changes, and archives successful variants. [^5x7pnc]
- [Gödel machine](https://arxiv.org/html/2505.22954) — a theoretical architecture centered on proving that a self-modification improves expected performance. [^5x7pnc]
- [Meta-Agent Challenge](https://arxiv.org/html/2606.04455v1) — an open evaluation framework in which a code agent iteratively develops an agent artifact against held-out tests. [^reb4yc]
- [Self-improving agent harnesses](https://arxiv.org/html/2611.22299) — a framework for systems that analyze execution traces and rewrite their own operational code. [^v2gek9]
- [Modern agentic-systems survey](https://arxiv.org/html/2607.13104) — a taxonomy organizing self-improvement by update target and by the signals driving change. [^orba55]
- [DGM coding-agent experiments](https://arxiv.gg/abs/2505.22954) — reported improvements in SWE-bench performance from 20.0% to 50.0% and Polyglot performance from 14.2% to 30.7%. [^uumk6i]

# Case Studies

The **Darwin Gödel Machine** is the clearest empirical example. Zhang, Hu, Lu, Lange, and Clune proposed a system that selects coding agents from an archive, has them generate modified versions of themselves, and evaluates those versions on coding tasks. [^5x7pnc] [^bmgae7] Unlike a fixed meta-agent that repeatedly applies the same improvement procedure, the system also improves the mechanism used to modify its own codebase. [^5x7pnc] The reported system discovered enhancements including better code-editing tools, long-context management, and peer-review mechanisms; one published summary reports SWE-bench increasing from 20.0% to 50.0% and Polyglot from 14.2% to 30.7%. [^uumk6i] The case shows that self-improvement can mean search over agent architectures and workflows, not only retraining a foundation model.

The **Meta-Agent Challenge** operationalizes self-improvement as autonomous agent development. A code agent receives a sandbox, an evaluation API, a time limit, and a held-out test set, then iteratively programs an agent artifact intended to maximize performance across multiple domains. [^reb4yc] This setup separates improvement from vague claims of “learning”: the agent must produce a revised artifact whose performance can be measured independently. [^reb4yc] The case demonstrates why benchmarks, isolation, and held-out evaluation are central safeguards against agents merely optimizing for visible tests.

The emerging **self-improving harness** framework broadens the target beyond source-code rewriting. These systems inspect their own execution traces, identify whether failures arise from runtime bugs or model limitations, and modify prompts, tools, workflows, or control code accordingly. [^v2gek9] [^orba55] This approach treats an agent as a configurable scaffold around a foundation model rather than as model weights alone. [^orba55] It shows how self-improvement is likely to enter practical systems: through constrained, testable changes to the surrounding harness before fully autonomous modification of the underlying model.


***

# Sources

[^5x7pnc]: [arxiv.org](https://arxiv.org/). [Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents](https://arxiv.org/html/2505.22954). Updated: 2026, Nov 05. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^bmgae7]: 2026, Apr 20. [proceedings.iclr.cc](https://proceedings.iclr.cc/). [Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents](https://proceedings.iclr.cc/paper_files/paper/2026/hash/aa5f5e6eb6f613ec412f1d948dfa21a5-Abstract-Conference.html). Updated: 2026, Oct 02. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^v2gek9]: [arxiv.org](https://arxiv.org/). [Harnesses That Improve Themselves: A Unifying Framework for Self-Improving Agent Harnesses](https://arxiv.org/html/2611.22299). Updated: 2026, Nov 18. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[4]: [academy.dair.ai](https://academy.dair.ai/). [Open-Ended Evolution of Self-Improving Agents](https://academy.dair.ai/papers/open-ended-evolution-of-self-improving-agents). Updated: 2026, Nov 30. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^g0owq8]: 2026, Jan 28. [dblp.uni-trier.de](https://dblp.uni-trier.de/). [dblp: Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents.](https://dblp.uni-trier.de/rec/journals/corr/abs-2505-22954.html). Updated: 2026, Jan 29. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^reb4yc]: [arxiv.org](https://arxiv.org/). [The Meta-Agent Challenge: Are Current Agents Capable of ...](https://arxiv.org/html/2606.04455v1). Updated: 2026, Aug 12. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^uumk6i]: [arxiv.gg](https://arxiv.gg/). [Darwin Godel Machine: Open-Ended Evolution of Self-Improving ...](https://arxiv.gg/abs/2505.22954). Updated: 2026, Nov 03. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[8]: [mwolf.dev](https://mwolf.dev/). [darwin-godel-machine-open-ended-evolution-of-self-improving-agents](https://mwolf.dev/library/darwin-godel-machine-open-ended-evolution-of-self-improving-agents/darwin-godel-machine-open-ended-evolution-of-self-improving-agents). Updated: 2026, Nov 06. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[9]: 2026, Nov 25. [app.cochat.ai](https://app.cochat.ai/). [Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents – Citation check](https://app.cochat.ai/papers/10.48550/arxiv.2505.22954). Updated: 2026, Nov 29. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^orba55]: [arxiv.org](https://arxiv.org/). [Self-Improvements in Modern Agentic Systems: A Survey](https://arxiv.org/html/2607.13104). Updated: 2026, Jul 16. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
