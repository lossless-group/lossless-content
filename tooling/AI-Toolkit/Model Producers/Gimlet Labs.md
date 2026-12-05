---
date_created: 2026-12-03
date_modified: 2026-12-03
url: https://gimletlabs.ai/
og_title: Gimlet Labs
og_description: Gimlet Labs is an applied research lab focused on building high performance AI systems.
og_image: https://gimletlabs.ai/og-image.png
og_favicon: https://gimletlabs.ai/shared-assets/favicon-adaptive.svg
og_site_name: Gimlet Labs
og_type: website
og_last_fetch: 2026-12-03T20:01:21.682Z
tags:
  - AI-Research-Labs
  - Hardware-for-AI
  - AI-Toolkit
for_clients:
  - Laerdal
cf_last_run: 2026-12-03T20:02:39.969Z
cf_last_run_model: Perplexity sonar-pro
cf_retrieved_source_count: 4
cf_last_run_retrieval: 2026-12-03T20:02:39.969Z
---

[[Vocabulary/High‑Performance Computing|High‑Performance Computing]]


https://youtu.be/5cLSqc4i3WY?is=axvg7sNBT8dObJT4

## Value Proposition & Features

Gimlet Labs is an applied research and infrastructure company building a **multi-silicon inference cloud** that combines heterogeneous AI hardware with software that partitions workloads and maps each stage to suitable accelerators. [^E1] Its objective is faster, more efficient, and more economical inference for foundation-model developers, hyperscalers, and AI-native companies. [^doe4g5]

- **Heterogeneous hardware orchestration:** Runs inference across [[Vocabulary/Graphics Processing Units|GPUs]] and specialized accelerators rather than assuming one architecture is optimal for every workload. [^ok7k92] [^tpdr3k]
- **Workload partitioning:** Separates inference stages and assigns them to hardware suited to their latency, throughput, memory, or energy requirements. [^doe4g5] [^tpdr3k]
- **Inference runtime:** Schedules requests, manages parallelism, and orchestrates KV-cache movement across devices. [^ok7k92]
- **[[Tooling/AI-Toolkit/AI Programming Frameworks/PyTorch|PyTorch]] model support:** Supports models expressible in PyTorch. [^ok7k92]
- **Kernel optimization:** Uses pre-generated and JIT-compiled kernels, with agentic systems intended to optimize them continuously. [^ok7k92] [^1ks237]
- **Runtime telemetry:** Profiles deployed models and feeds operational data into optimization systems. [^ok7k92]
- **Speculative-decoding optimization:** Gimlet Cloud can disaggregate draft-model prefill and decode across separate devices. [^hfj8zv]
- **Hardware partnerships:** Works with hardware vendors to support additional accelerator architectures. [^ok7k92]

## Screenshots

No three official product screenshots were identified in the available sources.

## Product Roadmap / Announcements

As of December 3, 2026,

- **December 1, 2026 — Hardware partnerships and heterogeneous inference:** Gimlet described work to orchestrate inference across different architectures and develop hardware partnerships for production deployment. [^tpdr3k]
- **November 19, 2026 — Agentic kernel generation:** Gimlet outlined production-readiness criteria for generated kernels, including capability relative to hardware limits, numerical correctness, and deployment-shape coverage. [^1ks237]
- **November 10, 2026 — Disaggregated speculative decoding:** Gimlet reported testing configurations that separate draft-model prefill and decode across devices to improve interactivity and energy efficiency. [^hfj8zv]
- **November 3, 2026 — Recursive self-optimization:** Gimlet announced a longer-term architecture in which agents use runtime telemetry to rewrite and optimize the inference stack for changing workloads and hardware. [^ok7k92]

## Recent Developments

Gimlet’s recent public work centers on extending its heterogeneous inference cloud into a self-optimizing system that can generate kernels, re-architect runtime components, and adapt to new accelerator types. [^ok7k92] [^1ks237] The company is also expanding its physical infrastructure and recruiting data-center operations staff as it develops a production neocloud. [^doe4g5] [^vpl1q8]

## History and Origin Story

Public sources indicate that Gimlet emerged from stealth in October 2025 with an announced $12 million seed round and reported eight-figure revenue, positioning itself around agentic-AI workload execution and additional compute capacity. [^F3] Its subsequent development has focused on turning heterogeneous-hardware research into Gimlet Cloud, a production inference platform for frontier-model and AI-native customers. [^E1] [^doe4g5]

## Fundraising History

