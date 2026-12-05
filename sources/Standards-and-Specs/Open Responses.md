---
date_created: 2026-12-02
date_modified: 2026-12-03
description: Open Responses is an open specification for LLM APIs that lets AI developers reuse one integration across model providers and gateways.
maintained_by: "[[organizations/Agentic AI Foundation|Agentic AI Foundation]]"
site_uuid: 11b431b4-e189-46a4-aa68-70c97de0cb48
publish: true
title: Open Responses
slug: open-responses
at_semantic_version: 0.0.0.1
cf_last_run: 2026-12-04T01:53:46.443Z
cf_last_run_model: Perplexity sonar-deep-research
---




[Open Responses - Agentic AI Foundation (AAIF)](https://aaif.io/projects/open-responses)

# Snapshot

_Open Responses is the attempt to turn OpenAI’s increasingly influential Responses API into neutral infrastructure: one item-based interface for invoking models, streaming semantic events, carrying reasoning state, and orchestrating tools across clouds, gateways, and local runtimes.[1][435] Its strategic importance lies less in schema novelty than in whether a Linux Foundation coalition can convert an OpenAI-designed interface into a genuinely multi-vendor standard before Anthropic Messages and Google Interactions become equally entrenched.[17][270][271]_

**Created by** [Steve Coffey](https://github.com/sdcoffey) and OpenAI (2026) · **Maintained by** Open Responses Technical Steering Committee under the Agentic AI Foundation, led initially by Steve Coffey with Ankit Mathur, Anthony Liguori, Ben Burtenshaw, Devon Rifkin, Ji Huang, Matt Apperson, Shaun Smith, and Kedar Thakker · **Type:** consortium.[389][18][16]

> “Of 120 OpenAI-compatible providers with readable OpenAPI specs, only 26—21.7%—declare the `/responses` endpoint.”[424]

Open Responses is an API and behavioral specification, published as OpenAPI 3.1 plus prose and acceptance tests, for a common `/v1/responses` interface spanning model requests, typed output items, semantic streaming, reasoning, multimodal content, and tools.[391][1][221] It is worth profiling now because it moved from OpenAI-led publication into the Linux Foundation’s Agentic AI Foundation in October 2026, while AWS, Databricks, Vercel, Hugging Face, OpenRouter, Ollama, LM Studio, vLLM, and OGX were already shipping or supporting related interfaces.[17][31]

# The Question this Spec Answers

Before Open Responses, applications that wanted to switch among OpenAI, Anthropic, Gemini, and open-weight models had to translate different message structures, tool-call formats, reasoning representations, streaming events, and state models—or depend on a proprietary gateway or orchestration library to do so.[341][435] Even nominally “OpenAI-compatible” providers concentrated on Chat Completions: only 26 of 120 providers in one 2026 census exposed `/responses`, compared with 105 exposing `/chat/completions`.[424] Open Responses asks whether the richer agent-facing layer can be standardized before these provider dialects harden: a client describes input, output items, tools, and continuation once, while an endpoint translates those semantics to its underlying models.[297][121] That makes multi-model gateways, portable agent harnesses, local/cloud switching, standardized observability, and provider-independent tool loops materially more tractable—although hosted tools, state, caching, and reasoning remain uneven across implementations.[91][291]

# Identity & Status

- **Full name:** Open Responses; the project normally uses the full name, while “OpenResponses” appears in endpoint, package, and product documentation.[1][91]
- **Type:** Open API specification, OpenAPI schema, and behavioral/conformance project for LLM and agent-model interfaces.[438]
- **Authority type:** **Industry consortium.** OpenAI originated and initially published the project, but current technical authority sits with an individual-seat Technical Steering Committee under Open Responses, a Series of LF Projects, LLC, within the Agentic AI Foundation.[16][17] This is therefore no longer best classified as vendor-led-open, even though its design lineage remains unmistakably OpenAI-led.[1][298]
- **Created by:** OpenAI was the originating organization; [Steve Coffey](https://github.com/sdcoffey), then a member of OpenAI’s technical staff and later Lead Core Maintainer, committed the initial repository and specification.[389][47] Hugging Face was an inception ecosystem partner rather than the primary publisher: its launch post described the standard as “Initiated by OpenAI, built by the open source AI community, and backed by the Hugging Face ecosystem.”[206]
- **Created year:** 2026; the first public release was January 15, 2026, following an initial repository commit on January 14.[61][389]
- **Original publisher:** OpenAI, through the `openresponses` project and OpenAI developer channels.[76][78]
- **Maintained by:** The Open Responses TSC under AAIF.[16] Its initial voting maintainers are Steve Coffey and Ji Huang of OpenAI; Ankit Mathur of Databricks; Anthony Liguori of AWS; Ben Burtenshaw and Shaun Smith of Hugging Face; Devon Rifkin of Ollama; Matt Apperson of OpenRouter; and Kedar Thakker of Ramp.[18]
- **Current version:** `2026-04-24`, an immutable date-versioned revision.[61][66]
- **Lifecycle stage:** Active and designated an **Impact-stage** AAIF project; the most recent published specification revision remains April 24, 2026, while later 2026 work concentrated on governance, TypeSpec generation, tests, and proposals.[361][61][228]
- **License:** Apache License 2.0 for repository code and inbound code contributions; CC BY 4.0 for specification text and documentation under the project charter.[63][73][75]
- **Canonical URL:** [https://www.openresponses.org/specification](https://www.openresponses.org/specification).[1]

# Why It Matters

## What it unlocks

- **One integration across model providers and gateways.** AAIF frames the value proposition directly: developers can reuse one integration across endpoints implementing the specification.[362][297]
- **Portable agent loops rather than merely portable chat.** The interface standardizes typed messages, reasoning items, function calls, hosted tools, semantic streaming events, and continuation state rather than only text messages and token deltas.[1][206]
- **Cloud-to-local substitution.** LM Studio, Ollama, and vLLM expose Responses-shaped local endpoints, making it possible to move suitable workloads from hosted APIs to local or self-managed inference without replacing the client-side interaction model.[166][137][181]
- **Gateway competition at the routing layer.** Vercel, OpenRouter, Portkey, Databricks, AWS, and Ramp can expose similar client contracts while competing on model catalog, routing, fallback, state, security, and observability.[91][151][236][121][106][400]
- **Executable procurement claims.** The project includes browser and CLI acceptance tests, giving buyers and implementers a shared test surface rather than relying solely on “OpenAI compatible” marketing language.[221][227]

## What impact it is having

- Open Responses is under twelve months old, so claims of market displacement remain premature; the strongest evidence is partner breadth, shipped endpoints, and foundation adoption rather than long-running production case studies.[61][17]
- Vercel was a day-zero launch partner and shipped text generation, streaming, tools, image input, and reasoning behind its AI Gateway endpoint.[97]
- Databricks shipped a provider-agnostic Open Responses path spanning Claude, Gemini, and Databricks-hosted open models, translating the common request into native provider formats.[121]
- AWS placed an initial core maintainer on the project and presents Bedrock’s Responses implementation—covering dozens of models, stateful continuation, streaming, and tool use—as a production-scale reference.[106]
- LM Studio made its local `/v1/responses` endpoint specification-compatible in version 0.3.39, while Ollama added a stateless subset in 0.13.3.[166][137]
- The project has not itself killed an established standard. OpenAI’s proprietary Responses API did, however, become the migration target when OpenAI sunset the Assistants API on August 26, 2026; that is lineage pressure supporting Open Responses, not an outcome attributable solely to the open specification.[268]
- Resistance is structural rather than expressed through formal rejection: Anthropic continues to center its Messages API, while Google made Interactions its primary Gemini interface in June 2026.[270][271]

# Position in the Ecosystem Stack

## What it depends on

- **HTTP and JSON:** The specification defines HTTP request semantics and JSON-encoded request bodies.[267]
- **Server-Sent Events:** Streaming HTTP responses use semantic event objects over an event stream rather than treating raw token chunks as the sole abstraction.[206][283]
- **WebSocket:** The April 2026 revision added a persistent WebSocket transport using the same response object and streaming-event model as HTTP.[266][61]
- **OpenAPI 3.1:** The machine-readable contract declares OpenAPI 3.1.0 and is released in immutable dated snapshots.[391][61]
- **Model Context Protocol:** MCP servers are recognized as externally hosted tools within the broader tool model, although Open Responses does not define MCP itself.[266]
- **OpenAI Responses API:** The foundational item vocabulary and overall endpoint model are derived from OpenAI’s proprietary Responses API.[1][438]

## What depends on it

- **[Vercel AI SDK Open Responses provider](https://ai-sdk.dev/providers/ai-sdk-providers/open-responses)** — supplies `createOpenResponses` so AI SDK applications can target compatible endpoints.[379]
- **[Open WebUI](https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-open-responses/)** — connects to Open Responses providers, renders server-side tool results, and translates between Chat Completions and Responses formats.[296]
- **[Agno OpenResponses](https://docs.agno.com/reference/models/open-responses)** — provides a base model class for endpoints including Ollama and OpenRouter.[290]
- **[Microsoft Foundry Hosted Agents](https://devblogs.microsoft.com/foundry/introducing-the-new-hosted-agents-in-foundry-agent-service-secure-scalable-compute-built-for-agents/)** — supports OpenResponses and maps it to Microsoft’s Activity Protocol for agent publication.[398]
- **[FastResponses](https://pypi.org/project/fastresponses/)** — exposes agents built with Google ADK, Pydantic AI, LangGraph, or OpenAI Agents SDK behind an Open Responses endpoint.[293]
- **[VT Code](https://github.com/vinhnx/VTCode/blob/main/docs/protocols/open_responses.md)** — implements Open Responses both as a provider-facing consumer and as a production protocol surface.[265]
- **[agent-plane](https://github.com/dbczumar/agent-plane)** — exposes a `/v1/responses` superset and adapters for several agent frameworks.[294]

## Companion specs

Within AAIF’s stack, MCP supplies tool and data connectivity; A2A handles communication and delegation between agents; agentgateway supplies routing, policy, and observability; AGENTS.md carries repository-local instructions; and Open Responses occupies the model-inference contract beneath an agent harness.[361][438] These projects are organizational companions, not one monolithic protocol suite: each has independent versioning and governance.[361]

**Strategic positioning:** Open Responses is trying to colonize the narrow but high-leverage boundary between agent runtimes and model providers; controlling that boundary determines which provider-specific features become portable baseline capabilities and which remain differentiating extensions.[297][267]

# Lineage

## Predecessors

- **OpenAI Completions API** — normalized prompt-to-text generation but did not model chat, typed tool calls, or rich agent state; the ecosystem moved first to Chat Completions.[276]
- **OpenAI Chat Completions API** — established the most copied cross-provider request convention, but uses message arrays and lacks the richer typed item and native hosted-tool model of Responses.[268]
- **OpenAI Responses API** — the direct design parent and still the broadest canonical implementation; Open Responses turns its central primitives into a dated, openly licensed specification with extension and conformance machinery.[1][438]
- **OpenAI Assistants API** — bundled server-managed threads, tools, and runs but was sunset in August 2026 in favor of Responses-based workflows.[268]
- **Provider-specific abstraction libraries such as LangChain and LiteLLM** — solved portability in libraries or gateways rather than through a provider-facing public standard; LiteLLM continues to expose Responses translations even though its documentation primarily describes OpenAI compatibility.[239][245]

## Parallel efforts

- **Anthropic Messages API** — retains a stateless message/content-block model optimized around Claude features rather than adopting Open Responses as Anthropic’s native contract.[272]
- **Google Interactions API** — Google’s GA primary interface for Gemini models and managed agents, emphasizing stateful interactions, background execution, and managed-agent capabilities.[271][274]
- **OpenAI Chat Completions compatibility** — remains the widest de-facto portability layer; 105 of 120 surveyed OpenAI-compatible providers exposed it, versus 26 exposing Responses.[424]
- **TypeSafe/Jev and provider-native decision APIs** — pursue more strongly typed or decision-oriented surfaces, and several gateways expose them alongside Responses rather than treating Open Responses as the only interface.[167][409]

## Likely successors

No clean successor is visible yet. The likelier path is additive evolution—capability discovery, multiple conformance tiers, stronger streaming recovery, WebTransport, authorization, approvals, and provider-private state—rather than replacement by a newly named protocol.[426][427][428] Anthropic Messages and Google Interactions remain credible rival centers of gravity rather than successors within the Open Responses lineage.[270][271]

# Governance & Stewardship

## Editors, chairs, and sponsoring partners

[Steve Coffey](https://github.com/sdcoffey) is the founding committer and Lead Core Maintainer; he also wrote about the parent Responses API with Prashant Mital before Open Responses launched.[389][88] Initial TSC members are Ankit Mathur of Databricks, Anthony Liguori of AWS, Ben Burtenshaw and Shaun Smith of Hugging Face, Devon Rifkin of Ollama, Ji Huang of OpenAI, Matt Apperson of OpenRouter, Kedar Thakker of Ramp, and Coffey.[18] The charter permits the TSC to elect a chair, but the public sources reviewed do not identify a currently elected chair.[48]

The coalition is intentionally cross-vendor: seats belong to individuals, no single vendor may control a majority of core-maintainer seats, and the participating affiliations span OpenAI, Databricks, AWS, Hugging Face, Ollama, OpenRouter, and Ramp.[52][18]

## Where decisions get made

Specification changes begin as public issues and pull requests in the [openresponses/openresponses repository](https://github.com/openresponses/openresponses); proposals affecting compatibility or conformance are expected to document motivation, API shape, compatibility, migration, and testing.[49][55] The TSC owns technical direction, releases, compatibility, and conformance tooling; it seeks consensus and can vote when consensus fails.[16] Public meeting openness is promised by the charter, although a mature archive of project-specific minutes was not visible at the time of research.[352]

## Pace

The project published its initial version on January 15 and its second dated revision on April 24, 2026.[61] That revision added WebSockets, compaction, assistant-message phases, and smaller schema corrections; subsequent work included TypeSpec-based schema generation and a large proposal backlog rather than another dated release.[61][228][426]

## Versioning policy

Open Responses uses immutable calendar-date revisions rather than semantic versioning.[61][64] Releases are change-driven, regenerate the canonical OpenAPI document and prose, archive dated snapshots, and update the changelog; no fixed cadence or LTS policy has been announced.[75]

## Stewardship transition

OpenAI initiated and published Open Responses in January 2026, with Steve Coffey as founding committer and lead maintainer.[206][389] Nick Cooper of OpenAI submitted the AAIF project proposal on August 21; the AAIF Technical Committee approved Impact-stage admission in September, the charter was adopted October 21, and the public foundation announcement followed on October 22.[23][16][17] OpenAI contributed the project into AAIF to secure neutral stewardship of the domain, repository, trademarks, tests, and long-term compatibility process while preserving a multi-vendor TSC.[17][49] The result was a transition from **vendor-led-open at inception** to **industry-consortium governance now**, with AWS, Databricks, Hugging Face, Ollama, OpenRouter, and Ramp holding formal technical seats rather than merely appearing as supporters.[18]

## Political fault lines

The central dispute is whether “Open Responses” means the full stateful, tool-rich distributed-system contract or a smaller stateless inference profile that Ollama, vLLM, and gateways can implement economically.[300][428] A second fault line is whether the published OpenAPI schema is genuinely provider-neutral: issue author `tfidfwastaken` argues that the prose, reference, and schema are conflicting sources of truth and that OpenAI-specific enums leak into the supposedly neutral contract.[298][369] A third concerns enforceability: the acceptance suite validates substantial shape and streaming behavior, but critics and maintainers acknowledge that capability visibility and behavioral coverage—especially HTTP continuation—remain incomplete.[323][303]

# Adoption — by Tier

## Incumbents

- [OpenAI Responses API](https://developers.openai.com/api/reference/resources/responses) — the design baseline and broadest superset implementation on which Open Responses is based.[1][333]
- [Amazon Bedrock Responses API](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-responses-api.html) — a managed multi-model implementation with streaming, stateful conversations, and separate runtime and Mantle endpoints.[107]
- [Vercel AI Gateway](https://vercel.com/docs/ai-gateway/sdks-and-apis/openresponses) — a day-zero gateway implementation spanning text, streaming, tools, reasoning, images, routing, and fallbacks.[91][97]
- [Databricks Model Serving](https://docs.databricks.com/aws/en/machine-learning/model-serving/query-open-responses-models) — a provider-agnostic endpoint for Claude, Gemini, and Databricks-hosted models.[121]
- [Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers/guides/responses-api) — a beta Responses router supporting multi-provider inference, streaming, structured output, tools, reasoning, and remote MCP.[209][211]
- [OpenRouter](https://openrouter.ai/docs/api_reference/responses/overview) — a large multi-model router exposing the OpenResponses format as a stateless endpoint.[151][154]

#### [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-responses-api.html)

**Steward:** AWS, represented in the Open Responses TSC by core maintainer Anthony Liguori; AWS also sits on the AAIF Governing Board.[435]  
**Coverage of the spec:** Bedrock supports stateful `previous_response_id` continuation, streaming and non-streaming operation, developer tools, server-side tools on supported endpoints, and models from Amazon, Anthropic, Meta, Mistral, OpenAI, DeepSeek, Google, and others.[106]  
**Adoption signal:** AWS has offered a Responses endpoint since December 2025 and describes the implementation as operating across dozens of Bedrock models.[106][110]  
**Why it matters:** Bedrock is the coalition’s strongest proof that the interface can be implemented as hyperscale cloud infrastructure rather than only as a compatibility proxy.[106]

#### [Vercel AI Gateway](https://vercel.com/docs/ai-gateway/sdks-and-apis/openresponses)

**Steward:** Vercel, a launch-day implementation partner rather than a formal initial TSC-seat holder.[97][18]  
**Coverage of the spec:** Vercel documents text, SSE streaming, tools, structured output, reasoning, images, provider fallbacks, and provider-specific options; it also supports Responses WebSocket mode.[91][96][102]  
**Adoption signal:** The endpoint can be used through plain HTTP or existing OpenAI clients while routing to models identified by provider/model names.[91][92]  
**Why it matters:** Vercel distributes the format through AI Gateway, AI SDK, and the Next.js application ecosystem, giving Open Responses a major client-side channel independent of OpenAI’s SDK.[92][379]

#### [Databricks Model Serving](https://docs.databricks.com/aws/en/machine-learning/model-serving/query-open-responses-models)

**Steward:** Databricks, represented on the TSC by Ankit Mathur.[18]  
**Coverage of the spec:** The implementation accepts the common format across Anthropic Claude, Google Gemini, and Databricks-hosted open models, but documents a focused feature set and provider-specific differences; function tools are the common cross-provider tool type.[121]  
**Adoption signal:** Databricks exposes both an `/serving-endpoints/open-responses` route and an OpenResponses-compatible Unified Responses API in its model services.[121][122]  
**Why it matters:** Databricks demonstrates the standard in the enterprise data-and-model-serving control plane, where portability affects procurement and governed production deployment.[121]

## Challengers

- [LM Studio](https://lmstudio.ai/blog/openresponses) — local model server whose 0.3.39 release made `/v1/responses` Open Responses-compatible, including prior-response state and remote MCP tools.[166][169]
- [Ollama](https://docs.ollama.com/api/openai-compatibility) — local and cloud runtime supporting a stateless Responses subset with streaming, function calls, and reasoning summaries.[137]
- [vLLM](https://docs.vllm.ai/en/stable/serving/openai_compatible_server/) — high-performance OSS inference server with Responses endpoints, tools, reasoning, streaming, and vLLM-specific sampling extensions.[181][183]
- [OGX, formerly Llama Stack](https://github.com/ogx-ai/ogx) — vendor-neutral application server whose stable Responses endpoint states conformance with Open Responses.[192][205]
- [Portkey / Prisma AIRS AI Gateway](https://portkey.ai/docs/aigw/product/ai-gateway/responses-api) — commercial gateway claiming full compliance across more than 60 otherwise heterogeneous providers.[236]
- [Ramp Router](https://docs.router.com/) — multi-provider gateway exposing Responses alongside Chat Completions and Anthropic Messages.[400][408]

#### [LM Studio](https://lmstudio.ai/blog/openresponses)

**Steward:** LM Studio Team, an early partner that had already shipped OpenAI Responses compatibility before adding formal Open Responses support.[166][175]  
**Coverage of the spec:** LM Studio supports streaming, reasoning, prior-response state, remote MCP tools, remote image URLs, log probabilities, and cache statistics through a local endpoint.[166][169]  
**Adoption signal:** Open Responses support shipped in LM Studio 0.3.39 and works through the local server at `localhost:1234/v1/responses`.[166][178]  
**Why it matters:** It is the clearest desktop bridge between the consortium contract and privately run local models, making cloud-to-edge substitution visible to ordinary developers.[166]

#### [vLLM](https://docs.vllm.ai/en/stable/serving/openai_compatible_server/)

**Steward:** The vLLM open-source project; it is a supporting implementation but does not hold a named initial Open Responses TSC seat.[181][18]  
**Coverage of the spec:** vLLM exposes Responses create, retrieve, and cancel operations for text-generation models, with streaming, reasoning, tools, structured outputs, and additional sampling parameters.[183][186]  
**Adoption signal:** vLLM is repeatedly named by AAIF-adjacent launch coverage as a supporting implementation and is a widely used self-hosted inference server.[31][190]  
**Why it matters:** vLLM sets the feasibility bar for high-throughput open-model servers and is one of the projects most affected by whether the standard recognizes stateless conformance.[300][428]

#### [OGX](https://github.com/ogx-ai/ogx)

**Steward:** The OGX community, formerly Llama Stack, with substantial Red Hat support and external participation from IBM, Oracle, and others.[192][205]  
**Coverage of the spec:** OGX exposes stable OpenAI-compatible endpoints including `/v1/responses`, `/v1/chat/completions`, and `/v1/vector_stores`; its Responses implementation claims Open Responses conformance.[192]  
**Adoption signal:** OGX runs conformance testing in CI, and the Open Responses repository accepted its claim of full compliance into the community materials.[202][330]  
**Why it matters:** OGX represents the most ambitious open application-server interpretation of the standard, extending beyond inference into files, vector stores, MCP, connectors, and agent services.[202]

## Innovators

- [Open WebUI](https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-open-responses/) — experimental end-user client integration that renders hosted-tool results and performs protocol translation.[296]
- [FastResponses](https://pypi.org/project/fastresponses/) — adapter that publishes agents from several frameworks as Open Responses providers.[293]
- [agent-plane](https://github.com/dbczumar/agent-plane) — multi-provider agent server exposing an Open Responses superset and bidirectional framework adapters.[294]
- [Christopher Davenport’s Go library](https://github.com/ChristopherDavenport/openresponses) — client/server implementation covering HTTP, SSE, WebSocket, and lossless extension passthrough.[258]
- [open_responses_dart](https://github.com/davidmigloz/ai_clients_dart/pull/10) — Dart/Flutter client with typed streaming events, MCP and function tools, and multi-provider integration tests.[264]
- [VT Code](https://github.com/vinhnx/VTCode/blob/main/docs/protocols/open_responses.md) — Rust coding-agent project implementing Open Responses as both a consumer and provider surface.[265]
- [CoderClaw Gateway](https://docs.coderclaw.ai/gateway/openresponses-http-api/) — optional gateway endpoint that exposes OpenResponses over the product’s existing HTTP/WebSocket service.[248]

#### [FastResponses](https://pypi.org/project/fastresponses/)

**Steward:** An independent Python package rather than a founding consortium member.[293]  
**Coverage of the spec:** It wraps Google ADK, Pydantic AI, LangGraph, and OpenAI Agents SDK agents behind an Open Responses-compatible provider endpoint.[293]  
**Adoption signal:** Its published package targets any compatible SDK, UI, router, or evaluation harness rather than one model provider.[293]  
**Why it matters:** FastResponses tests the more expansive proposition that Open Responses can become an agent-serving protocol, not merely a model-inference format.[293]

#### [Christopher Davenport’s openresponses-go](https://github.com/ChristopherDavenport/openresponses)

**Steward:** Christopher Davenport, an independent maintainer.[258]  
**Coverage of the spec:** The library targets the 2026-04-24 revision and implements clients and servers over HTTP, SSE, and WebSocket while preserving unknown provider extensions.[258][261]  
**Adoption signal:** It reached multiple pre-1.0 releases during 2026 and is published through Go’s package ecosystem.[69]  
**Why it matters:** Lossless extension passthrough directly addresses the political problem of preserving provider innovation without fragmenting the common envelope.[258][267]

#### [open_responses_dart](https://github.com/davidmigloz/ai_clients_dart/pull/10)

**Steward:** David Miguel Lozano and the `ai_clients_dart` project.[264]  
**Coverage of the spec:** The initial implementation included SSE parsing, more than 25 typed event classes, function and MCP tools, the complete OpenAPI document, and 151 tests.[264]  
**Adoption signal:** It added a mobile and Flutter-oriented client surface immediately after the standard’s launch and later aligned integration tests with the official CLI runner.[264][375]  
**Why it matters:** It probes whether the interface can travel beyond Python and TypeScript server stacks into strongly typed client applications.[264]

## Notable Holdouts

No major provider has published a clear statement formally rejecting Open Responses, so “holdout” should not be overstated. **Anthropic** is absent from the initial maintainer and supporter lists and continues to promote its native [Messages API](https://platform.claude.com/docs/en/api/messages), which uses Anthropic’s own content-block and stateless conversation model.[18][270] **Google** likewise has no initial TSC seat and made its [Interactions API](https://ai.google.dev/gemini-api/docs/interactions-overview) the recommended primary Gemini interface in June 2026.[359][274] Both companies’ models can nevertheless be reached through Open Responses translators such as Databricks, Vercel, AWS, and Portkey, meaning their absence is at the native API and governance layers rather than at the model-access layer.[121][91][106][236]

# Critique & Open Disputes

- **[Michael Livs](https://michaellivs.com/blog/open-responses-missing-spec)** — “The specification normalizes the easy response-shape layer while leaving mid-stream recovery, checkpoints, acknowledgements, retry semantics, and resumability largely unspecified.”[325][304]
- **[Nicolas Durner](https://ndurner.substack.com/p/open-responses-api-specification)** — “Reasoning portability remains ambiguous because providers may support arbitrary combinations of raw, encrypted, and summarized reasoning fields.”[313]
- **[`tfidfwastaken`](https://github.com/openresponses/openresponses/issues/51)** — “The prose specification and the machine-readable Reference/OpenAPI describe conflicting contracts, with OpenAI-specific enums undermining the provider-neutral claim.”[298][369]
- **[`_j`](https://community.openai.com/t/open-responses-for-the-open-source-community/1371770/4)** — “The open version inherits and extends OpenAI’s limitations, producing an uncompetitive surface rather than a genuinely pluralistic standard.”[316]
- **[Andrew Morgan](https://www.linkedin.com/posts/andrewjmorgan_ai-llm-openresponses-activity-7445231112857198592-pMbq)** — “Open Responses is essentially OpenAI open-sourcing its second API attempt, complete with OpenAI’s encrypted-reasoning and item-model worldview.”[318]

The editors’ own issue tracker admits that the current test suite does not clearly expose provider-by-provider support for continuation, compaction, WebSockets, images, and related capabilities; a capability-matrix proposal would publish versioned results per endpoint and model.[303][427] The stateless-profile proposal further concedes that full conformance may require state stores, hosted tools, background execution, and a distributed system beyond the natural scope of inference servers such as Ollama and vLLM.[428]

No public record reviewed shows a formal TSC split vote or threatened fork. The archived disputes instead remain open proposals: full versus stateless conformance, prose versus OpenAPI authority, provider-private encrypted state, stream recovery, and missing reproducibility controls.[426][429][430][431][432]

# Frontier & Open Questions

- **Will the TSC define stateful and stateless conformance tiers?** The open proposal argues that without tiers, inference servers face either major scope expansion or permanent nonconformance; Ollama, vLLM, Devon Rifkin, and the broader runtime community are likely to drive the answer.[428][18]
- **Will conformance results become a public capability matrix?** Eugene Zhukov’s open proposal would publish results by endpoint, model, region, spec release, and test-suite commit; the TSC and gateway maintainers have the strongest incentive to resolve it.[367][427]
- **Which artifact is authoritative when prose and OpenAPI disagree?** Issue #51 remains open, while the project’s move to TypeSpec suggests Steve Coffey and schema-tooling contributors are trying to reduce divergence.[369][228]
- **How will interrupted streams resume safely?** The stream-resilience issue asks for checkpointing, acknowledgements, retry classes, and continuation after partial responses; it remains unresolved.[304][430]
- **Will opaque provider state expand beyond reasoning items?** The proposed `encrypted_content` field for function calls is intended to support Gemini thought signatures and similar provider-private state without abandoning the shared envelope.[302][429]
- **Will Open Responses standardize authentication and human approval?** OAuth login and function-call approval proposals remain on the roadmap and would move the spec closer to governing complete tool-execution workflows.[426]
- **Will WebSocket remain the sole persistent transport?** Optional WebTransport and mid-turn steering proposals are open, with Steve Coffey among the authors shaping the latter.[426]
- **Can reproducibility become portable?** Issue #59 requests `seed` and `system_fingerprint`, arguing that their omission from the Responses lineage blocks reproducible-output workflows.[305][431]

# Media, Voices, and Coverage

## Editor & Maintainer Voices

- **[Steve Coffey and Prashant Mital](https://developers.openai.com/blog/responses-api)** — OpenAI Developers — the clearest explanation of the parent Responses API’s persistent reasoning, hosted tools, and multimodal design logic.[88]
- **[Shaun Smith and Hugging Face contributors](https://huggingface.co/blog/open-responses)** — Hugging Face Blog — the strongest inception-era account of semantic events, reasoning visibility, provider extensions, and the open-source coalition.[206][442]
- **[Anthony Liguori, James Ward, and Libby Clark](https://aws.amazon.com/blogs/opensource/open-responses-joins-aaif-with-aws-support/)** — AWS Open Source Blog — the most useful hyperscaler view of neutral governance and production implementation in Bedrock.[435]
- **[AAIF project announcement](https://aaif.io/news/agentic-ai-foundation-announces-four-new-projects)** — Agentic AI Foundation — primary source for the foundation transition and Steve Coffey’s public framing of “simple, clean, and unified interfaces.”[452]

## Implementer Coverage

- **[LM Studio Team](https://lmstudio.ai/blog/openresponses)** — LM Studio Blog — detailed launch documentation for local-model compliance and added features.[166]
- **[Vercel AI Gateway changelog](https://vercel.com/changelog/openresponses-api-now-supported-on-vercel-ai-gateway)** — Vercel — day-zero implementation scope and gateway positioning.[97]
- **[Databricks Open Responses guide](https://docs.databricks.com/aws/en/machine-learning/model-serving/query-open-responses-models)** — Databricks Documentation — concrete evidence of cross-provider translation and provider-specific caveats.[121]
- **[Ashish Gupta](https://9io.ai/blog/open-responses-api)** — 9io — implementation-by-implementation analysis emphasizing the gap between nominal support and actual state/tool coverage.[37][330]

## Critic Coverage

- **[Michael Livs](https://michaellivs.com/blog/open-responses-missing-spec)** — personal technical blog — focused critique of stream failure and recovery semantics.[325]
- **[LLM4Agents audit](https://llm4agents.com/blog/open-responses-spec-gateway-compliance-audit)** — independent compliance audit — demonstrates that an endpoint can satisfy shape-oriented tests while ignoring tool constraints, truncation, or state.[309][323]
- **[Nicolas Durner](https://ndurner.substack.com/p/open-responses-api-specification)** — Substack — concise analysis of reasoning-field ambiguity and provider divergence.[313]
- **[API Evangelist](https://apievangelist.com/2026/10/23/open-responses-gets-a-neutral-home-and-a-baseline/)** — API industry analysis — useful adoption census and reminder that Chat Completions remains the more widely copied dialect.[424]

## Conferences & Working Group Forums

- **[Open Responses GitHub issues](https://github.com/openresponses/openresponses/issues)** — public governance forum — the primary venue for proposals on conformance tiers, capabilities, transport, OAuth, approvals, and schema authority.[46][426]
- **[AGNTCon + MCPCon North America](https://events.linuxfoundation.org/agntcon-mcpcon-north-america/program/cfp/)** — Linux Foundation conference — now explicitly solicits Open Responses implementation, compatibility-testing, and adoption sessions.[454]
- **[IBM Mixture of Experts](https://www.ibm.com/think/podcasts/mixture-of-experts/new-ai-race-enterprise-innovation-2026)** — podcast — early discussion of Open Responses as a potential agent-API standard, including questions about transparency and control.[450]

# Adjacent Specs and Standards

- OpenAI Responses API — direct design parent and still the canonical superset implementation.
- OpenAI Chat Completions API — predecessor and dominant de-facto compatibility layer.
- Anthropic Messages API — principal competing provider-native interface.
- Google Interactions API — competing stateful interface for Gemini models and managed agents.
- Model Context Protocol — companion protocol for connecting agents and models to external tools and data.
- Agent2Agent Protocol — companion layer for agent-to-agent discovery, delegation, and communication.
- OpenAPI 3.1 — machine-readable schema foundation for the current specification.
- Server-Sent Events — streaming foundation for HTTP responses.
- WebSocket Protocol — persistent transport introduced in the April 2026 revision.
- AG-UI — adjacent protocol for agent-to-user-interface event and state streaming rather than harness-to-model inference.
- Agent Client Protocol — adjacent JSON-RPC protocol connecting coding agents to editors and clients.
- TypeSpec — schema-authoring system adopted by the project to generate and align its OpenAPI artifacts.[228]


***

# Sources

[1]: [openresponses.org](https://www.openresponses.org/). [Specification](https://www.openresponses.org/specification). Updated: 2026, Oct 22. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[2]: 2026, Jan 15. [github.com](https://github.com/). [GitHub - openresponses/openresponses](https://github.com/openresponses/openresponses). Updated: 2026, Nov 30. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[3]: 2025, Mar 21. [github.com](https://github.com/). [GitHub - open-responses/open-responses: Self-hosted alternative to ...](https://github.com/open-responses/open-responses). Updated: 2026, Nov 04. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[4]: [openresponses.org](https://www.openresponses.org/). [Open Responses](https://www.openresponses.org/). Updated: 2026, Oct 22. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[5]: 2026, Jan 15. [github.com](https://github.com/). [GitHub - openresponses/openresponses](https://github.com/openresponses/openresponses/tree/main/). Updated: 2026, Nov 14. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[6]: 2026, Apr 24. [openresponses.org](https://www.openresponses.org/). [Specification 2026-04-24 - Open Responses](https://www.openresponses.org/specification/2026-04-24). Updated: 2026, Oct 22. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[7]: 2026, Jan 15. [github.com](https://github.com/). [GitHub - openresponses/openresponses at 6cf741fe5d3bcfeee18bb7485d063143e19fd94d](https://github.com/openresponses/openresponses/tree/6cf741fe5d3bcfeee18bb7485d063143e19fd94d). Updated: 2026, Nov 30. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[8]: 2025, Mar 21. [github.com](https://github.com/). [GitHub - julep-ai/open-responses: Self-hosted alternative to OpenAI's Responses API compatible with Agents SDK and works with all model providers (Claude/R1/Qwen/Ollama etc)](https://github.com/julep-ai/open-responses). Updated: 2026, Apr 16. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[9]: [openresponses.org](https://www.openresponses.org/). [www.openresponses.org](https://www.openresponses.org/llms.txt). Updated: 2026, Nov 14. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[10]: 2026, Oct 26. [apidog.com](https://apidog.com/). [What Is Open Responses?](https://apidog.com/blog/what-is-open-responses/). Updated: 2026, Dec 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[11]: [aaif.io](https://aaif.io/). [Open Responses - Agentic AI Foundation (AAIF)](https://aaif.io/projects/open-responses). Updated: 2026, Dec 02. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[12]: 2026, Oct 22. [aws.amazon.com](https://aws.amazon.com/). [Open Responses Joins AAIF with AWS Support](https://aws.amazon.com/blogs/opensource/open-responses-joins-aaif-with-aws-support/). Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[13]: [llm-rosetta.readthedocs.io](https://llm-rosetta.readthedocs.io/). [llm-rosetta.readthedocs.io · en · latestAPI Standards - LLM-Rosetta](https://llm-rosetta.readthedocs.io/en/latest/guide/api-standards/). Updated: 2026, Oct 30. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[14]: 2025, Apr 02. [github.com](https://github.com/). [open-responses - GitHub](https://github.com/open-responses). Updated: 2026, Oct 28. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[15]: 2026, Oct 29. [agenticweb.wiki](https://agenticweb.wiki/). [Open Responses: Act protocol spec & adoption](https://agenticweb.wiki/protocols/open-responses/). Updated: 2026, Nov 13. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[16]: [openresponses.org](https://www.openresponses.org/). [Technical Charter (the “Charter”)](https://www.openresponses.org/governance). Updated: 2026, Oct 29. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[17]: 2026, Oct 22. [aaif.io](https://aaif.io/). [Agentic AI Foundation Announces Four New Projects: Agent Skills, Open Responses, OpenEnv, and OpenSandbox](https://aaif.io/news/agentic-ai-foundation-announces-four-new-projects). Updated: 2026, Nov 23. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[18]: 2026, Jan 15. [github.com](https://github.com/). [openresponses/MAINTAINERS.md at main · openresponses/openresponses](https://github.com/openresponses/openresponses/blob/main/MAINTAINERS.md). Updated: 2026, Nov 14. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[19]: 2026, Nov 14. [9io.ai](https://9io.ai/). [Open Responses API: who supports it and when to code against it](https://9io.ai/blog/open-responses-api). Updated: 2026, Nov 29. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[20]: 2026, Oct 23. [bytefwd.com](https://bytefwd.com/). [Open Responses joins AAIF with a new governance charter](https://bytefwd.com/open-responses-aaif-governance-api-compatibility/). Updated: 2026, Dec 02. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[21]: 2026, Aug 21. [github.com](https://github.com/). [\[Project Proposal\] Open Responses · Issue #41 · aaif/ ...](https://github.com/aaif/project-proposals/issues/41). Updated: 2026, Nov 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[22]: 2026, Feb 02. [infoq.com](https://www.infoq.com/). [Open Responses Specification Enables Unified Agentic LLM Workflows](https://www.infoq.com/news/2026/02/openai-open-responses/). Updated: 2026, Dec 02. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[23]: 2026, Jan 15. [github.com](https://github.com/). [openresponses/CONTRIBUTING at main - GitHub](https://github.com/openresponses/openresponses/blob/main/CONTRIBUTING). Updated: 2026, Oct 24. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[24]: 2026, Oct 25. [nerova.ai](https://nerova.ai/). [AAIF Adds Four Agent Projects: What Teams Must Test](https://nerova.ai/news/aaif-agent-skills-open-responses-openenv-opensandbox). Updated: 2026, Nov 16. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[25]: 2026, Oct 24. [newsroom.wyde.org](https://newsroom.wyde.org/). [OpenAI Donates Open Responses to Agentic AI Foundation](https://newsroom.wyde.org/articles/openai-donates-open-responses-llm-api-spec-to-agentic-ai-foundation). Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[26]: 2026, Oct 22. [thenewstack.io](https://thenewstack.io/). [OpenAI donates Open Responses, its spec for a common LLM API, to the Agentic AI Foundation](https://thenewstack.io/openai-donates-open-responses/). Updated: 2026, Nov 17. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[27]: 2026, Oct 26. [martechai.com](https://www.martechai.com/). [OpenAI Donates Open Responses API to Agentic AI Foundation - MartechAI](https://www.martechai.com/ai-news/openai-donates-open-responses-api-to-agentic-ai-foundation-3632.html). Updated: 2026, Dec 02. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[28]: 2026, Oct 22. [reveneau.com](https://reveneau.com/). [OpenAI gave away the API spec developers were already using: Reveneau](https://reveneau.com/ainews/openai-open-responses-aaif-donation-vercel-databricks). Updated: 2026, Oct 24. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[29]: 2026, Oct 23. [aibacon.net](https://aibacon.net/). [Agentic AI Foundation Adds OpenAI's Open Responses and Anthropic's Agent Skills](https://aibacon.net/posts/agentic-ai-foundation-adds-open-responses-agent-skills-openenv-opensandbox-10-projects-280m-skill-installs.html). Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[30]: 2026, Nov 02. [dev.to](https://dev.to/). [What Is Open Responses?](https://dev.to/hassann/what-is-open-responses-gjp). Updated: 2026, Nov 27. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[31]: 2026, Oct 26. [vikasgoyal.github.io](https://vikasgoyal.github.io/). [Open Responses: A Primer on the Open LLM API Specification](https://vikasgoyal.github.io/agentic/openresponses.html). Updated: 2026, Oct 27. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[32]: 2025, Apr 06. [openresponses.masaic.ai](https://openresponses.masaic.ai/). [Model Providers - Open Response API](https://openresponses.masaic.ai/model-providers). Updated: 2025, May 02. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[33]: [daily.dev](https://daily.dev/). [Open Responses - The NEW Standard API for Open Models](https://daily.dev/posts/open-responses---the-new-standard-api-for-open-models-winpxp8qr). Updated: 2026, Oct 24. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[34]: 2026, Oct 23. [i-scoop.eu](https://www.i-scoop.eu/). [Open Responses wants to be the common language of AI models, and OpenAI wrote the dictionary](https://www.i-scoop.eu/open-responses/). Updated: 2026, Dec 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[35]: 2026, Oct 23. [apievangelist.com](https://apievangelist.com/). [Open Responses Gets A Neutral Home, And A Baseline](https://apievangelist.com/2026/10/23/open-responses-gets-a-neutral-home-and-a-baseline/). Updated: 2026, Dec 01. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[36]: 2026, Jan 23. [geeky-gadgets.com](https://www.geeky-gadgets.com/). [Open Responses API : One Standard for Open Models, with Streaming, Tool Choice, Multimodal & More](https://www.geeky-gadgets.com/open-responses-api-multimodal-reasoning-support). Updated: 2026, Oct 31. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[37]: 2026, Aug 06. [portkey.ai](https://portkey.ai/). [Open Responses - Portkey (Prisma AIRS AI Gateway) Docs](https://portkey.ai/docs/product/ai-gateway/responses-api). Updated: 2026, Nov 20. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[38]: [platform.openai.com](https://platform.openai.com/). [Changelog | OpenAI API](https://platform.openai.com/docs/changelog). Updated: 2026, Dec 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[39]: [openai.com](https://openai.com/). [OpenAI Release Notes - Product and platform updates from OpenAI](https://openai.com/products/release-notes/rss.xml). Updated: 2026, Dec 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[40]: 2026, Jan 15. [community.openai.com](https://community.openai.com/). [Open Responses for the Open Source Community - Announcements - OpenAI Developer Community](https://community.openai.com/t/open-responses-for-the-open-source-community/1371770). Updated: 2026, Dec 04. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[41]: 2026, Jan 15. [openai.com](https://www.openai.com/). [Building with the GPT-5 Model Series: A Practical Guide](https://www.openai.com/business/guides-and-resources/a-practical-guide-to-building-with-ai/). Updated: 2026, Nov 10. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[42]: 2026, Jan 20. [community.openai.com](https://community.openai.com/). [Open Responses for the Open Source Community](https://community.openai.com/t/open-responses-for-the-open-source-community/1371770/5). Updated: 2026, Dec 02. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[43]: 2026, Jan 22. [community.openai.com](https://community.openai.com/). [Open Responses for the Open Source Community](https://community.openai.com/t/open-responses-for-the-open-source-community/1371770/7). Updated: 2026, Dec 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[44]: 2026, Jan 15. [openai.com](https://openai.com/). [A Practical Guide to Building AI Agents | OpenAI](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/). Updated: 2026, Dec 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[45]: 2026, Jan 15. [openai.com](https://openai.com/). [Strengthening the US AI supply chain through domestic manufacturing](https://openai.com/index/strengthening-the-us-ai-supply-chain/). Updated: 2026, Nov 30. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[46]: 2026, Dec 02. [help.openai.com](https://help.openai.com/). [ChatGPT release notes | OpenAI Help Center](https://help.openai.com/en/articles/6825453-chatgpt). Updated: 2026, Dec 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[47]: [openai.com](https://openai.com/). [OpenAI News - The OpenAI blog](https://openai.com/news/rss.xml). Updated: 2026, Dec 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[48]: 2026, Jan 15. [openai.com](https://openai.com/). [Investing in Merge Labs | OpenAI](https://openai.com/index/investing-in-merge-labs/). Updated: 2026, Nov 18. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[49]: 2026, Nov 24. [help.openai.com](https://help.openai.com/). [Model Release Notes | OpenAI Help Center](https://help.openai.com/en/articles/9624314-model-). Updated: 2026, Dec 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[50]: [developers.openai.com](https://developers.openai.com/). [Why we built the Responses API | OpenAI Developers](https://developers.openai.com/blog/responses-api?ref=explainx). Updated: 2026, Oct 28. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
