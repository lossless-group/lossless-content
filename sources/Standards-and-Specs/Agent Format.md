---
url: "https://agentformat.org/"
date_created: 2026-11-22
date_modified: 2026-11-27
og_title: "The Open Standard for AI Agent Definitions | Agent Format"
og_description: "Agent Format is a declarative, runtime-agnostic YAML standard for defining AI agent systems. Define once, run on any compliant runtime."
og_image: "https://agentformat.org/img/og-image.png"
og_favicon: "https://agentformat.org/img/favicon.ico"
og_last_fetch: "2026-11-27T00:23:36.052Z"
tags: [Agentic-AI, Open-Specifications, Open-Standards]
cf_last_run: "2026-11-27T00:27:37.534Z"
cf_last_run_model: "Perplexity sonar-deep-research"
site_uuid: cee4590a-b648-4b7a-8593-34917bd6204d
publish: true
title: "Agent Format"
slug: agent-format
at_semantic_version: 0.0.0.1
---

[[concepts/Open Standards|Open Standards]]
[[concepts/Open Specifications|Open Specifications]]

# Snapshot

_Agent Format is Snap’s attempt to make an AI agent a portable, auditable configuration artifact rather than framework-bound code; strategically, it is a serious definition-layer proposal whose governance and public implementation ecosystem remain much less mature than its “open standard v1.0” branding implies._ [^g5tnj9] [^xb0365]

**Created by** Snap Inc. engineering teams; related Auton/AgenticFormat work names Sheng Cao, Zhao Chang, Chang Li, Hannan Li, Liyao Fu, and Ji Tang (2026) · **Maintained by** Snap Inc. and the agentformat.org maintainers · **Type:** vendor-led-open [^s05mc3] [^ktg7qw] [^cb33di]

> “The spec’s CLI and SDKs were not public when this was written.” — Cory Trimm, October 2026. [^i5upco]

Agent Format is a declarative, runtime-agnostic YAML data format for describing an agent’s identity, interface, memory needs, tools and sub-agents, execution policy, budgets, approvals, and governance constraints in one `.agf.yaml` file. [^n2knh8] [^49mfl9] Its strategic bet is that agent definitions can become a shared control-plane artifact consumed by multiple runtimes, while MCP supplies tools and A2A supplies inter-agent communication. [^g0qyp3] It is worth profiling now because the specification has reached v1.0 and is used internally at Snap, but the advertised public SDKs, CLI, and framework adapters were still marked “available soon” in the latest documentation found. [^8t68qr] [^xb0365] [^2ufry1]

# The Question this Spec Answers

Before Agent Format, Snap says three internal engineering teams independently built similar agents using LangChain, Google ADK, and custom Python, repeatedly implementing tool wiring, retries, token-budget accounting, and output parsing. [^bed4c2] More broadly, each framework embeds an agent’s definition inside its own APIs and execution model, so changing language or runtime can require a rewrite and governance teams must inspect framework-specific code. [^g5tnj9] [^6ndfwb] Agent Format asks: **Can the stable description of an agent—what it is allowed to do and what it requires—be separated from the runtime-specific machinery that executes it?** [^9zvl7g] Its answer is a machine-readable YAML/JSON contract that can be validated, reviewed in version control, statically analyzed, and translated through adapters into native framework objects. [^3rr5hx] [^2ufry1]

If that contract becomes genuinely portable, platform teams could move an agent between Python and Java runtimes, substitute a model or tool implementation, expose remote agents through A2A, or replace an MCP server without rewriting the agent’s cognitive blueprint. [^2ei46z] Security and compliance teams could review structured declarations of budgets, approval gates, data classifications, and required policies instead of reverse-engineering application code. [^u05mv8] [^im4sdz] The unresolved coordination problem is that those benefits materialize only when independent runtimes implement equivalent execution and enforcement semantics; the specification itself admits that a non-conforming or compromised runtime can ignore its governance policies. [^a2h51f]

# Identity & Status