```json
{
  "rounds": [
    {
      "id": "gimlet:series_b:2026-09-04",
      "url": "https://fireround.dev/companies/gimlet",
      "company": {
        "name": "Gimlet Labs",
        "domain": "gimletlabs.ai",
        "website": "https://gimletlabs.ai",
        "description": "Runs a disaggregated AI inference cloud that spreads workloads across heterogeneous hardware to deliver fast, high-throughput inference.",
        "sector": "ai infrastructure",
        "headquarters": "San Francisco"
      },
      "stage": "series_b",
      "stage_as_written": "Series B",
      "amount": {
        "usd_millions": 300,
        "as_written": "$300M",
        "currency": "USD"
      },
      "valuation": "$3 billion",
      "valuation_disclosed": true,
      "total_as_written": "$300 million",
      "announced_on": "2026-09-04",
      "date_precision": "day",
      "certainty": "announced",
      "verified": true,
      "provisional": false,
      "earlier_round": false,
      "is_extension": false,
      "lead_investors": [
        "Andreessen Horowitz"
      ],
      "other_investors": [
        "645 Ventures",
        "Arm Holdings",
        "Eclipse Capital",
        "Emergence",
        "Factory",
        "Hudson River Trading",
        "M12",
        "Menlo Ventures",
        "OnePrime Capital",
        "Prosperity7 Ventures",
        "QuantumLight Capital",
        "Samsung Ventures",
        "Sapphire Ventures",
        "Tiger Global Management",
        "Triatomic",
        "Wing Ventures",
        "XTX Markets"
      ],
      "evidence": "Gimlet Labs valuation hit $3 billion as the two-year-old AI startup raised $300 million in a Series B led by Andreessen Horowitz, the company announced Friday.",
      "primary_source": {
        "url": "https://gimletlabs.ai/blog/announcing-series-b",
        "kind": "company"
      },
      "sources": [
        {
          "url": "https://gimletlabs.ai/blog/announcing-series-b",
          "title": "Announcing Gimlet Labs’ Series B",
          "publisher": "gimletlabs.ai",
          "published": "2026-09-04"
        },
        {
          "url": "https://www.globenewswire.com/news-release/2026/09/04/3356707/0/en/now-valued-at-3-billion-gimlet-labs-raises-300-million-in-series-b-led-by-andreessen-horowitz-for-industry-s-first-multi-silicon-inference-cloud-for-agentic-ai.html",
          "title": null,
          "publisher": "globenewswire.com",
          "published": "2026-09-04"
        },
        {
          "url": "https://siliconangle.com/2026/09/04/gimlet-labs-nabs-300m-for-its-disaggregated-inference-platform",
          "title": "Gimlet labs nabs 300M for its disaggregated inference platform",
          "publisher": "siliconangle.com",
          "published": "2026-09-04"
        }
      ],
      "source_count": 7,
      "trending": null,
      "previous_rounds": [
        {
          "id": "gimlet:series_a:2026-03-23",
          "stage": "series_a",
          "stage_as_written": "Series A",
          "amount": {
            "usd_millions": 80,
            "as_written": "$80 million"
          },
          "announced_on": "2026-03-23",
          "lead_investors": [
            "Menlo Ventures"
          ],
          "url": "https://www.globenewswire.com/news-release/2026/03/23/3260653/0/en/ai-inference-software-innovator-gimlet-labs-ushers-in-new-era-of-breakthrough-ai-performance-for-frontier-labs-and-leading-ai-companies-with-80-million-in-series-a-funding-led-by-m.html"
        },
        {
          "id": "gimlet:seed:2025-10-22",
          "stage": "seed",
          "stage_as_written": "seed round",
          "amount": {
            "usd_millions": 12,
            "as_written": "$12 million"
          },
          "announced_on": "2025-10-22",
          "lead_investors": [
            "Factory"
          ],
          "url": "https://www.globenewswire.com/news-release/2025/10/22/3171079/0/en/gimlet-labs-emerges-from-stealth-with-8-figure-revenues-fundamentally-shifting-the-paradigm-in-how-agentic-ai-workloads-are-run-and-opening-up-new-compute-capacity.html"
        }
      ]
    },
    {
      "id": "gimlet:series_a:2026-03-23",
      "url": "https://fireround.dev/companies/gimlet",
      "company": {
        "name": "Gimlet Labs",
        "domain": "gimletlabs.ai",
        "website": "https://gimletlabs.ai",
        "description": "Runs a disaggregated AI inference cloud that spreads workloads across heterogeneous hardware to deliver fast, high-throughput inference.",
        "sector": "ai infrastructure",
        "headquarters": "San Francisco"
      },
      "stage": "series_a",
      "stage_as_written": "Series A",
      "amount": {
        "usd_millions": 80,
        "as_written": "$80 million",
        "currency": "USD"
      },
      "valuation": null,
      "valuation_disclosed": null,
      "total_as_written": "$92 million",
      "announced_on": "2026-03-23",
      "date_precision": "day",
      "certainty": "announced",
      "verified": true,
      "provisional": false,
      "earlier_round": true,
      "is_extension": false,
      "lead_investors": [
        "Menlo Ventures"
      ],
      "other_investors": [
        "Eclipse Capital",
        "Factory",
        "Prosperity7 Ventures",
        "Triatomic"
      ],
      "evidence": "Today Gimlet Labs also announced that it has raised an $80 million Series A round, bringing the total raised to $92 million.",
      "primary_source": {
        "url": "https://www.globenewswire.com/news-release/2026/03/23/3260653/0/en/ai-inference-software-innovator-gimlet-labs-ushers-in-new-era-of-breakthrough-ai-performance-for-frontier-labs-and-leading-ai-companies-with-80-million-in-series-a-funding-led-by-m.html",
        "kind": "wire"
      },
      "sources": [
        {
          "url": "https://www.globenewswire.com/news-release/2026/03/23/3260653/0/en/ai-inference-software-innovator-gimlet-labs-ushers-in-new-era-of-breakthrough-ai-performance-for-frontier-labs-and-leading-ai-companies-with-80-million-in-series-a-funding-led-by-m.html",
          "title": "AI Inference Software Innovator Gimlet Labs Ushers in New Era of Breakthrough AI Performance for Frontier Labs and Leading AI Companies With $80 Million in Series A Funding Led by Menlo Ventures",
          "publisher": "globenewswire.com",
          "published": "2026-03-23"
        },
        {
          "url": "https://www.globenewswire.com/news-release/2026/03/23/3260653/0/en/ai-inference-software-innovator-gimlet-labs-ushers-in-new-era-of-breakthrough-ai-performance-for-frontier-labs-and-leading-ai-companies-with-80-million-in-series-a-funding-led-by-menlo-ventures.html",
          "title": "AI Inference Software Innovator Gimlet Labs Ushers in New Era of Breakthrough AI Performance for Frontier Labs and Leading AI Companies With $80 Million in Series A Funding Led by Menlo Ventures",
          "publisher": "globenewswire.com",
          "published": null
        }
      ],
      "source_count": 2,
      "trending": null,
      "previous_rounds": [
        {
          "id": "gimlet:seed:2025-10-22",
          "stage": "seed",
          "stage_as_written": "seed round",
          "amount": {
            "usd_millions": 12,
            "as_written": "$12 million"
          },
          "announced_on": "2025-10-22",
          "lead_investors": [
            "Factory"
          ],
          "url": "https://www.globenewswire.com/news-release/2025/10/22/3171079/0/en/gimlet-labs-emerges-from-stealth-with-8-figure-revenues-fundamentally-shifting-the-paradigm-in-how-agentic-ai-workloads-are-run-and-opening-up-new-compute-capacity.html"
        }
      ]
    },
    {
      "id": "gimlet:seed:2025-10-22",
      "url": "https://fireround.dev/companies/gimlet",
      "company": {
        "name": "Gimlet Labs",
        "domain": "gimletlabs.ai",
        "website": "https://gimletlabs.ai",
        "description": "Runs a disaggregated AI inference cloud that spreads workloads across heterogeneous hardware to deliver fast, high-throughput inference.",
        "sector": "ai infrastructure",
        "headquarters": "San Francisco"
      },
      "stage": "seed",
      "stage_as_written": "seed round",
      "amount": {
        "usd_millions": 12,
        "as_written": "$12 million",
        "currency": "USD"
      },
      "valuation": null,
      "valuation_disclosed": null,
      "total_as_written": null,
      "announced_on": "2025-10-22",
      "date_precision": "day",
      "certainty": "announced",
      "verified": true,
      "provisional": false,
      "earlier_round": true,
      "is_extension": false,
      "lead_investors": [
        "Factory"
      ],
      "other_investors": [
        "Akshay Kothari",
        "Amarjit Gill",
        "Dylan Field",
        "Jon Feiber",
        "Lip-Bu Tan",
        "Nick McKeown",
        "Raghu Raghuram"
      ],
      "evidence": "Today Gimlet Labs also announced that it raised a $12 million seed round led by Factory.",
      "primary_source": {
        "url": "https://www.globenewswire.com/news-release/2025/10/22/3171079/0/en/gimlet-labs-emerges-from-stealth-with-8-figure-revenues-fundamentally-shifting-the-paradigm-in-how-agentic-ai-workloads-are-run-and-opening-up-new-compute-capacity.html",
        "kind": "wire"
      },
      "sources": [
        {
          "url": "https://www.globenewswire.com/news-release/2025/10/22/3171079/0/en/gimlet-labs-emerges-from-stealth-with-8-figure-revenues-fundamentally-shifting-the-paradigm-in-how-agentic-ai-workloads-are-run-and-opening-up-new-compute-capacity.html",
          "title": "Gimlet Labs Emerges from Stealth with 8-Figure Revenues, Fundamentally Shifting the Paradigm in How Agentic AI Workloads Are Run and Opening Up New Compute Capacity",
          "publisher": "globenewswire.com",
          "published": "2025-10-22"
        },
        {
          "url": "https://siliconangle.com/2025/10/22/gimlet-labs-launches-12m-port-ai-agents-across-chips",
          "title": "Gimlet labs launches 12M port ai agents across chips",
          "publisher": "siliconangle.com",
          "published": "2025-10-22"
        }
      ],
      "source_count": 2,
      "trending": null,
      "previous_rounds": []
    }
  ]
}
```

