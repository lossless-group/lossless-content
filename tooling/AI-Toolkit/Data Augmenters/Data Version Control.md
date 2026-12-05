---
url: https://dvc.org/
date_created: 2026-12-03
date_modified: 2026-12-04
og_title: Home – DVC
og_description: Open-source version control system for Data Science and Machine Learning projects. Git-like experience to organize your data, models, and experiments.
og_image: https://dvc.org/wp-content/uploads/2026/09/Sandeep-Raveesh.webp
og_favicon: https://dvc.org/wp-content/uploads/2025/10/elementor/thumbs/dvc-logo.svg
og_site_name: DVC
og_type: website
authors:
  - Jeny De Figueiredo
og_last_fetch: 2026-12-03T19:53:04.807Z
tags:
  - Machine-Learning
  - AI-Readiness
  - Data-Science
  - Version-Control
  - Data-Pipelines
aliases:
  - Data Version Control
  - DVC
cf_last_run: 2026-12-04T01:02:21.314Z
cf_last_run_model: Perplexity sonar-pro
---

## Value Proposition & Features

Data Version Control (DVC) is an open-source, Git-oriented toolkit for versioning datasets, machine-learning models, pipelines, and experiments. Its workflow keeps large data artifacts outside ordinary Git history while preserving reproducible references and collaboration workflows.[10]

- **Data and model versioning:** Tracks large files and directories through DVC metadata while storing the underlying artifacts in configurable remote storage.[10]
- **Remote storage:** Supports user-provided storage locations for synchronizing, sharing, and backing up dataset and model versions.[10]
- **Pipeline management:** Connects data-processing and training stages so projects can be reproduced and rerun consistently.[2]
- **Experiment management:** Saves experiment variants as custom Git references linked to a baseline commit rather than placing them in the regular Git tree.[7]
- **Metrics, plots, and parameters:** Tracks structured experiment outputs, including YAML, JSON, and CSV-based parameters, metrics, and plots.[7]
- **Model registry:** Supports tracking models and datasets as project artifacts and managing models through a registry.[7]
- **IDE integration:** DVC experiments can be used from VS Code, extending the workflow beyond the command line.[7]

DVC’s architecture separates code history from large data artifacts: Git stores project metadata and references, while DVC remotes hold the corresponding data and model objects.[10] The system is storage-agnostic rather than tied to a proprietary backend, allowing teams to bring their own supported storage platform.[10]

Its experiment layer builds on Git concepts: experiments are custom references under `.git/refs/exps`, retain a relationship to the current Git `HEAD`, and can be queued, compared, and shared.[7] This makes DVC a natural complement to [[Tooling/AI-Toolkit/AI Infrastructure/Oxen AI|Oxen AI]] when a workflow needs both Git-oriented artifact versioning and broader data/ML tooling.

## Screenshots

No three official screenshots were identified in the retrieved results.

## Product Roadmap / Announcements

As of March 8, 2025, no reliably dated public roadmap item or product announcement from the preceding six months was identified in the retrieved results.

## Recent Developments

No reliable source in the retrieved results documented a qualifying development from the past 90 days.

# History and Origin Story

The retrieved results establish DVC’s evolution toward a broader “DVC 3.0 Stack” beyond the command line, including web and IDE-oriented tooling, and document later work around scalable workflows, SLURM, Ray, Git LFS integration, and VS Code experimentation.[1][2] No reliable source in the retrieved results identified the founders, founding date, or a complete origin story.

## Fundraising History

No reliable funding-round source was found in the retrieved results.

| Round | Date | Amount | Lead investor |
|---|---|---:|---|
| Total | — | Not reliably reported | — |

## Notable Team Members

No reliable source in the retrieved results identified founders or notable leadership.

# Market Sizing

## Category, Market Size, and Category Growth

DVC fits the categories of open-source machine-learning tooling, data and model versioning, experiment management, and reproducible ML pipelines.[7][10] No reliable market-size or category-growth estimate was found in the retrieved results.

## Pricing

No public DVC product pricing was identified in the retrieved results. DVC’s documentation describes customer-managed remote storage rather than a mandatory DVC-hosted storage service.[10]

