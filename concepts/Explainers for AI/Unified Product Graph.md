---
site_uuid: a12028a5-5ffc-488d-909f-f3a6165198ad
publish: true
title: Unified Product Graph
slug: unified-product-graph
at_semantic_version: 0.0.0.1
date_created: 2026-12-03
date_modified: 2026-12-04
tags:
  - Lossless-Thinking
  - Agentic-Engineering
  - Software-Factories
  - Graph-Engineering
for_clients:
  - Laerdal
  - Lossless
  - Edviro
cf_last_run: 2026-12-04T06:02:40.294Z
cf_last_run_model: Perplexity sonar-pro
---

# Defining and Describing Unified Product Graph

![Unified Product Graph ontology showing typed entities, directed relationships, lifecycle states, and framework views](https://memgraph.com/_next/image?url=%2Fimages%2Fblog%2Funstructured-text-to-entity-graphs-rag-tool%2Fcover.png&w=3840&q=75)

_Unified Product Graph is a shared, typed memory layer that lets people and AI agents reason about an entire product without losing the connections between its parts._

Unified Product Graph (UPG) is an open specification for representing product knowledge as a queryable graph of typed entities and explicit relationships. [^5oho1g] It is intended for product strategy, discovery, validation, design, engineering, growth, business modeling, marketing, operations, and organizational work. [^7y5cfv] The specification stores the graph in a portable `.upg` file and is designed to work across tools, teams, and AI agents. [^5oho1g] [^egrs5l] Its central claim is that frameworks should be views over shared product data rather than isolated copies of it. [^5oho1g]

```mermaid
flowchart LR
    A["Product knowledge"] --> B["Typed entities"]
    B --> C["Directed relationships"]
    C --> D["Portable graph"]
    D --> E["Framework views"]
    D --> F["Human and AI tools"]
    F --> G["Product decisions"]
    G --> D
```

## Uses in Context

- **Product strategy:** UPG models the product as the graph’s root entity and connects it to personas, research, market trends, missions, and metrics. [^fc1cnm]
- **AI-assisted product work:** It acts as “structured memory” so knowledge can persist across sessions, roles, and tools rather than returning to disconnected prose. [^egrs5l]
- **Cross-framework planning:** Opportunity-solution trees, business-model canvases, roadmaps, and similar methods can be treated as projections of the same underlying graph. [^5oho1g]
- **Agent interoperability:** The specification gives agents a shared vocabulary for reading and modifying product knowledge through compatible interfaces. [^hf8pvw] [^7y5cfv]
- **Knowledge management:** A local `.upg` file can hold product knowledge in a portable format controlled by its owner. [^5oho1g]
- **Product lifecycle management:** Entities may be connected through lifecycle phases, states, evidence, decisions, experiments, and outcomes. [^7y5cfv]

# History of Use

## Origins

- UPG appears to have originated as an open specification developed by **The Product Creator**, rather than as an established academic term or a product category created by a large technology incumbent. [^f8xlxy] [^w4y5te]
- Its foundational rationale is that existing product tools and frameworks lack “a shared substrate that describes what a product is.” [^7y5cfv]
- The initial concept combines product-knowledge modeling, typed knowledge graphs, portable files, and AI-agent interoperability into one ontology. [^egrs5l] [^7y5cfv]
- The project presents itself as an open standard, not a proprietary product: “the shared vocabulary for product knowledge, the way Git is for version control.” [^hf8pvw]

## Evolution

- **2026 — Manifesto and structured-memory framing:** UPG was articulated as an “open, typed, curated product graph” intended to let knowledge compound across AI-assisted work. [^egrs5l]
- **2026 — Expansion into a cross-domain ontology:** The specification grew to cover hundreds of entity types across 37 domains, spanning strategy, discovery, design, engineering, growth, operations, and organizational structure. [^7y5cfv] [^47n83r]
- **2026 — Agent and tooling integration:** The project added a CLI, MCP server, SDK, import adapters, Markdown representation, and framework catalog, making the graph usable from AI coding and assistant environments. [^hf8pvw] [^f8xlxy] [^w4y5te]

# Best Real-World Examples

- [Unified Product Graph specification](https://unifiedproductgraph.org/spec) — defines typed entities, directed edges, lifecycle states, migrations, and the portable `.upg` format. [^7y5cfv]
- [UPG GitHub organization](https://github.com/unified-product-graph) — publishes the specification, ontology, tools, CLI, SDK, servers, and import adapters under an open-source model. [^w4y5te]
- [UPG CLI](https://unifiedproductgraph.org/get-started) — initializes product graphs from templates such as SaaS, marketplace, mobile, and open-source projects. [^hf8pvw]
- [UPG MCP server](https://unifiedproductgraph.org/mcp) — lets an AI agent read and write the same graph file through graph operations and traversal queries. [^f8xlxy] [^7y5cfv]
- [UPG framework catalog](https://unifiedproductgraph.org/frameworks) — describes dozens of product frameworks as methods applied to existing graph entities rather than duplicated datasets. [^31nv2z]
- [UPG Product model](https://unifiedproductgraph.org/docs/strategy/product) — demonstrates how the product node connects personas, research, metrics, market trends, and anti-fit constraints. [^fc1cnm]

# Case Studies

The **UPG reference implementation** demonstrates a local-first approach to product knowledge. A user initializes a graph with the CLI, which writes a product file into the working directory; the MCP server then reads and writes that file directly. [^hf8pvw] [^f8xlxy] The workflow turns conversations with an AI assistant into typed entities and relationships, including links between personas, jobs-to-be-done, outcomes, key performance indicators, hypotheses, and experiments. [^5oho1g] [^hf8pvw] What changes is not merely the storage format: product context becomes persistent, inspectable, and reusable across assistant sessions and tools. [^egrs5l] [^f8xlxy] The case shows how UPG treats structured memory as infrastructure for agentic product work rather than as a separate documentation task.

The **UPG framework model** addresses fragmentation between established product methods. Instead of maintaining separate copies of the same information in a roadmap, opportunity-solution tree, business-model canvas, whiteboard, document, and tracker, the specification represents underlying concepts once and projects them through different framework views. [^5oho1g] [^7y5cfv] A product can therefore remain the root of a connected system while its research, personas, opportunities, solutions, hypotheses, experiments, metrics, and decisions retain explicit relationships. [^fc1cnm] [^7y5cfv] This illustrates UPG’s broader design principle: frameworks are interfaces onto shared product knowledge, not competing databases.

The **open-source repository and specification ecosystem** shows how the concept is positioned against proprietary platform silos. The project publishes the ontology, file format, tools, MCP integrations, Markdown renderer, and import adapters as reusable components. [^w4y5te] Its documentation describes 324 types across 37 domains, while the framework catalog lists 53 frameworks that operate on the graph. [^7y5cfv] [^31nv2z] The result is an attempt to make product knowledge portable between tools and agents, with the project functioning as an open standard and reference implementation rather than a closed suite. [^hf8pvw] [^w4y5te]


***

# Sources

[^5oho1g]: [unifiedproductgraph.org](https://unifiedproductgraph.org/). [Unified Product Graph: Open specification for product knowledge](https://unifiedproductgraph.org/). Updated: 2026, Oct 18. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^hf8pvw]: [unifiedproductgraph.org](https://unifiedproductgraph.org/). [Get Started | UPG](https://unifiedproductgraph.org/get-started). Updated: 2026, Oct 18. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^egrs5l]: 2026, May 13. [unifiedproductgraph.org](https://unifiedproductgraph.org/). [Structured Memory for AI-Native Product Work | UPG Blog](https://unifiedproductgraph.org/blog/unified-product-graph-manifesto). Updated: 2026, Aug 01. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^fc1cnm]: [unifiedproductgraph.org](https://unifiedproductgraph.org/). [Product](https://unifiedproductgraph.org/docs/strategy/product). Updated: 2026, Oct 13. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^f8xlxy]: [unifiedproductgraph.org](https://unifiedproductgraph.org/). [Set up UPG - Unified Product Graph](https://unifiedproductgraph.org/mcp). Updated: 2026, Oct 18. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^7y5cfv]: 2026, Jun 18. [unifiedproductgraph.org](https://unifiedproductgraph.org/). [UPG Specification: UPG Core v0.42.1 | UPG](https://unifiedproductgraph.org/spec). Updated: 2026, Dec 03. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^47n83r]: [linkedin.com](https://www.linkedin.com/). [Unified Product Graph | technology, information and internet](https://www.linkedin.com/company/unified-product-graph). Updated: 2026, Nov 24. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[8]: [unifiedproductgraph.org](https://unifiedproductgraph.org/). [Blog | Unified Product Graph | UPG](https://unifiedproductgraph.org/blog). Updated: 2026, Oct 07. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^w4y5te]: 2026, Oct 17. [github.com](https://github.com/). [Unified Product Graph](https://github.com/unified-product-graph). Updated: 2026, Oct 18. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^31nv2z]: [unifiedproductgraph.org](https://unifiedproductgraph.org/). [Product Frameworks | Unified Product Graph | UPG](https://unifiedproductgraph.org/frameworks). Updated: 2026, Oct 17. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