| Round | Date | Amount | Lead investor |
|---|---:|---:|---|
| Seed | October 22, 2025 | $12 million | Factory |
| Series A | March 23, 2026 | $80 million | Menlo Ventures |
| Series B | September 4, 2026 | $300 million | Andreessen Horowitz |
| **Total** |  | **$392 million** | **Reported total** |

[^F3]  
[^F2]  
[^F1]  
[^E1]  

645 Ventures  
Akshay Kothari  
Amarjit Gill  
[[vertical-toolkits/Alternatives/Venture-Capital-Firms/Andreessen Horowitz|Andreessen Horowitz]]  
Arm Holdings  
Dylan Field  
Eclipse Capital  
Emergence  
Factory  
Hudson River Trading  
Jon Feiber  
Lip-Bu Tan  
M12  
[[vertical-toolkits/Alternatives/Venture-Capital-Firms/Menlo Ventures|Menlo Ventures]]  
Nick McKeown  
OnePrime Capital  
Prosperity7 Ventures  
QuantumLight Capital  
Raghu Raghuram  
[[vertical-toolkits/Alternatives/Venture-Capital-Firms/Samsung Ventures|Samsung Ventures]]  
Sapphire Ventures  
[[vertical-toolkits/Alternatives/Venture-Capital-Firms/Tiger Global|Tiger Global]] Management  
Triatomic  
Wing Ventures  
XTX Markets  