- **Full name:** Agent Format; the specification and schema also use the compound form “AgentFormat,” while the canonical filename suffix is `.agf.yaml`. [^j7kn19] [^n2knh8]
- **Common abbreviation:** AGF is implicit in the filename, CLI name, and `agf.*` execution-policy namespace, although the project generally writes out “Agent Format.” [^8rbxr7] [^md7bau]
- **Type:** Declarative agent-definition data format and behavior vocabulary, expressed primarily as YAML and validated through JSON Schema Draft 2020-12. [^j7kn19] [^ty32pl]
- **Authority type:** **Vendor-led-open.** Snap developed and deployed the format, owns the initial copyright, and published the schema under an open license; no external foundation, formally constituted multi-vendor body, named independent committee, or legal transfer of stewardship is documented. [^grmfn6] [^h15kno] The website promises a “vendor-neutral Standard Committee,” open membership, lazy consensus, and supermajority approval for breaking changes, but the available governance pages identify that committee only as “the agentformat.org maintainers” and publish no named roster. [^hy7qt3] [^cb33di]
- **Created by:** The canonical launch article attributes the work to Snap teams but does not name individual authors. [^2czh2q] The closely related February 2026 Auton paper names Snap-affiliated authors Sheng Cao, Zhao Chang, Chang Li, Hannan Li, Liyao Fu, and Ji Tang and describes an “AgenticFormat Standard” with substantially the same definition/runtime separation, although the paper does not explicitly equate AgenticFormat with the agentformat.org specification. [^u504s3]
- **Created year:** **2026.** The public GitHub repository dates to March 6, the Snap engineering announcement appeared March 11–12, and the canonical schema was published by March 13. [^ktg7qw] [^gsre7i] [^j7kn19]
- **Original publisher:** **Snap Inc.**, through Snap Engineering and the `agent-format` GitHub organization. [^2czh2q] [^moe8ex]
- **Maintained by:** **Snap Inc. and the agentformat.org maintainers.** Copyright is held by “Snap Inc. and The Agent Format Authors,” while the documentation assigns schema evolution and reference tooling to a Standard Committee represented only as the site maintainers. [^ktg7qw] [^cb33di]
- **Current version:** **1.0.0**, listed as “Current” in the schema registry and presented as “Open Standard v1.0” on the project homepage. [^8t68qr] [^3mznvg]
- **Lifecycle stage:** Published v1.0 schema with an internal production deployment, but an **early ecosystem/build-out stage**: the schema and browser playground are public, while the CLI, four language SDKs, and framework adapters remain described as forthcoming. [^xb0365] [^tnhon2] [^2ufry1]
- **License:** Code—including the JSON Schema, parsers, adapters, and tools—is Apache License 2.0; documentation is CC BY 4.0. [^q5m609] [^6u9sk8] Apache 2.0 includes its standard contributor patent license, but no separate Agent Format-specific patent policy was found. [^zb8la6]
- **Canonical URL:** [https://agentformat.org/](https://agentformat.org/). [^6u9sk8]
- **Canonical schema:** [https://agentformat.org/schema/1.0/agentformat-schema.json](https://agentformat.org/schema/1.0/agentformat-schema.json). [^xpiw89]
- **Public repository:** [agent-format/agent-format-schema](https://github.com/agent-format/agent-format-schema). [^kmrm87]

# Why It Matters

## What it unlocks

- **Definition/runtime separation.** Agent Format’s governing rule is that `.agf.yaml` declares **what** an agent needs while the runtime supplies **how** those needs are fulfilled, potentially preserving the definition across model, language, and infrastructure changes. [^9zvl7g]
- **Reviewable agent governance.** Budgets, call limits, approval conditions, delegation depth, and required governance policies become structured data that can be reviewed, diffed, and checked before execution. [^u05mv8] [^im4sdz]
- **Two-layer control.** An agent owner can declare local constraints while an organization applies an external governance overlay; composition is “tighten only,” so the effective policy should select the stricter constraint and union approval requirements. [^u05mv8] [^im4sdz]
- **Multi-agent composition.** The format can reference local agents, A2A remote agents, local tools, and MCP servers from a common `action_space`, giving platform teams one place to declare delegation and tool permissions. [^lthj58] [^g0qyp3]
- **A shared orchestration vocabulary.** Standard policy identifiers cover ReAct, sequential pipelines, parallel fan-out, loops, batching, and conditional routing, while `x-<vendor>.*` allows runtime-specific extensions. [^rurf1x]
- **Static analysis and procurement leverage.** A structured definition makes questions such as whether an agent with financial write access can use public-internet tools susceptible to pre-deployment analysis rather than runtime observation alone. [^3rr5hx]

## What impact it has had—or has not yet had

- **Snap has adopted it internally.** Snap reports using adapters with existing LangChain and Google ADK deployments and running `.agf.yaml` natively in its internal Auton SDK and Agentic Console stack. [^bed4c2]
- **Snap built internal adapters for Google ADK, LangChain, and PydanticAI.** These adapters feed a common observability console, but Snap explicitly says the Auton SDK and Agentic Console are internal rather than public products. [^bed4c2]
- **An independent governance demonstration exists.** Cory Trimm’s caseworker demo validates an Agent Format file against the official schema and uses selected fields to drive approvals, run limits, required-policy checks, and a deterministic external gate. [^i5upco]
- **The public implementation ecosystem remains embryonic.** The official documentation still labels the CLI, Go/Python/Java/TypeScript SDKs, and framework adapters as “publicly available soon,” leaving the JSON Schema and playground as the main public reference artifacts. [^xb0365] [^tnhon2] [^2ufry1]
- **No project can yet be shown to have “died because of” Agent Format.** The format is under twelve months old, has a small repository footprint—22 stars, two forks, and five commits in the indexed snapshot—and has not displaced the larger Microsoft AgentSchema, WSO2 AFM, or Linux Foundation OASF efforts. [^cem6oq] [^050kcz] [^84vwq7] [^15druk]
- **The visible market effect is competitive positioning rather than consolidation.** Agent Format emphasizes runtime-independent governance, while Microsoft AgentSchema emphasizes executable agent wiring, WSO2 AFM emphasizes natural-language-first authoring, and OASF emphasizes discovery vocabulary and catalog records. [^i5upco] [^1ggo0s] [^geheo0]

# Position in the Ecosystem Stack

## What it depends on

- **YAML:** `.agf.yaml` is the preferred human-authored representation, although the JSON Schema allows equivalent JSON or generated database records. [^ty32pl]
- **JSON Schema Draft 2020-12:** The canonical schema declares Draft 2020-12 and validates structure, required fields, and policy-dependent configuration. [^j7kn19] [^xpiw89]
- **Semantic Versioning:** Every definition carries a semver-shaped `schema_version`; patch releases alter documentation, minor schemas are intended as backward-compatible supersets, and major releases may break compatibility. [^8t68qr]
- **MCP:** Agent Format references MCP servers in `action_space`; MCP supplies discovery, invocation, and streaming while Agent Format constrains which servers and tools may be used. [^g0qyp3]
- **A2A:** Remote-agent entries rely on A2A for discovery, skill invocation, and delegation, while Agent Format declares the allowed remote agents and skills. [^g0qyp3]
- **POMDP terminology:** Snap says it began with the partially observable Markov decision process model—observations, action space, policy, and reward/cost—and extended it with identity, versioning, governance, and approvals. [^2czh2q]

## What depends on it

The verifiable downstream layer is currently small:

- [Snap Auton SDK](https://eng.snap.com/agent-format) — Snap’s internal native runtime for Agent Format definitions. [^bed4c2]
- [Snap Agentic Console](https://eng.snap.com/agent-format) — Internal visualization and debugging environment that loads `.agf.yaml` and observes compatible runtimes through a WebSocket interface. [^bed4c2]
- [Snap’s LangChain adapter](https://eng.snap.com/agent-format) — Internal bridge from Agent Format into LangChain. [^2t5bfe]
- [Snap’s Google ADK adapter](https://eng.snap.com/agent-format) — Internal bridge into Google’s Agent Development Kit. [^2t5bfe]
- [Snap’s PydanticAI adapter](https://eng.snap.com/agent-format) — Internal bridge used with the common Agentic Console. [^2t5bfe]
- [Caseworker Agent Governance Demo](https://github.com/ctrimm/caseworker-agent-governance-demo) — Independent partial consumer of the schema and selected governance fields. [^i5upco]
- [Agent Format Playground](https://agentformat.org/playground) — Browser validator for definitions against the public schema. [^kmrm87]

The documentation also presents planned adapters for Python LangChain, Python Google ADK, Python PydanticAI, and Go Google ADK, but it explicitly labels those APIs as previews rather than released implementations. [^2ufry1]

## Companion specs

Agent Format deliberately positions MCP and A2A as complementary protocols rather than competitors: Agent Format defines the agent, MCP connects it to tools, and A2A connects it to remote agents. [^g0qyp3] JSON Schema is its validation substrate, while Semantic Versioning governs schema selection and compatibility. [^j7kn19] [^8t68qr] The “governance policy registry” is an architectural companion, but no separately governed public registry protocol was identified; the runtime resolves opaque policy references using organization-specific infrastructure. [^u05mv8]

**Strategic positioning:** Agent Format is trying to colonize the **agent-definition and governance manifest layer** between authoring tools and execution runtimes; whoever controls that layer can influence how agents are packaged, audited, approved, and migrated without having to own the model, tool protocol, or runtime. [^g0qyp3]

# Lineage

## Predecessors

- **Framework-native Python definitions—LangChain, AutoGen, Google ADK, and PydanticAI:** These made agent construction practical but tied identity, prompts, tools, and control flow to framework APIs; Agent Format inherits their core concepts while externalizing them into data. [^2s6c88] [^6ndfwb]
- **Graph-based agent definitions:** Graphs made branching, merging, and cycles explicit, but Snap argues they emphasize execution flow over the agent itself and become difficult to understand without visualization. [^5dh2au]
- **Kubernetes manifests and Infrastructure-as-Code:** These are architectural rather than domain predecessors; Agent Format directly borrows the desired-state separation between declarative manifest and reconciling runtime. [^6u9sk8] [^2ei46z]
- **The Auton paper’s AgenticFormat:** The February 2026 paper describes a closely related language-agnostic “Cognitive Blueprint” consumed by `agentic-py` and `agentic-java`, but neither the paper nor the public spec documents a formal rename or compatibility transition to agentformat.org. [^u504s3]

## Parallel efforts

- **Microsoft AgentSchema:** A Microsoft-led YAML specification with official Python and Go runtime libraries and direct integration into Microsoft Agent Framework and Foundry; its distinguishing bet is rich executable wiring—models, connections, tools, templates, and deployment resources. [^2fr9vi] [^ft940k] [^dvm4t3]
- **Agent-Flavored Markdown:** WSO2’s Markdown-first format combines YAML front matter with natural-language instructions, prioritizing no-code readability and portability for technical and non-technical authors. [^k5q9ex] [^ib8pzn]
- **Open Agentic Schema Framework:** AGNTCY’s Linux Foundation-governed vocabulary describes agent resources, skills, domains, locators, MCP dependencies, A2A cards, observability, and evaluation; it has backing from Cisco, Dell, Google Cloud, Oracle, and Red Hat. [^geheo0] [^15druk]
- **Autonomous Agent Interchange Format:** An individual IETF Internet-Draft defines a portable agent record covering identity, capabilities, and constraints but deliberately excludes the execution loop, making it narrower than Agent Format’s standardized policy vocabulary. [^ygf9ib] [^q5d8iy]
- **Open Agent Spec:** Prime Vector’s specification combines a formal YAML contract, JSON Schema, CLI, direct runtime, Python scaffold generation, and a runtime-neutral adapter conformance protocol. [^k1djio]
- **OpenAgent Specification:** Another community effort uses `agent.yaml` for persona, skills, model requirements, runtime requirements, collaboration, and marketplace metadata. [^bt5oua]

## Likely successors

No clear successor to Agent Format is visible because the field has not yet selected a winner. The more plausible outcome is convergence or translation among Agent Format, Microsoft AgentSchema, OASF, AFM, and AAIF rather than a simple linear replacement. OASF has the strongest neutral-governance coalition, while AgentSchema currently has the clearest public runtime distribution path; either could absorb parts of Agent Format’s governance vocabulary if the latter fails to release its SDKs and adapters. [^15druk] [^ft940k] [^xb0365]

# Governance & Stewardship

## Editors, maintainers, and sponsoring partners

The public Agent Format specification does **not** publish a cover-page editor list, named chair, committee roster, or corporate-member list. [^cb33di] Its copyright names Snap Inc. and “The Agent Format Authors,” defined in the NOTICE as individuals and organizations whose contributions are accepted into the project, with initial copyright held by Snap. [^grmfn6]

The closest public list of named originating humans is the related Auton paper’s author team: [Sheng Cao](https://arxiv.org/html/2602.23720), Zhao Chang, Chang Li, Hannan Li, Liyao Fu, and Ji Tang, all using `snapchat.com` addresses. [^u504s3] Because the paper does not mention agentformat.org or explicitly identify these six as editors of the published v1.0 schema, they should be recorded as **related originating researchers**, not represented as a formally appointed Agent Format committee. [^u504s3]

## Where decisions get made

The project directs participation to the [`agent-format` GitHub organization](https://github.com/agent-format), its schema repository, GitHub Issues, and GitHub Discussions. [^2yzrmw] [^wd65eb] The indexed schema repository had only one open issue—“Python SDK,” opened by DiptenduIDEAS on October 14, 2026—so the public decision record is currently too thin to demonstrate the advertised committee process. [^57tymf]

The homepage says minor changes use lazy consensus and breaking changes require a supermajority, but no public charter located in this research defines voters, quorum, committee admission, conflict resolution, trademark control, or appeal rights. [^hy7qt3] Consequently, “open governance” should be treated as a stated target rather than a fully evidenced institutional structure.

## Pace

The schema repository appeared in early March 2026, the engineering announcement followed that month, and the documentation received substantial updates through October 2026. [^ktg7qw] [^gsre7i] [^3unw83] The canonical registry still lists only v1.0.0, so there is not enough release history to infer a normal major- or minor-version cadence. [^8t68qr]

## Versioning policy

Agent Format uses semantic versions in each definition’s required `schema_version` field. [^jj8sie] Patch releases share the same schema path and are documentation-only; minor versions receive a new path and are intended to be backward-compatible supersets; major versions may introduce breaking changes and should ship with migration guidance. [^jj8sie]

## Stewardship transition

No stewardship transition has occurred. Snap created and initially copyrighted the project, Snap still operates the launch channel and public site, and the “Standard Committee” has not been shown to be legally or operationally independent of Snap. [^grmfn6] [^cb33di] The project says it is designed for “foundation-grade governance” modeled on OpenAPI and CNCF, but no handoff to a foundation has been announced. [^6u9sk8]

## Political fault lines

The first fault line is **neutrality versus control**: Agent Format presents itself as vendor-neutral while its public assets remain Snap-originated, its committee is unnamed, and no independent foundation or multi-vendor roster is visible. [^ktg7qw] [^cb33di] The second is **portable semantics versus adapter translation**: the specification demands equivalent semantic behavior for standard execution policies, yet the public adapters and SDKs needed to test that claim are still forthcoming. [^quv3ib] [^2ufry1] The third is **manifest governance versus runtime trust**: policy declarations are portable data, but actual enforcement remains dependent on a conforming and uncompromised runtime. [^a2h51f]

# Adoption — by Tier

The requested three-tier market map does not yet exist at the scale implied by a mature standard. The defensible inventory below separates actual deployments and code from planned APIs; counting LangChain, Google ADK, or PydanticAI themselves as Agent Format adopters would be inaccurate because the evidence shows Snap-built adapters, not upstream adoption by those projects. [^2t5bfe] [^2ufry1]

## Incumbents

- [Snap Auton SDK](https://eng.snap.com/agent-format) — Snap’s internal native Agent Format runtime and the closest thing to a canonical execution implementation. [^bed4c2]
- [Snap Agentic Console](https://eng.snap.com/agent-format) — Internal debugging and observability console that loads Agent Format definitions and supports streaming, execution graphs, and human approval. [^bed4c2]
- [Snap LangChain Adapter](https://eng.snap.com/agent-format) — Internal adapter allowing existing Snap LangChain agents to consume standardized definitions and governance. [^2t5bfe]
- [Snap Google ADK Adapter](https://eng.snap.com/agent-format) — Internal adapter for Snap teams using Google ADK. [^2t5bfe]
- [Snap PydanticAI Adapter](https://eng.snap.com/agent-format) — Internal adapter connecting PydanticAI agents to Snap’s common console and definition layer. [^2t5bfe]

#### [Snap Auton SDK](https://eng.snap.com/agent-format)

**Steward:** Snap Inc.; it is the originating company’s internal production runtime and recognizes `.agf.yaml` natively rather than through an adapter. [^bed4c2]

**Coverage of the spec:** Snap says the SDK handles MCP tool wiring, model-provider connections, execution loops, budget enforcement, guardrails, circuit breaking, retries, and tracing. [^5dh2au]

**Adoption signal:** Snap reports internal use, but publishes neither an agent count nor an independent customer list; the SDK itself is not public. [^5dh2au]

**Why it matters:** Auton defines the implementation semantics from which the public format emerged, making it the practical reference runtime even though outsiders cannot inspect or conformance-test it. [^bed4c2]

#### [Snap Agentic Console](https://eng.snap.com/agent-format)

**Steward:** Snap Inc.; it is a companion internal product rather than a separately governed implementation. [^bed4c2]

**Coverage of the spec:** It loads `.agf.yaml`, streams execution, displays the agent’s DAG, exposes a chat interface, and supports human-in-the-loop approvals through a unified WebSocket protocol. [^5dh2au]

**Adoption signal:** Snap says internal LangChain, Google ADK, and PydanticAI adapters can connect to the console, but provides no external deployment metrics. [^5dh2au]

**Why it matters:** It demonstrates the spec’s strongest enterprise thesis: one definition and observability surface across multiple execution frameworks. [^bed4c2]

#### [Snap Framework Adapters](https://eng.snap.com/agent-format)

**Steward:** Snap Inc.; these are internal bridges for teams that do not want to migrate away from existing frameworks. [^bed4c2]

**Coverage of the spec:** The adapters parse `.agf.yaml` and map it into native framework representations, while runtime-specific tool implementations and credentials remain outside the definition. [^2s6c88] [^9zvl7g]

**Adoption signal:** Snap explicitly names internal adapters for LangChain, Google ADK, and PydanticAI. [^2t5bfe]

**Why it matters:** Adapters are the core political compromise of Agent Format: the standard need not defeat existing frameworks if it can become the common manifest they import. [^2ufry1]

## Challengers

Only one independent implementation-like project was verifiable.

- [Caseworker Agent Governance Demo](https://github.com/ctrimm/caseworker-agent-governance-demo) — Cory Trimm’s partial, non-conformant consumer that validates a real `.agf.yaml` and enforces selected constraints through an external deterministic gate. [^i5upco]

#### [Caseworker Agent Governance Demo](https://github.com/ctrimm/caseworker-agent-governance-demo)

**Steward:** The GitHub user `ctrimm`, identified by the accompanying article as Cory Trimm; this is an independent early adopter rather than an authoring participant. [^wp04qb]

**Coverage of the spec:** The demo reads identity, tools, limits, approvals, and required policy references, but explicitly says it is not a conformant runtime, consumes only a handful of fields, and does not enforce `max_token_usage`. [^i5upco]

**Adoption signal:** It is a runnable Python 3.10+ demonstration with validation and unit tests, but uses no network, API key, or real LLM and has only four commits in the indexed repository snapshot. [^i5upco]

**Why it matters:** It is the clearest public evidence that an external developer found Agent Format’s governance fields useful enough to select over Microsoft’s declarative YAML for a concrete control-layer demonstration. [^i5upco]

No additional production-grade independent runtimes were verifiable. The official project’s own public repository contains the schema rather than a runtime, and the advertised language SDKs remain forthcoming. [^9n7fjb] [^xb0365]

## Innovators

- [Agent Format Playground](https://agentformat.org/playground) — Browser-based schema validator and authoring aid; it validates but does not execute agents. [^kmrm87] [^gx6926]
- [Agent Format JSON Schema](https://agentformat.org/schema/1.0/agentformat-schema.json) — Canonical machine-readable artifact used by editors, CI tools, and the independent caseworker demo. [^xpiw89] [^i5upco]
- [AgenticFormat `agentic-py`](https://arxiv.org/html/2602.23720) — A Python runtime claimed by the related Auton paper, but no repository or formal compatibility statement with Agent Format v1.0 is supplied. [^u504s3]
- [AgenticFormat `agentic-java`](https://arxiv.org/html/2602.23720) — A Java implementation claimed to consume the same AgenticFormat blueprints as `agentic-py`, likewise without a public repository or documented v1.0 conformance. [^u504s3]

#### [Agent Format Playground](https://agentformat.org/playground)

**Steward:** The agentformat.org maintainers under the Snap-originated project. [^cb33di]

**Coverage of the spec:** It validates examples against the canonical JSON Schema but does not supply runtime execution or governance enforcement. [^gx6926]

**Adoption signal:** The official documentation repeatedly directs users to the playground while the CLI and SDKs remain unavailable. [^8rbxr7] [^26dmd9]

**Why it matters:** Until public parsers and runtimes ship, the playground is the project’s primary accessible developer experience and the easiest test of whether a definition is structurally valid. [^gx6926]

#### [AgenticFormat `agentic-py`](https://arxiv.org/html/2602.23720)

**Steward:** The Snap-affiliated Auton research team of Sheng Cao, Zhao Chang, Chang Li, Hannan Li, Liyao Fu, and Ji Tang. [^u504s3]

**Coverage of the spec:** The paper says it reads declarative blueprints containing interfaces, tool bindings, memory configuration, contracts, and constraints, but does not provide a public conformance mapping to Agent Format v1.0. [^u504s3]

**Adoption signal:** The paper states that `agentic-py` exists, but supplies no repository, release version, installation instructions, customer list, or deployment metrics. [^u504s3]

**Why it matters:** It is evidence that the underlying blueprint idea was conceived as a cross-language runtime contract, but the undocumented relationship to the public schema is itself a governance and lineage risk. [^u504s3]

#### [AgenticFormat `agentic-java`](https://arxiv.org/html/2602.23720)

**Steward:** The same Snap-affiliated Auton research team. [^u504s3]

**Coverage of the spec:** It is described as consuming the same AgenticFormat blueprints as the Python SDK and targeting lower-latency Java services. [^2ei46z]

**Adoption signal:** No public code, conformance results, or production metrics are given. [^u504s3]

**Why it matters:** A functioning Java consumer would be the most persuasive proof of the cross-language-portability thesis, which is why the absence of inspectable code is strategically material. [^2ei46z]

## Notable Holdouts

No organization was found publicly announcing that it had evaluated and rejected Agent Format. The more informative holdouts are **implicit competitors**: Microsoft continues to implement AgentSchema directly in Agent Framework and Foundry rather than adopting `.agf.yaml`; its public runtime libraries and product integration give it a vertically distributed alternative. [^n9j3ih] [^dvm4t3] WSO2 is advancing Agent-Flavored Markdown rather than Agent Format, betting that the agent’s natural-language instructions should remain the primary document with YAML only as front matter. [^1ggo0s] AGNTCY and its Linux Foundation partners use OASF for discovery records and agent-resource vocabulary, backed by Cisco, Dell, Google Cloud, Oracle, and Red Hat. [^15druk] These projects have not framed themselves as formal Agent Format rejections, but their incompatible artifacts and separate governance coalitions are the practical resistance landscape.

# Critique & Open Disputes

**Cory Trimm** ([independent author and developer](https://corytrimm.com/posts/agentic-guardrails/)) — “Agent Format can express useful governance controls, but its CLI and SDKs were not yet public, and the available demo could only be a partial, non-conformant consumer.” [^i5upco] [^wp04qb]

**Mintive** ([AI-agent portability analysis](https://www.mintive.com/blog/ai-agent-portability)) — “Agent Format supports rich execution and governance declarations, but governance enforcement and audit behavior still depend on the runtime implementing the specification.” [^li6f9z]

**dsdfsnpl** ([Hacker News](https://news.ycombinator.com/item?id=47381942)) — “A common declarative format could improve portability, but whether such a specification can actually take hold across competing runtimes remains open.” [^c243hh]

**Microsoft AgentSchema ecosystem** ([AgentSchema](https://microsoft.github.io/AgentSchema/)) — Its shipped alternative implicitly disputes Agent Format’s scope by treating model connections, tools, templates, protocols, and deployment resources as part of the portable agent artifact; Cory Trimm’s comparison says Microsoft is stronger at wiring while Agent Format is stronger at constraints. [^vc6q3a] [^i5upco]

The editors acknowledge the most serious security limitation: a compromised or non-conforming runtime can ignore policy overlays, weaken constraints, or skip approvals, so a valid manifest is not itself an enforcement boundary. [^a2h51f] They also exclude credentials, endpoints, network routing, retry mechanics, and infrastructure deployment from the manifest because those are runtime details, limiting how completely an agent can be reconstructed from `.agf.yaml` alone. [^9zvl7g]

No public committee vote, withdrawn proposal, or threatened fork was found. The observable dispute is therefore architectural and competitive rather than procedural: Agent Format prioritizes auditable constraints and abstract execution policies, while AgentSchema prioritizes concrete wiring, AFM prioritizes human-readable instructions, and OASF prioritizes discovery and ecosystem metadata. [^i5upco] [^1ggo0s] [^geheo0]

# Frontier & Open Questions

- **Will Snap publish the promised CLI and Go, Python, Java, and TypeScript SDKs?** The public documentation still marks all of them as forthcoming, making the Snap maintainers the immediate bottleneck. [^xb0365] [^tnhon2]
- **Can two independent runtimes produce equivalent behavior for `agf.react`, `agf.parallel`, or `agf.conditional`?** The Standard Committee claims semantic equivalence, but no public cross-runtime conformance results were located. [^quv3ib]
- **Will the “Standard Committee” receive a named roster, charter, and independent legal home?** Snap says the project is moving toward OpenAPI/CNCF-style governance, but Snap and the anonymous agentformat.org maintainers still control the visible project surfaces. [^6u9sk8] [^cb33di]
- **How will runtime trust be attested?** The security documentation recognizes that a runtime can bypass governance, leaving conformance tests, signed runtime claims, independent certification, or external policy enforcement as unresolved mechanisms. [^a2h51f]
- **Will `x-<vendor>.*` policies preserve innovation or fragment portability?** Vendors can add custom policies without committee approval, but every widely used extension can reduce the set of runtimes able to execute a definition consistently. [^rurf1x]
- **Will Agent Format converge with AgentSchema, AFM, OASF, or AAIF?** Microsoft controls a major runtime distribution channel, WSO2 has a competing authoring model, OASF has neutral-foundation backing, and AAIF is pursuing the IETF publication path. [^dvm4t3] [^84vwq7] [^15druk] [^ygf9ib]

# Media, Voices, and Coverage

## Editor & Maintainer Voices

- **[Snap Engineering — “A Declarative Standard for AI Agents”](https://eng.snap.com/agent-format)** — The canonical origin story, design rationale, internal adoption account, and explanation of how Auton, adapters, MCP, A2A, and governance fit together. [^2czh2q]
- **[Sheng Cao, Zhao Chang, Chang Li, Hannan Li, Liyao Fu, and Ji Tang — “The Auton Agentic AI Framework”](https://arxiv.org/html/2602.23720)** — The research articulation of the cognitive-blueprint/runtime split and the claimed Python/Java execution architecture. [^s05mc3]
- **[Agent Format documentation](https://agentformat.org/docs/introduction/)** — The maintained flagship specification and clearest source for current schema concepts. [^3unw83]
- **[Agent Format GitHub organization](https://github.com/agent-format)** — Public repository, issue, and future contribution surface. [^moe8ex]

## Implementer Coverage

- **[Cory Trimm — “Your Guardrails Can’t Live Inside the Agent”](https://corytrimm.com/posts/agentic-guardrails/)** — The strongest independent implementation-oriented treatment, including a practical Agent Format versus Microsoft AgentSchema comparison. [^wp04qb]
- **[Caseworker Agent Governance Demo](https://github.com/ctrimm/caseworker-agent-governance-demo)** — Runnable evidence showing what can be enforced from selected Agent Format governance fields and what remains outside the demo. [^i5upco]
- **[Mintive — “AI Agent Portability”](https://www.mintive.com/blog/ai-agent-portability)** — Ecosystem-level discussion that highlights the dependency of governance and audit behavior on runtime implementation. [^li6f9z]

## Critic and Community Coverage

- **[Hacker News launch discussion](https://news.ycombinator.com/item?id=47381942)** — Very small but revealing discussion: commenters recognize the portability problem while questioning whether a common format can achieve adoption. [^c243hh]
- **[Data Engineering Weekly #261](https://www.dataengineeringweekly.com/p/data-engineering-weekly-261)** — Early specialist newsletter coverage framing the project as Snap’s answer to incompatible team-level frameworks. [^5dcfug]

## Conferences & Working Group Forums

- **[GitHub Issues](https://github.com/agent-format/agent-format-schema/issues)** — The public issue tracker; only one open “Python SDK” issue was visible in the indexed snapshot. [^57tymf]
- **[GitHub Discussions via the Snap announcement](https://eng.snap.com/agent-format)** — The launch post’s designated venue for broader community participation, although no robust public working-group archive or meeting series was found. [^wd65eb]

# Adjacent Specs and Standards

- Model Context Protocol — Agent Format’s companion tool-discovery and invocation layer. [^g0qyp3]
- Agent2Agent Protocol — Companion layer for remote-agent discovery, skill invocation, and delegation. [^g0qyp3]
- JSON Schema Draft 2020-12 — Validation foundation for `.agf.yaml` structure and conditional policy configuration. [^j7kn19]
- Microsoft AgentSchema — The strongest vertically distributed competing YAML definition format. [^dvm4t3]
- Open Agentic Schema Framework — Linux Foundation-backed vocabulary for agent discovery, skills, dependencies, and ecosystem records. [^geheo0] [^15druk]
- Agent-Flavored Markdown — WSO2’s natural-language-first portable-agent format. [^yk9ov2]
- Autonomous Agent Interchange Format — Individual IETF draft for portable identity, capability, and constraint records without a standardized execution loop. [^q5d8iy]
- Open Agent Spec — Community specification pairing YAML contracts with a CLI, runtime, schema, and adapter-conformance protocol. [^k1djio]


***

# Sources

[^6u9sk8]: [agentformat.org](https://agentformat.org/). [The Open Standard for AI Agent Definitions | Agent Format](https://agentformat.org/). Updated: 2026, Oct 02. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[2]: [agentformat.org](https://agentformat.org/). [What is Agent Format? | Agent Format](https://agentformat.org/docs/introduction/). Updated: 2026, Oct 08. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[^kmrm87]: 2026, Mar 06. [github.com](https://github.com/). [Agent Format - GitHub](https://github.com/agent-format/agent-format-schema). Updated: 2026, Oct 14. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[^5dh2au]: 2026, Jan 29. [eng.snap.com](https://eng.snap.com/). [A Declarative Standard for AI Agents](https://eng.snap.com/agent-format?lang=en-US). Updated: 2026, Apr 29. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[5]: [openagentspec.dev](https://www.openagentspec.dev/). [Open Agent Spec — Declarative standard for AI agents](https://www.openagentspec.dev/). Updated: 2026, Oct 03. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[6]: [agentformat.org](https://agentformat.org/). [Schema Overview - Agent Format](https://agentformat.org/docs/concepts/schema-overview/). Updated: 2026, Jul 25. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[7]: 2026, Mar 11. [github.com](https://github.com/). [Agent Format](https://github.com/agent-format). Updated: 2026, Oct 24. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[8]: 2026, Aug 16. [datatracker.ietf.org](https://datatracker.ietf.org/). [FAFA: A Declarative Agent Capability Format](https://datatracker.ietf.org/doc/html/draft-wolfe-faf-agent-01). Updated: 2026, Aug 17. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[9]: 2026, Jun 28. [datatracker.ietf.org](https://datatracker.ietf.org/). [FAF: YAML Media Types for AI Project Context ... - IETF Datatracker](https://datatracker.ietf.org/doc/html/draft-wolfe-faf-format). Updated: 2026, Oct 13. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[10]: [arxiv.org](https://arxiv.org/). [The Auton Agentic AI Framework A Declarative Architecture for Specification, Governance, and Runtime Execution of Autonomous Agent Systems](https://arxiv.org/html/2602.23720). Updated: 2026, Jun 17. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[11]: [agentformat.org](https://agentformat.org/). [Design Principles | Agent Format](https://agentformat.org/docs/concepts/design-principles/). Updated: 2026, Oct 08. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[12]: 2026, Mar 27. [github.com](https://github.com/). [agent-exoskeleton/README.md at main · AITFund/agent ... - GitHub](https://github.com/AITFund/agent-exoskeleton/blob/main/README.md). Updated: 2026, Nov 11. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[13]: 2025, Sep 01. [github.com](https://github.com/). [AI Agent Builder and Runtime by Docker Engineering](https://github.com/docker/docker-agent). Updated: 2026, Nov 26. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[^bt5oua]: 2026, Mar 14. [github.com](https://github.com/). [spec/SPEC.md at main · openagent-spec/spec](https://github.com/openagent-spec/spec/blob/main/SPEC.md). Updated: 2026, Nov 18. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[15]: [wso2.github.io](https://wso2.github.io/). [Specification - Agent-Flavored Markdown](https://wso2.github.io/agent-flavored-markdown/specification/). Updated: 2026, Oct 24. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[^2czh2q]: 2026, Mar 12. [eng.snap.com](https://eng.snap.com/). [Agent Format: A Declarative Standard for AI Agents - Snap Engineering](https://eng.snap.com/agent-format). Updated: 2026, Nov 26. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[17]: 2026, Nov 23. [trybreakpoint.com](https://trybreakpoint.com/). [Snap engineering blog | Breakpoint](https://trybreakpoint.com/publisher/snap). Updated: 2026, Nov 26. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[18]: [agentformat.org](https://agentformat.org/). [The Six-Role Ecosystem | Agent Format](https://agentformat.org/docs/introduction/ecosystem/). Updated: 2026, Oct 26. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[19]: 2026, Mar 16. [dataengineeringweekly.com](https://www.dataengineeringweekly.com/). [Data Engineering Weekly #261 - by Ananth Packkildurai](https://www.dataengineeringweekly.com/p/data-engineering-weekly-261). Updated: 2026, Nov 06. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[^5dcfug]: 2026, Oct 21. [careers.snap.com](https://careers.snap.com/). [Jobs - Snap Careers](https://careers.snap.com/jobs). Updated: 2026, Nov 26. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[21]: 2026, Aug 20. [github.com](https://github.com/). [Historical Decision Record...](https://github.com/krystofmincev-ewise/value-deep-dives/blob/main/companies/snap/research/2026-08-20-management-governance.md). Updated: 2026, Oct 29. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[22]: 2024, Oct 15. [careers.snap.com](https://careers.snap.com/). [Principal Software Engineer, Ads Format - Snap Careers](https://careers.snap.com/job?id=R0041203). Updated: 2026, Nov 22. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[23]: [eng.snap.com](https://eng.snap.com/). [eng-blog](https://eng.snap.com/feed). Updated: 2026, Oct 13. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[^gsre7i]: 2026, Jul 01. [eng.snap.com](https://eng.snap.com/). [Snap Engineering Blog](https://eng.snap.com/blog). Updated: 2026, Nov 25. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[25]: 2026, Mar 06. [github.com](https://github.com/). [agent-format-schema/NOTICE at main · agent-format/agent-format-schema](https://github.com/agent-format/agent-format-schema/blob/main/NOTICE). Updated: 2026, Oct 14. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[26]: 2026, Jul 28. [eng.snap.com](https://eng.snap.com/). [Casper: Snap's fleet of friendly AI teammates - Snap Engineering](https://eng.snap.com/casper). Updated: 2026, Oct 27. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[^grmfn6]: [agents.md](https://agents.md/). [AGENTS.md](https://agents.md/). Updated: 2026, Nov 26. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[28]: 2026, Oct 14. [github.com](https://github.com/). [Issues · agent-format/agent-format-schema](https://github.com/agent-format/agent-format-schema/issues?enableHlsPlayback=o7ni1&lang=en-US). Updated: 2026, Nov 14. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[29]: 2025, Feb 10. [github.com](https://github.com/). [agntcy/oasf: Open Agentic Schema Framework](https://github.com/agntcy/oasf). Updated: 2026, Nov 26. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[30]: 2026, Mar 06. [github.com](https://github.com/). [agent-format-schema/LICENSE at main · agent-format/agent-format-schema](https://github.com/agent-format/agent-format-schema/blob/main/LICENSE). Updated: 2026, Oct 06. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[^cem6oq]: [github.com](https://github.com/). [Build software better, together](https://github.com/agent-format/agent-format-schema/security). Updated: 2026, Oct 06. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[^2yzrmw]: 2026, Apr 17. [github.com](https://github.com/). [GitHub - knorq-ai/agent-format: The .agent file format — typed JSON artifact for AI-generated, user-editable visualizations. Spec + reference renderer + web viewer.](https://github.com/knorq-ai/agent-format). Updated: 2026, Oct 22. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[33]: 2026, Oct 12. [github.com](https://github.com/). [\[Project Proposal\] AGNTCY · Issue #57 · aaif/project-proposals](https://github.com/aaif/project-proposals/issues/57). Updated: 2026, Nov 25. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[34]: 2026, Oct 01. [github.com](https://github.com/). [GitHub - ctrimm/caseworker-agent-governance-demo: for a blog post](https://github.com/ctrimm/caseworker-agent-governance-demo). Updated: 2026, Oct 24. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[35]: 2026, Feb 22. [linkedin.com](https://www.linkedin.com/). [NE5532 Microphone Preamp Circuit Design with Power Supply Stage](https://www.linkedin.com/posts/norayr-harutyunyan-41385a248_a-fragment-of-the-main-script-procedure-generated-activity-7431322277889101824-qZe-). Updated: 2026, Mar 30. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[^57tymf]: 2026, Oct 01. [alphaxiv.org](https://www.alphaxiv.org/). [Sheng Cao](https://www.alphaxiv.org/@sheng-cao). Updated: 2026, Oct 06. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[37]: [arxiv.org](https://arxiv.org/). [Artificial Intelligence](https://arxiv.org/list/cs.AI/2026-02?skip=1050&show=50). Updated: 2026, Jul 03. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[^zb8la6]: [arxiv.org](https://arxiv.org/). [Computer Science](https://arxiv.org/list/cs/2026-02?skip=12300&show=100). Updated: 2026, Mar 10. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[39]: 2026, May 13. [hackernoon.com](https://hackernoon.com/). [Agentic AI Frameworks Are Multiplying. Here’s What They Have in Common | HackerNoon](https://hackernoon.com/agentic-ai-frameworks-are-multiplying-heres-what-they-have-in-common). Updated: 2026, Nov 23. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[40]: [arxiv.org](https://arxiv.org/). [Artificial Intelligence - arXiv](https://arxiv.org/list/cs.AI/recent?skip=842&show=100). Updated: 2026, Mar 05. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[41]: [arxiv.org](https://arxiv.org/). [Audio for 2602.23720: The Auton Agentic AI Framework](https://arxiv.org/audio/2602.23720). Updated: 2026, Nov 19. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[42]: 2026, Feb 02. [arxiv.org](https://arxiv.org/). [SNAP: A Self-Consistent Agreement Principle with Application to Robust Computation](https://arxiv.org/abs/2602.02013). Updated: 2026, May 30. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[43]: 2023, Apr 03. [academy.dair.ai](https://academy.dair.ai/). [AI Papers of the Week](https://academy.dair.ai/papers?year=2026&page=15). Updated: 2026, Nov 21. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[44]: 2026, Mar 07. [linkedin.com](https://www.linkedin.com/). [Top AI Papers of the Week - LinkedIn](https://www.linkedin.com/pulse/top-ai-papers-week-dair-ai-zshfe). Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[45]: [arxiv.org](https://arxiv.org/). [Artificial Intelligence](https://arxiv.org/list/cs.AI/recent?skip=1059&show=100). Updated: 2026, Mar 08. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[46]: [arxiv.org](https://arxiv.org/). [Artificial Intelligence - arXiv](https://arxiv.org/list/cs.AI/recent?skip=378&show=100). Updated: 2026, Mar 03. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[47]: [arxiv.org](https://arxiv.org/). [Artificial Intelligence Feb 2026 - arXiv](https://arxiv.org/list/cs.AI/2026-02?skip=1025&show=2000). Updated: 2026, Aug 08. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[^wd65eb]: [arxiv.org](https://arxiv.org/). [The Productivity-Reliability Paradox: Specification-Driven Governance for AI-Augmented Software Development](https://arxiv.org/pdf/2605.01160). Updated: 2026, Nov 26. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[49]: [agentformat.org](https://agentformat.org/). [Integrations & Ecosystem - Agent Format](https://agentformat.org/docs/introduction/comparison/). Updated: 2026, Oct 11. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
[50]: [agentformat.org](https://agentformat.org/). [Getting Started | Agent Format](https://agentformat.org/docs/getting-started/). Updated: 2026, Oct 08. Generated: 2026, Nov 26. [Perplexity](https://www.perplexity.ai/) API response.
