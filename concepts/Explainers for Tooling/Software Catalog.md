---
site_uuid: 99a36fd7-821e-4fd1-9fd4-a111f578a8bb
publish: true
title: Software Catalog
slug: software-catalog
at_semantic_version: 0.0.1.1
tags:
  - Developer-Tools
  - Developer-Experience
  - Lossless-Thinking
  - Software-Development
date_created: 2026-12-04
date_modified: 2026-12-04
for_clients:
  - Laerdal
  - Lossless
  - FullStackVC
  - Edviro
cf_last_run: 2026-12-04T06:15:01.003Z
cf_last_run_model: Perplexity sonar-pro
---

[[concepts/Software Development Lifecycle|Software Development Lifecycle]]
[[concepts/Platform Engineering|Platform Engineering]]
[[Sources/Books/Platform Scale|Platform Scale]]
[[concepts/Platform Mechanisms|Platform Mechanisms]]


# Defining and Describing Software Catalog

![Backstage-style software catalog showing services, owners, APIs, dependencies, and health metadata](https://pyshine.com/assets/img/diagrams/knowledge-catalog/knowledge-catalog-architecture.svg)

_Software catalogs turn an organization’s scattered software estate into a searchable map of what exists, who owns it, and how it fits together._

A software catalog is a centralized registry of software components—such as services, APIs, libraries, pipelines, and infrastructure—enriched with ownership, documentation, dependency, and health metadata. [^zi916b] [^97esvv] [^4dfkrm] It is commonly used within an internal developer portal to improve discoverability, support self-service, document architecture, and make engineering standards visible. [^97esvv] [^lnr1bk] The concept matters most in organizations whose software estate has become too distributed for informal knowledge or isolated repositories to provide reliable context. [^zi916b] [^97esvv]

```mermaid
flowchart TD
    A["Software catalog"]
    B["Services"]
    C["APIs"]
    D["Libraries"]
    E["Infrastructure"]
    F["Ownership"]
    G["Dependencies"]
    H["Documentation"]
    I["Health and standards"]
    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
```

## Uses in Context

- **Discoverability:** Teams use a catalog as a “centralized system” for finding software projects and understanding their place in the organization. [^4dfkrm]
- **Ownership:** Catalog records identify the responsible team for a component, helping engineers determine whom to contact and helping platform teams enforce accountability. [^bp0fap] [^zi916b]
- **Dependency mapping:** Catalogs represent relationships among services, APIs, libraries, and infrastructure so teams can assess impact and architectural context. [^zi916b] [^97esvv]
- **Developer self-service:** Internal developer portals combine catalogs with documentation, templates, and workflows so developers can create or operate software without switching among many tools. [^97esvv] [^lnr1bk]
- **Engineering standards:** Products such as Cortex and OpsLevel extend catalog records with scorecards, maturity levels, and service standards. [^97esvv] [^esh2dd]
- **Platform governance:** Catalog data can support ownership checks, documentation requirements, health indicators, and production-readiness campaigns. [^k9uv6m] [^44lajj]

## History of Use

## Origins

- The modern software-catalog usage is closely associated with Backstage, a developer portal originally created at Spotify; Backstage’s catalog was designed to track ownership and metadata across an organization’s software ecosystem. [^bp0fap] [^4dfkrm]
- In Backstage terminology, the catalog is “an organization’s portfolio of software products,” while the broader software-catalog concept is a centralized system tracking ownership and metadata for software components. [^4dfkrm]
- The concept emerged from the practical needs of platform engineering and developer-experience teams managing many services, rather than from a single canonical academic definition; later commercial tools adopted and expanded the model. [^bp0fap] [^97esvv] [^4dfkrm]

## Evolution

- **Spotify and Backstage era:** Backstage popularized the catalog as a core part of an internal developer portal, pairing software metadata with a user interface, documentation, plugins, and scaffolding. [^lnr1bk] [^4dfkrm]
- **Open-source platform era:** Backstage’s open-source model made the catalog extensible through plugins and integrations, allowing organizations to connect repositories, deployment systems, APIs, and operational data. [^lnr1bk] [^4dfkrm]
- **Commercial platform era:** Products such as Port, Cortex, and OpsLevel broadened the catalog into configurable internal developer platforms with visual modeling, service scorecards, maturity tracking, and self-service workflows. [^97esvv] [^k5il8l] [^esh2dd]

## Best Real-World Examples

- [Backstage](https://backstage.io/) — an open-source developer portal whose catalog centralizes software ownership and metadata. [^lnr1bk] [^4dfkrm]
- [Port](https://www.getport.io/) — a configurable internal developer platform that models software catalogs and connects them to self-service actions. [^k5il8l] [^k9uv6m]
- [Cortex](https://www.cortex.io/) — a service-catalog platform focused on engineering standards, scorecards, and service health. [^97esvv] [^esh2dd]
- [OpsLevel](https://www.opslevel.com/) — a catalog-oriented developer portal emphasizing service ownership, maturity tracking, and self-service. [^97esvv] [^esh2dd]
- [Roadie](https://roadie.io/) — a managed Backstage offering intended to reduce the infrastructure and maintenance burden of operating an internal portal. [^97esvv] [^0ajnpz]
- [Atlassian Compass](https://www.atlassian.com/software/compass) — a commercial developer-experience platform with a service catalog integrated into the Atlassian ecosystem. [^97esvv]
- [CNCF Backstage glossary](https://contribute.cncf.io/techdocs/analyses/2023/backstage/glossary/) — a reference model describing the catalog as a centralized system for tracking ownership and metadata across software components. [^4dfkrm]

## Case Studies

Spotify’s Backstage represents the foundational practitioner case for the modern software catalog. Spotify created Backstage as a developer portal, and the catalog became its organizing layer for software ownership, metadata, documentation, and related developer workflows. [^lnr1bk] [^4dfkrm] The approach changed the catalog from a passive inventory into an operational interface for engineering teams: developers could discover services, identify owners, and access surrounding platform capabilities from one place. [^bp0fap] [^lnr1bk] The case shows that the catalog’s value comes less from listing assets than from connecting each asset to the people, documentation, and workflows needed to operate it.

Backstage’s open-source release extended that model beyond its originating organization. The platform’s plugin ecosystem and catalog architecture allow organizations to integrate repositories, APIs, infrastructure, and other engineering systems into a common portal. [^lnr1bk] [^4dfkrm] This changed the software catalog from a company-specific internal tool into a reusable platform pattern adopted by engineering organizations with different technology stacks. [^97esvv] [^lnr1bk] It also illustrates how an open-source community can popularize a business and technology practice that commercial products later package and simplify.

Port, Cortex, and OpsLevel represent the next phase: specialized commercial platforms that treat the catalog as a control surface for engineering quality and self-service. [^97esvv] [^k5il8l] [^esh2dd] Port emphasizes configurable data models and visual workflows, while Cortex and OpsLevel emphasize standards, scorecards, maturity, ownership, and service health. [^97esvv] [^k5il8l] [^esh2dd] The change is substantive: the catalog no longer merely answers “what do we have?” but also helps answer “who owns it?”, “does it meet organizational standards?”, and “what action should happen next?” [^zi916b] [^k5il8l] [^esh2dd] This case demonstrates the broader evolution of software catalogs from inventories into governance and developer-productivity systems.


***

# Sources

[^bp0fap]: 2026, Jan 12. [developers.redhat.com](https://developers.redhat.com/). [Red Hat Developer Hub background and concepts](https://developers.redhat.com/articles/2026/01/12/red-hat-developer-hub-background-and-concepts). Updated: 2026, Dec 02. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^zi916b]: 2026, Sep 07. [cycloid.io](https://www.cycloid.io/). [Software Catalog: What It Is, What It Must Include, and Which ...](https://www.cycloid.io/blog/software-catalog-what-it-is-what-it-must-include-and-which-software-to-choose-2026/). Updated: 2026, Nov 27. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^97esvv]: 2026, Jan 01. [devopsschool.org](https://www.devopsschool.org/). [Top 10 Internal Developer Portal (2026) — Compared with Pros & Cons | DevOpsSchool.org](https://www.devopsschool.org/tools/internal-developer-portal/). Updated: 2026, Oct 07. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^lnr1bk]: 2026, Jan 01. [devopsschool.org](https://www.devopsschool.org/). [Top 10 Platform Engineering Tools (2026) — Compared with Pros & Cons | DevOpsSchool.org](https://www.devopsschool.org/tools/platform-engineering-tools/). Updated: 2026, Oct 21. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^k5il8l]: 2026, Feb 26. [lucaberton.com](https://lucaberton.com/). [Best Internal Developer Platforms (IDP) Compared: 2026 Guide](https://lucaberton.com/blog/internal-developer-platforms-2026/). Updated: 2026, Dec 01. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^k9uv6m]: [parse.gl](https://parse.gl/). [Platform engineering toolkit for service catalogs](https://parse.gl/topics/platform-engineering-toolkit-for-service-catalogs). Updated: 2026, Dec 01. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^esh2dd]: 2026, Dec 02. [zairalabs.ai](https://zairalabs.ai/). [Developer Portals Compared (2026)](https://zairalabs.ai/guide/guides/developer-portal-compared/). Updated: 2026, Dec 03. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^0ajnpz]: [vibereference.com](https://www.vibereference.com/). [Internal Developer Platforms (IDPs): Backstage, Port, Cortex, OpsLevel, Roadie, Humanitec, Mia-Platform](https://www.vibereference.com/devops-and-tools/internal-developer-platforms). Updated: 2026, Oct 08. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^44lajj]: 2026, Feb 01. [tasrieit.com](https://tasrieit.com/). [Best Cloud-Native Platforms for Developers: We Evaluated 15 IDPs (2026) | Tasrie IT Services](https://tasrieit.com/blog/best-cloud-native-platform-developers-2026). Updated: 2026, Oct 27. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
[^4dfkrm]: [contribute.cncf.io](https://contribute.cncf.io/). [Backstage Glossary | CNCF Contributors](https://contribute.cncf.io/techdocs/analyses/2023/backstage/glossary/). Updated: 2026, Oct 08. Generated: 2026, Dec 04. [Perplexity](https://www.perplexity.ai/) API response.