## Notable Team Members

Fred Kjolstad joined Gimlet Labs as Chief Scientist; he is described as a Stanford computer-science professor, director of the Stanford Center for Portable Accelerated Learning, and a compiler researcher. [^ok7k92]

Jon Tait leads hardware-partnership work, focusing on collaboration with accelerator vendors and bringing heterogeneous architectures into production inference systems. [^tpdr3k]

## Market Sizing

### Category, Market Size, and Category Growth

Gimlet operates across **AI inference infrastructure**, **neocloud services**, and **heterogeneous accelerator software**. The available sources describe the product and target customers but do not provide a reliable third-party estimate of the addressable market or category growth.

## Pricing

| Pricing tier | Price |
|---|---|
| Gimlet Cloud | No public pricing |

## Revenue Trajectory Estimates

Gimlet’s October 2025 emergence announcement reported **eight-figure revenue**, but the available source does not provide a more precise figure or ARR. [^F3]

## Competitive Landscape

### Who it's for, who it's not for

Gimlet is aimed at foundation-model labs, hyperscalers, and AI-native companies that need production-scale inference across multiple hardware types. [^doe4g5] It is especially relevant to teams optimizing latency, throughput, energy efficiency, or accelerator utilization across diverse deployment environments. [^tpdr3k] [^hfj8zv]

It is not positioned as a general-purpose cloud for ordinary application hosting, nor as a consumer-facing model product; its public materials focus on infrastructure, runtime systems, hardware partnerships, and data-center deployment. [^ok7k92] [^doe4g5]

### Viable Alternatives

- **NVIDIA NIM:** A vertically integrated alternative for deploying optimized AI inference primarily across NVIDIA’s ecosystem.
- **AWS Neuron:** A cloud software stack for running models on AWS Inferentia and Trainium.
- **Google Cloud TPU:** A hyperscaler-native alternative using Google’s TPU infrastructure.
- **vLLM:** An open-source inference engine suited to teams operating their own GPU infrastructure.
- **Cerebras Inference:** A specialized inference service built around Cerebras wafer-scale hardware.

### Competitor Table