## Revenue Trajectory Estimates

No reliable revenue or ARR estimate was found in the retrieved results.

# Competitive Landscape

## Who it's for, who it's not for

DVC is suited to data-science and ML teams that need Git-like versioning for large datasets and models, reproducible pipelines, experiment comparison, and storage shared across machines or collaborators.[7][10]

It is less suited to organizations seeking a fully managed, proprietary data-versioning platform or direct Git-like versioning over petabyte-scale data lakes and lakehouses; DVC’s documentation specifically points those storage-centered use cases toward lakeFS.[10]

## Viable Alternatives

- **lakeFS:** A stronger fit when Git-like versioning must operate directly on petabyte-scale object storage, data lakes, or lakehouses.[10]
- **Git LFS:** An alternative for large-file handling within Git-oriented workflows; DVC documents integration with Git LFS.[2]
- **MLflow:** A complementary alternative for experiment tracking and model-management workflows; the retrieved results mention an end-to-end lineage workflow combining MLflow and DVC.[6]
- **Ray:** A complementary option for scalable and distributed ML execution rather than a direct replacement for DVC’s versioning layer.[2]

## Competitor Table

| Competitor | Description |
|---|---|
| [lakeFS](https://lakefs.io/) | Provides Git-like data versioning directly on object storage, data lakes, and lakehouses; DVC documentation identifies it for petabyte-scale storage-centered use cases.[10] |
| [Git LFS](https://git-lfs.com/) | Extends Git workflows for large files and can be integrated with DVC projects.[2] |
| [MLflow](https://mlflow.org/) | Provides experiment and model-management capabilities that can be combined with DVC for lineage workflows.[6] |
| [Ray](https://www.ray.io/) | Supports distributed ML workflows and can be integrated with DVC for scalable pipeline execution.[2] |


***

# Sources

[1]: [dvc.org](https://dvc.org/). [DVC Archives – DVC](https://dvc.org/blog/tags/dvc/?e-page-a30aed7=3). Updated: 2026, Nov 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[2]: [dvc.org](https://dvc.org/). [DVC Archives – DVC](https://dvc.org/blog/tags/dvc/?e-page-a30aed7=2). Updated: 2026, Nov 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[3]: 2026, Nov 25. [learn.dvc.org](https://learn.dvc.org/). [Reproducible Machine Learning with DVC](https://learn.dvc.org/course/reproducible-ml-with-dvc). Updated: 2026, Nov 27. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[4]: 2026, Nov 24. [discuss.dvc.org](https://discuss.dvc.org/). [Curious how you all keep track of training data versions across machines?](https://discuss.dvc.org/t/curious-how-you-all-keep-track-of-training-data-versions-across-machines/2756). Updated: 2026, Dec 02. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[5]: 2026, Nov 17. [discuss.dvc.org](https://discuss.dvc.org/). [Tracking agent runs with DVC while the California/OpenAI lawsuit plays out?](https://discuss.dvc.org/t/tracking-agent-runs-with-dvc-while-the-california-openai-lawsuit-plays-out/2747). Updated: 2026, Nov 30. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[6]: [dvc.org](https://dvc.org/). [AI Environments Archives – DVC](https://dvc.org/blog/tags/ai-environments/). Updated: 2026, Nov 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[7]: [s.dvc.org](https://s.dvc.org/). [Experiment Management | Data Version Control · DVC](https://s.dvc.org/user-guide/experiment-management). Updated: 2026, Nov 12. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[8]: 2026, Nov 19. [discuss.dvc.org](https://discuss.dvc.org/). [Using Claude's read-only bank linking with data versioning?](https://discuss.dvc.org/t/using-claudes-read-only-bank-linking-with-data-versioning/2750). Updated: 2026, Dec 01. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[9]: [dvc.org](https://dvc.org/). [CML Archives – DVC](https://dvc.org/blog/tags/cml/?e-page-a30aed7=6). Updated: 2026, Nov 06. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[10]: [doc.dvc.org](https://doc.dvc.org/). [Remote Storage](https://doc.dvc.org/user-guide/data-management/remote-storage?ref=revisit.tech). Updated: 2026, Nov 08. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
