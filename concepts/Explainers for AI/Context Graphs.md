---
date_created: 2026-12-02
date_modified: 2026-12-05
site_uuid: bf9be97d-d3d8-4908-88f2-4622f6b85dcb
publish: true
title: Context Graphs
slug: context-graphs
at_semantic_version: 0.0.0.1
cf_last_run: 2026-12-05T02:32:58.910Z
cf_last_run_model: Perplexity sonar-pro
tags:
  - Enterprise-AI
  - Lossless-Thinking
  - Context-Layers
  - Context-Management
  - Context-Engineering
---



https://dev.to/ganadiotis/beyond-context-graphs-how-ontology-semantics-and-knowledge-graphs-define-context-the-year-of-1apn

# Defining and Describing Context Graphs

![Conceptual diagram showing a context graph connecting enterprise data, decisions, operations, time, provenance, and AI reasoning](https://website-assets.atlan.com/img/context-engineering-stack-architecture.webp)

_Context graphs turn disconnected organizational evidence into a map that AI can traverse, explain, and use._

A context graph is a structured, queryable representation of entities, relationships, and the contextual information surrounding them. [^z2o88e] [^rql3g9] Unlike a conventional knowledge graph that may represent a fact as a simple subject–predicate–object triple, a context graph can attach time validity, geographic scope, source provenance, confidence, and decision history to that fact. [^z2o88e] [^hf30o8] The term is used in both academic and industry settings, but its meaning is not fully standardized: academic work emphasizes contextualized knowledge-graph reasoning, while newer enterprise usage emphasizes institutional memory and AI-agent grounding. [^z2o88e] [^x1mxr8] [^jksz9o]

```mermaid
flowchart LR
A["Data sources"] --> B["Entities and events"]
B --> C["Typed relationships"]
C --> D["Time and provenance"]
D --> E["Context graph"]
E --> F["AI reasoning"]
F --> G["Traceable decisions"]
```

## Uses in Context

- **[[concepts/Explainers for AI/Artificial Intelligence|Enterprise AI]] grounding:** The term describes a semantic layer connecting structured data, documents, decisions, and operational signals so AI can reason over business context. [^j0k267] [^jksz9o]
- **Institutional memory:** Foundation Capital describes a context graph as “institutional memory for how an organization makes decisions,” including how work actually happens rather than only how procedures are documented. [^x1mxr8]
- **Software engineering:** In software environments, context graphs connect code, issues, pipelines, deployments, vulnerabilities, ownership, and incidents for AI agents. [^zv551m]
- **Temporal and provenance-aware reasoning:** Academic usage extends knowledge graphs with information such as when a fact was valid, where it applied, and which source supported it. [^z2o88e] [^hf30o8]
- **Retrieval and multi-hop analysis:** Context graphs organize typed relationships and metadata so AI systems can traverse connected evidence rather than retrieve isolated documents. [^5rt2iz] [^rql3g9]
- **Decision traceability:** Industry descriptions use the concept to connect decisions to the data, rationale, actors, and downstream effects that produced them. [^x1mxr8] [^jksz9o]

# History of Use

## Origins

- **2024 — Academic formalization:** The paper *Context Graph* presented “contextual graphs” as an extension of conventional knowledge graphs that incorporates temporal validity, geographic location, and source provenance. [^z2o88e] [^hf30o8]
- **2024 — Reasoning-oriented definition:** The paper positioned contextual graphs as a basis for formal definitions and knowledge-reasoning tasks beyond ordinary triple-based representations. [^z2o88e]
- **2025 onward — Enterprise reinterpretation:** TrustGraph’s manifesto defined a context graph simply as “a triples-representation of data that is optimized for usage with AI,” linking the term to open-source work on graph-based LLM systems. [^xqfdw7]
- **Late 2025 onward — Decision-centric framing:** Foundation Capital popularized a related interpretation centered on “decision traces”: records of how organizations actually make decisions across systems and time. [^x1mxr8]

## Evolution

- **2024 — From knowledge graphs to contextual graphs:** Academic work expanded graph facts with dimensions such as time, place, and provenance, enabling more precise contextual reasoning. [^z2o88e] [^hf30o8]
- **2025 — From facts to institutional memory:** Venture and startup discourse shifted emphasis toward capturing organizational decisions, precedent, and operational practice. [^x1mxr8]
- **2026 — From enterprise search to agent infrastructure:** Industry descriptions increasingly frame context graphs as infrastructure for AI agents that need connected business entities, code, workflows, and decision history. [^j0k267] [^zv551m] [^rql3g9]

# Best Real-World Examples

- [TrustGraph](https://trustgraph.ai/news/context-graph-manifesto/) — An open-source project that represents data as AI-optimized triples and positions graph structure as infrastructure for LLM applications. [^xqfdw7]
- [Context Graph academic research](https://arxiv.org/abs/2406.11160) — A research framework that adds time validity, location, and provenance to knowledge-graph representations. [^z2o88e]
- [Cognition](https://www.cognition.ai/) — An AI-software company associated with applying context-graph ideas to coding-agent workflows involving code, projects, and organizational context. [^x1mxr8]
- [GitLab](https://about.gitlab.com/topics/context-graph/) — A software-development example in which code, issues, pipelines, deployments, vulnerabilities, and ownership form a connected context model for AI agents. [^zv551m]
- [Nexarag](https://joss.theoj.org/papers/10.21105/joss.09910) — An open-source research platform for curating, visualizing, and sharing reproducible knowledge-graph contexts for LLM research. [^t5onh3]
- [PuppyGraph](https://www.puppygraph.com/blog/context-graph) — A graph platform description that models customers, transactions, services, tickets, commits, and other entities with typed relationships and metadata. [^rql3g9]
- [Atlan](https://atlan.com/know/what-is-a-context-graph.md) — A data-context interpretation that connects assets, relationships, and the history of decisions made about those assets. [^jksz9o]

# Case Studies

**[[Tooling/Products/TrustGraph]] and the open-source AI-graph approach.** TrustGraph’s founders, Mark Adams and Daniel Davis, describe working on graph infrastructure for AI for more than two years before publishing their manifesto, while identifying the project as open source for approximately eighteen months at the time of publication. [^xqfdw7] Their formulation treats a context graph as an AI-optimized triples representation rather than merely a document index. [^xqfdw7] This approach shows how the concept can function as a practical data model for LLM applications: entities and relations remain explicit, while graph traversal supplies connected context for generation and reasoning. [^xqfdw7] [^rql3g9]

**Context Graph as a research extension of knowledge graphs.** The 2024 paper *Context Graph* starts from limitations in conventional triple-based knowledge graphs and proposes contextual graphs that incorporate temporal validity, geographic location, and source provenance. [^z2o88e] [^hf30o8] The research also defines reasoning tasks over these graphs, indicating that context is not just descriptive metadata but part of the computational problem itself. [^z2o88e] This case demonstrates the academic lineage of the concept and distinguishes it from later enterprise marketing usage: the research emphasis is formal representation and reasoning, whereas enterprise accounts often emphasize AI grounding and organizational memory. [^z2o88e] [^x1mxr8] [^jksz9o]

**Decision traces and organizational memory.** Foundation Capital’s account reframes context graphs around the records created when organizations make decisions across systems and over time. [^x1mxr8] In this interpretation, the graph captures not only official process documentation but also the practical precedent, rationale, and operational behavior that shape outcomes. [^x1mxr8] Related enterprise descriptions connect this model to structured databases, documents, emails, meeting transcripts, APIs, tickets, and operational signals, allowing AI systems to relate business entities to decisions and workflows. [^j0k267] [^jksz9o] The case shows why context graphs matter for agents: reliable action requires knowing not only what data exists, but how it was produced, interpreted, changed, and used before. [^x1mxr8] [^zv551m]


***

# Sources

[^xqfdw7]: 2025, Dec 31. [trustgraph.ai](https://trustgraph.ai/). [The Context Graph Manifesto](https://trustgraph.ai/news/context-graph-manifesto/). Updated: 2026, Dec 04. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^j0k267]: 2026, Apr 23. [blog.coforge.com](https://blog.coforge.com/). [What Is a Context Graph? Fixing the Enterprise Knowledge Gap - Blogs](https://blog.coforge.com/blog/what-is-a-context-graph-fixing-the-enterprise-knowledge-gap). Updated: 2026, Nov 28. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^z2o88e]: [arxiv.org](https://arxiv.org/). [Context Graph](https://arxiv.org/pdf/2406.11160). Updated: 2026, May 19. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^x1mxr8]: 2026, Jan 30. [foundationcapital.com](https://foundationcapital.com/). [Context graphs, one month in](https://foundationcapital.com/ideas/context-graphs-one-month-in). Updated: 2026, Oct 27. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^jksz9o]: [atlan.com](https://atlan.com/). [What Is a Context Graph? Definition, Architecture & Implementation Guide](https://atlan.com/know/what-is-a-context-graph.md). Updated: 2026, Nov 25. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^5rt2iz]: 2026, May 06. [ibm.com](https://www.ibm.com/). [What is a Context Graph? | IBM](https://www.ibm.com/think/topics/context-graph). Updated: 2026, Dec 03. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^zv551m]: [about.gitlab.com](https://about.gitlab.com/). [What are context graphs?](https://about.gitlab.com/topics/context-graph/). Updated: 2026, Oct 29. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^rql3g9]: 2026, Mar 14. [puppygraph.com](https://www.puppygraph.com/). [Context Graph: Definition, Architecture, Use Cases](https://www.puppygraph.com/blog/context-graph). Updated: 2026, Dec 02. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^hf30o8]: [ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/). [\[2406.11160\] Context Graph - ar5iv - arXiv](https://ar5iv.labs.arxiv.org/html/2406.11160). Updated: 2026, Oct 25. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^t5onh3]: [joss.theoj.org](https://joss.theoj.org/). [Nexarag: Democratizing Reproducible Knowledge Graph Contexts for LLM Research](https://joss.theoj.org/papers/10.21105/joss.09910.pdf). Updated: 2026, Nov 26. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