| Competitor | Description |
|---|---|
| [NVIDIA NIM](https://www.nvidia.com/en-us/ai Enterprise/) | Packaged inference software optimized for NVIDIA GPUs and enterprise deployment. |
| [AWS Neuron](https://aws.amazon.com/machine-learning/neuron/) | AWS SDK and compiler/runtime stack for Inferentia and Trainium accelerators. |
| [Google Cloud TPU](https://cloud.google.com/tpu) | Google’s specialized AI-accelerator cloud infrastructure for training and inference. |
| [vLLM](https://vllm.ai/) | Open-source high-throughput LLM serving software commonly deployed on GPU fleets. |
| [Cerebras Inference](https://www.cerebras.ai/inference) | Hosted inference service using Cerebras’ specialized wafer-scale systems. |


***

# Sources

[^ok7k92]: 2026, Nov 03. [gimletlabs.ai](https://gimletlabs.ai/). [Recursive Self-Optimization at Gimlet](https://gimletlabs.ai/blog/recursive-self-optimization). Updated: 2026, Dec 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[^doe4g5]: 2026, Nov 03. [gimletlabs.ai](https://gimletlabs.ai/). [Gimlet Labs](https://gimletlabs.ai/join_us/a6e42aa0-acbd-4a67-ae07-e6867e1a6531). Updated: 2026, Nov 09. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[^vpl1q8]: 2026, Nov 23. [gimletlabs.ai](https://gimletlabs.ai/). [Data Center Technician | Careers | Gimlet Labs](https://gimletlabs.ai/join_us/3e43d9c8-7e22-47a5-98c4-6e384e2e4ed8). Updated: 2026, Dec 02. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[4]: 2026, Dec 02. [gimletlabs.ai](https://gimletlabs.ai/). [Senior Data Center Technician](https://gimletlabs.ai/join_us/3d163f33-db0f-420a-8126-d3e54bfeaaee). Updated: 2026, Dec 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[^1ks237]: 2026, Nov 19. [gimletlabs.ai](https://gimletlabs.ai/). [Beyond Speedups: Evaluating Production Readiness in Agentic Kernel Generation](https://gimletlabs.ai/blog/beyond-speedups-agentic-kernel-generation). Updated: 2026, Dec 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[^tpdr3k]: 2026, Dec 01. [gimletlabs.ai](https://gimletlabs.ai/). [More Tokens, Not Just More Megawatts](https://gimletlabs.ai/blog/more-tokens-not-just-more-megawatts). Updated: 2026, Dec 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.
[^hfj8zv]: 2026, Nov 10. [gimletlabs.ai](https://gimletlabs.ai/). [Disaggregating the Disaggregated Model | Gimlet Blog](https://gimletlabs.ai/blog/draft-model-disaggregation). Updated: 2026, Dec 03. Generated: 2026, Dec 03. [Perplexity](https://www.perplexity.ai/) API response.

## Sources (retrieved)

[^F1]: 2026, Sep 04. [Gimlet Labs](https://gimletlabs.ai/). [Announcing Gimlet Labs’ Series B](https://gimletlabs.ai/blog/announcing-series-b). Generated: 2026, Dec 03. [Fireround](https://fireround.dev) API response.
[^F2]: 2026, Mar 23. [GlobeNewswire](https://www.globenewswire.com/). [AI Inference Software Innovator Gimlet Labs Ushers in New Era of Breakthrough AI Performance for Frontier Labs and Leading AI Companies With $80 Million in Series A Funding Led by Menlo Ventures](https://www.globenewswire.com/news-release/2026/03/23/3260653/0/en/ai-inference-software-innovator-gimlet-labs-ushers-in-new-era-of-breakthrough-ai-performance-for-frontier-labs-and-leading-ai-companies-with-80-million-in-series-a-funding-led-by-m.html). Generated: 2026, Dec 03. [Fireround](https://fireround.dev) API response.
[^F3]: 2025, Oct 22. [GlobeNewswire](https://www.globenewswire.com/). [Gimlet Labs Emerges from Stealth with 8-Figure Revenues, Fundamentally Shifting the Paradigm in How Agentic AI Workloads Are Run and Opening Up New Compute Capacity](https://www.globenewswire.com/news-release/2025/10/22/3171079/0/en/gimlet-labs-emerges-from-stealth-with-8-figure-revenues-fundamentally-shifting-the-paradigm-in-how-agentic-ai-workloads-are-run-and-opening-up-new-compute-capacity.html). Generated: 2026, Dec 03. [Fireround](https://fireround.dev) API response.
[^E1]: [gimletlabs.ai](https://gimletlabs.ai/). [Gimlet Labs](https://gimletlabs.ai/). Generated: 2026, Dec 03. [Exa.ai](https://exa.ai) API response.
