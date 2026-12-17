---
site_uuid: 3423a969-e2cc-4f5f-b80a-f9d0f9edbc12
publish: true
title: Contract Net Protocol
slug: contract-net-protocol
at_semantic_version: 0.0.0.1
date_created: 2026-10-07
date_modified: 2026-12-08
cf_last_run: 2026-12-08T16:37:03.864Z
cf_last_run_model: Perplexity sonar-pro
tags:
  - Agentic-AI
  - Open-Specifications
  - Robotics
for_clients:
  - Humain
  - Alpha-JWC
aliases:
  - CNP
---

# Defining and Describing Contract Net Protocol

![Diagram of manager and contractor agents exchanging task announcements, bids, awards, and completion reports](https://img-c.udemycdn.com/course/480x270/6460497_83df_2.jpg)

_The Contract Net Protocol turns distributed problem solving into a structured market for tasks._

The Contract Net Protocol (CNP) is a high-level communication and control protocol for distributed problem solvers, introduced by Reid G. Smith in 1980. [^a7oz73] It coordinates autonomous agents by allowing one agent to announce a task, other agents to submit proposals, and the announcing agent to award the task to a selected contractor. [^a7oz73] The protocol applies when responsibilities, capabilities, resources, or costs are distributed across multiple nodes and must be coordinated without a single centralized scheduler. [^a7oz73] [^7bn71i] Its significance lies in combining decentralized decision-making with explicit message exchanges and negotiated task allocation. [^a7oz73] [^t4wh3w]

```mermaid
flowchart LR
M["Manager agent"] -->|"Announces task"| C["Contractor agents"]
C -->|"Submit proposals"| M
M -->|"Awards task"| W["Selected contractor"]
W -->|"Reports result"| M
```

# Uses in Context

- In distributed artificial intelligence, “contract net” describes a protocol for allocating subtasks among autonomous problem-solving nodes. [^a7oz73]
- In multi-agent systems, CNP is invoked as a negotiation-based mechanism for dynamic task allocation through calls for proposals, bids, acceptances, and rejections. [^t4wh3w]
- In robotics, the protocol is used to assign tasks among robots with different locations, capabilities, workloads, or estimated costs. [^7bn71i] [^wi5zw2]
- In auction-based coordination, CNP refers to a decentralized approximation of centralized resource allocation, often using local bids or utility estimates. [^wi5zw2]
- In software and AI research, “Contract Net style” commonly denotes implementations in which agents make independent decisions and coordinate through lightweight messages. [^j7an6e]
- In scheduling research, CNP can be extended with richer task descriptions, iterative proposal revision, negotiation memory, or validation mechanisms. [^i87ib6]

# History of Use

## Origins

- Reid G. Smith introduced the Contract Net Protocol in the paper “The Contract Net Protocol: High-Level Communication and Control in a Distributed Problem Solver,” published in *IEEE Transactions on Computers* in December 1980. [^a7oz73] [^o5czdo]
- Smith described it as “a high-level protocol for communication among the nodes in a distributed problem solver.” [^a7oz73]
- The original work included an experimental system called CNET and framed the protocol as a mechanism for both communication and control among distributed nodes. [^a7oz73]
- The protocol’s core relationship is between a manager, which announces a task, and contractors, which evaluate the task and submit proposals. [^a7oz73]

## Evolution

- **1980 — Distributed problem solving:** The original CNP established task announcement, proposal submission, contractor selection, and result reporting as a structured coordination cycle among distributed nodes. [^a7oz73] [^o5czdo]
- **1983 — Negotiation as a general coordination metaphor:** Davis and Smith expanded the conceptual treatment of distributed negotiation in “Negotiation as a Metaphor for Distributed Problem Solving,” helping connect contract-net ideas with broader artificial-intelligence negotiation research. [^wi5zw2]
- **2000s onward — Physical multi-robot coordination:** Researchers adapted CNP-style auctions for robot teams, including MURDOCH, which used auctions and publish/subscribe communication to allocate tasks among robots. [^wi5zw2]
- **2020s — Semantic and learning-assisted negotiation:** Recent research has proposed extensions combining CNP with large language models, semantic calls for proposals, progressive information disclosure, iterative proposal revision, and deterministic validation. [^i87ib6]

# Best Real-World Examples

- [CNET](https://www.cs.ucf.edu/~lboloni/Teaching/EEL6788_2008/papers/The_Contract_Net_Protocol_Dec-1980.pdf) — Smith’s experimental system for demonstrating Contract Net communication and control among distributed problem-solving nodes. [^a7oz73]
- [MURDOCH](https://ai.stanford.edu/~gerkey/research/final_papers/tra01.pdf) — A multi-robot auction system explicitly described as a variant of the Contract Net Protocol. [^wi5zw2]
- [Vacuum-cleaning robot task allocation](https://reference-global.com/download/article/10.2478/v10312-012-0001-7.pdf) — An experimental study applying CNP to multi-robot task allocation in a domestic-cleaning scenario. [^7bn71i]
- [Multi-agent auction task allocation](https://github.com/alizangeneh/multi-agent-auction-task-allocation) — An open-source implementation in which autonomous agents independently make decisions and coordinate through Contract Net-style auctions. [^j7an6e]
- [MSDM task-allocation research](https://www.scs.cmu.edu/~softagents/papers/msdm09_dai.pdf) — A competitive multi-agent scheduling model in which tasks are auctioned to contractees that submit the prices required to accept them. [^q2ndp6]
- [MAS-DecStream](https://arxiv.org/html/2608.12371v1) — A proposed stream-processing scheduler extending classical CNP with semantic task descriptions, proposal revision, and negotiation memory. [^i87ib6]

# Case Studies

**MURDOCH and physical multi-robot coordination.** Gerkey and Mataric developed MURDOCH as an auction-based system for dynamic task allocation among groups of robots. [^wi5zw2] The system used a publish/subscribe communication model and implemented a variant of CNP in which simple auctions allocated tasks to robots. [^wi5zw2] Its reported contribution was empirical: distributed negotiation mechanisms were shown to be viable for coordinating physical multi-robot systems. [^wi5zw2] The case demonstrates how CNP can move beyond abstract software agents into environments where robots must account for physical resources, workloads, and changing task conditions. [^wi5zw2]

**Vacuum-cleaning robot allocation.** An experimental study examined CNP for allocating cleaning tasks among multiple vacuum robots. [^7bn71i] The work treated CNP as an interaction protocol for task allocation and analyzed its behavior in a specific multi-robot domain. [^7bn71i] The example shows how the manager–contractor pattern can decompose a larger mission into local assignments while allowing individual robots to compete or volunteer according to their capabilities and current state. [^7bn71i]

**Open-source and contemporary extensions.** A modern open-source implementation applies Contract Net-style auction allocation to decentralized multi-agent coordination, with agents making local decisions and exchanging lightweight messages. [^j7an6e] More recent scheduling research proposes extending classical CNP with semantic calls for proposals, progressive context disclosure, multiple rounds of proposal revision, negotiation memory, and deterministic validation. [^i87ib6] Together, these developments show that CNP remains less a fixed software package than a reusable coordination pattern: its original task-announcement and bidding cycle can be adapted to robotics, distributed scheduling, edge computing, and learning-assisted agents. [^a7oz73] [^j7an6e] [^i87ib6]


***

# Sources

[^a7oz73]: [cs.ucf.edu](https://www.cs.ucf.edu/). [ The Contract Net Protocol: High-Level Communication and Control in a Distributed Problem Solver](https://www.cs.ucf.edu/~lboloni/Teaching/EEL6788_2008/papers/The_Contract_Net_Protocol_Dec-1980.pdf). Updated: 2026, Sep 17. Generated: 2026, Dec 08. [Perplexity](https://www.perplexity.ai/) API response.
[^o5czdo]: [dl.acm.org](https://dl.acm.org/). [ITCO: Vol 29, No 12](https://dl.acm.org/toc/itco/1980/29/12). Updated: 2026, Nov 09. Generated: 2026, Dec 08. [Perplexity](https://www.perplexity.ai/) API response.
[^7bn71i]: [reference-global.com](https://reference-global.com/). [Applied Computer Systems](https://reference-global.com/download/article/10.2478/v10312-012-0001-7.pdf). Updated: 2026, Nov 13. Generated: 2026, Dec 08. [Perplexity](https://www.perplexity.ai/) API response.
[^j7an6e]: 2025, Dec 11. [github.com](https://github.com/). [GitHub - alizangeneh/multi-agent-auction-task-allocation](https://github.com/alizangeneh/multi-agent-auction-task-allocation). Updated: 2026, Oct 13. Generated: 2026, Dec 08. [Perplexity](https://www.perplexity.ai/) API response.
[^t4wh3w]: [emergentmind.com](https://www.emergentmind.com/). [Contract Net Protocols](https://www.emergentmind.com/topics/contract-net-protocols). Updated: 2026, Dec 03. Generated: 2026, Dec 08. [Perplexity](https://www.perplexity.ai/) API response.
[^wi5zw2]: [ai.stanford.edu](https://ai.stanford.edu/). [Sold!: auction methods for multirobot coordination - Robotics and Automation, IEEE Transactions on](https://ai.stanford.edu/~gerkey/research/final_papers/tra01.pdf). Updated: 2026, Nov 19. Generated: 2026, Dec 08. [Perplexity](https://www.perplexity.ai/) API response.
[^i87ib6]: [arxiv.org](https://arxiv.org/). [Multi-Agent Scheduling with LLM-Assisted Contract Net Negotiation ...](https://arxiv.org/html/2608.12371v1). Updated: 2026, Oct 10. Generated: 2026, Dec 08. [Perplexity](https://www.perplexity.ai/) API response.
[8]: [emergentmind.com](https://www.emergentmind.com/). [Contract Net Protocol (CNP)](https://www.emergentmind.com/topics/contract-net-protocol-cnp). Updated: 2026, Nov 06. Generated: 2026, Dec 08. [Perplexity](https://www.perplexity.ai/) API response.
[^q2ndp6]: [scs.cmu.edu](https://www.scs.cmu.edu/). [MSDM 2009 Workshop Proceedings](https://www.scs.cmu.edu/~softagents/papers/msdm09_dai.pdf). Updated: 2026, Oct 28. Generated: 2026, Dec 08. [Perplexity](https://www.perplexity.ai/) API response.
[10]: [ppgia.pucpr.br](https://www.ppgia.pucpr.br/). [The Contract Net Protocol: High-Level Communication and Control in a Distributed Problem Solver](https://www.ppgia.pucpr.br/~fabricio/ftp/Aulas/Mestrado/AS/Aula4/The_Contract_Net_Protocol_Dec-1980.pdf). Updated: 2026, Jun 26. Generated: 2026, Dec 08. [Perplexity](https://www.perplexity.ai/) API response.
- Transcript: [[Future of AI What happens in 2027 and 2028 Daniel Kokotajlo and Lex Fridman]] — source: https://youtu.be/_Hd7iIltxgI?si=kEVAzo6OGkWmKkPX
