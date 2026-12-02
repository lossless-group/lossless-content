---
site_uuid: e8f328ce-ec17-45ba-ba8a-81b43f48a1a2
publish: true
title: Load Balancers
slug: load-balancers
at_semantic_version: 0.0.0.1
tags:
  - Market-Standard-Tools
  - Solutions-For-Scale
  - Developer-Experience
date_created: 2026-11-30
date_modified: 2026-12-02
for_clients:
  - Laerdal
cf_last_run: 2026-12-02T00:10:29.793Z
cf_last_run_model: Perplexity sonar-pro
aliases:
  - Load Balancer
  - Load balancing
  - load balancers
  - load balancer
  - load-balancing
---

# Defining and Describing Load Balancers

_A load balancer is the traffic-directing layer that distributes API or application requests across multiple servers or service instances so a startup can scale without making one machine a single point of failure._ [^jlss13] [^ab3nqa]

In innovation consulting, the term applies when a product has—or expects to have—multiple interchangeable backends serving the same workload. It matters at the point where a founder must trade simplicity against reliability, latency, operating cost, and growth capacity. A load balancer is not itself a database, autoscaler, [[Vocabulary/API Gateways|API Gateway]], or content-delivery network, although modern managed products may combine several of those functions. [^ab3nqa] [^gl2gm2]

## Disambiguation

## Primary sense — the innovation-consulting sense

A **load balancer** is a hardware or software component that receives network traffic and forwards requests among healthy servers, containers, virtual machines, or API instances according to routing and health policies. [^ab3nqa] [^gl2gm2]

- Its immediate job is distribution: spreading traffic across servers so that one instance does not become overloaded. [^jlss13] [^ab3nqa]
- For a startup, it converts horizontal scaling from an architectural aspiration into an operational pattern: new service instances can be placed behind a common entry point without changing the public API endpoint. [^gl2gm2] [^phun6n]
- Load balancers commonly use health checks and traffic-steering policies to select an appropriate pool or endpoint. [^gl2gm2]
- It is not the same as autoscaling: autoscaling changes the number of running instances, while load balancing directs requests among instances that already exist.
- It is not automatically an API gateway: gateways typically add API-specific concerns such as authentication, quotas, transformations, and lifecycle management, whereas a load balancer’s core function is request forwarding and distribution. [^gl2gm2] [^phun6n]

## Other senses

### 1. Distributed-systems load balancing

In academic computer science, load balancing can mean assigning computational tasks among processors or hosts to optimize a performance criterion, rather than routing web or API requests. [^xer8fz] [^wa2u62]

- Research on the topic predates contemporary cloud infrastructure; papers on distributed-system load balancing were published in 1982. [^o3ai5p] [^xer8fz]
- The relevant unit may be a task, process, module, or computation rather than an HTTP request. [^jt5dgo] [^xer8fz]
- This sense matters to innovation teams building compute-intensive products, such as simulations, data-processing systems, or machine-learning infrastructure.

### 2. Network-layer load balancing

In networking practice, load balancing can refer to distributing [[projects/Emergent-Innovation/Standards/TCP-IP|TCP-IP]], UDP, or other network traffic, including traffic that is not HTTP-based. [^phun6n]

- Layer-7 load balancing can make decisions using application information such as URLs or headers, while lower-layer balancing can operate on transport or network connections. [^phun6n]
- A product team should specify the protocol and layer before comparing vendors; an HTTP reverse proxy may not solve a raw TCP or UDP distribution problem. [^phun6n]

# Etymology and Origin

- “Load balancing” emerged as a distributed-computing and networking problem rather than as a startup-management metaphor; academic work on processor and network load distribution appears in published research from the 1970s and early 1980s. [^o3ai5p] [^xer8fz] [^wa2u62]
- Miron Livny and Myron Melman published work on load-balancing algorithms for homogeneous distributed systems in 1982. [^o3ai5p] [^jt5dgo]
- T. C. K. Chou and J. A. Abraham also described an algorithm for assigning modules to processors against performance criteria in a 1982 IEEE paper. [^xer8fz]
- The term later became standard infrastructure vocabulary as networked applications adopted multiple servers, with the modern commercial sense covering hardware- and software-based traffic distribution. [^sjrv3l] [^ab3nqa]

# Adjacent Vocabulary

- **Synonyms**:
  - **Traffic distributor**: plain-language description emphasizing request routing.
  - **Reverse proxy**: often overlaps operationally, but a reverse proxy need not balance traffic.
  - **Application delivery controller (ADC)**: enterprise term for a broader platform that may include load balancing, security, and acceleration.
  - **Traffic steering**: emphasizes policy-based selection among endpoints or regions. [^gl2gm2]

- **Antonyms**:
  - **Single-server deployment**: one application instance handles the workload without distribution.
  - **Bottleneck**: a constrained component that limits system throughput rather than distributing it.

- **Adjacent terms**: [[Vocabulary/API Gateways|API-gateways]], [[concepts/Explainers for Tooling/Reverse-Proxy]], [[Horizontal-Scaling]], [[Autoscaling]], [[Vocabulary/High-Availability]], [[Service-Discovery]]

# Usage in Practice

- [[Tooling/Software Development/Cloud Infrastructure/Cloudflare|Cloudflare]] describes the basic pattern as “spread traffic across many servers.” [^jlss13]
- Cloudflare explains that a load balancer “distributes traffic among multiple servers” to improve performance and reliability. [^ab3nqa]
- Cloudflare’s infrastructure documentation calls steering “a load balancer’s main function,” describing it as handling, sending, and forwarding requests according to policies. [^gl2gm2]
- Cloudflare notes that distributing requests across servers “prevents any one server from working too hard.” [^jlss13]
- [[Tooling/Software Development/Cloud Infrastructure/OVHcloud|OVHcloud]] presents a managed load balancer as a service for “high availability, performance, and scalability” across applications. [^phun6n]
- OVHcloud distinguishes HTTP/HTTPS, TCP, and UDP configurations, showing why protocol choice is an architectural decision rather than merely a vendor-selection detail. [^phun6n]

# Common Misuses

- Calling any reverse proxy a load balancer: use **reverse proxy** when the component fronts one backend and performs no meaningful distribution.
- Calling autoscaling “load balancing”: use **autoscaling** when the system adds or removes instances; use **load balancing** when it routes traffic among them.
- Calling an API gateway a load balancer: use **API gateway** when authentication, rate limiting, transformation, developer plans, or API governance are the primary functions.
- Using “load balancer” as a vague synonym for better performance: specify **caching**, **compression**, **database sharding**, or **capacity planning** when those mechanisms—not request distribution—produce the improvement.

# Images

![Image 1](https://www.cfdyna.com/Home/Web/DNS-Flowchart.jpg)
_Source: https://www.cfdyna.com/Home/WebTech.html_

![Image 2](https://support.hpe.com/docs/display/public/mp00700en_us/_images/2createViews.png)
_Source: https://support.hpe.com/docs/display/public/mp00700en_us/index.html_

![Image 3](https://i0.wp.com/redstack.dev/wp-content/uploads/2026/06/article_01_hikari_ucp_choice_flow-1.png?ssl=1)
_Source: https://redstack.dev/page/2/_

![Image 4](https://cdn-ilbdbhp.nitrocdn.com/XPCvPZOyVjHlTntzAfEgFKBeeJVocGFI/assets/images/optimized/rev-8690c5e/froala.com/wp-content/uploads/2026/09/production-collaboration-server.png)
_Source: https://froala.com/blog/category/editor/_

![Image 5](https://cdn-ilbdbhp.nitrocdn.com/XPCvPZOyVjHlTntzAfEgFKBeeJVocGFI/assets/images/optimized/rev-8690c5e/froala.com/wp-content/uploads/2026/11/image1.gif)
_Source: https://froala.com/blog/category/editor/_


***

# Sources

[^jlss13]: 2026, Aug 24. [9a51ac8b.previews.developers.cloudflare.com](https://9a51ac8b.previews.developers.cloudflare.com/). [What is load balancing? · Cloudflare Learning Paths](https://9a51ac8b.previews.developers.cloudflare.com/learning-paths/load-balancing/concepts/load-balancing/). Updated: 2026, Oct 03. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^o3ai5p]: 2026, Nov 14. [dl.acm.org](http://dl.acm.org/). [Load balancing in homogeneous broadcast distributed systems | Proceedings of the Computer Network Performance Symposium](http://dl.acm.org/doi/10.1145/800047.801689). Updated: 2026, Nov 17. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^jt5dgo]: 2026, Nov 17. [dl.acm.org](http://dl.acm.org/). [Load balancing in homogeneous broadcast distributed systems | ACM SIGMETRICS Performance Evaluation Review](http://dl.acm.org/doi/10.1145/1010631.801689). Updated: 2026, Nov 20. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^xer8fz]: 2026, Oct 21. [dl.acm.org](http://dl.acm.org/). [Load Balancing in Distributed Systems | IEEE Transactions on Software Engineering](http://dl.acm.org/doi/10.1109/TSE.1982.235574). Updated: 2026, Oct 24. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^sjrv3l]: 2026, Oct 21. [dl.acm.org](http://dl.acm.org/). [A Unix-Based Local Computer Network with Load Balancing | Computer](http://dl.acm.org/doi/10.1109/MC.1982.1653998). Updated: 2026, Oct 24. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[6]: 2026, Nov 08. [dl.acm.org](http://dl.acm.org/). [Load balancing in local area networks | Proceedings of the IFIP TC6 Working Conference on Computer Networks, Architecture, and Applications. on Computer networks, architecture and applications](http://dl.acm.org/doi/10.5555/165067.165081). Updated: 2026, Nov 12. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^wa2u62]: 2026, Nov 13. [dl.acm.org](http://dl.acm.org/). [Optimal static load balancing in distributed computer systems | Journal of the ACM](http://dl.acm.org/doi/10.1145/3149.3156). Updated: 2026, Nov 16. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^ab3nqa]: [cloudflare.com](https://www.cloudflare.com/). [What is load balancing? | How load balancers work](https://www.cloudflare.com/learning/performance/what-is-load-balancing/?ref=blog.cloudflare.com). Updated: 2026, Oct 30. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^gl2gm2]: [developers.cloudflare.com](https://developers.cloudflare.com/). [Load Balancing llms-full.txt](https://developers.cloudflare.com/load-balancing/llms-full.txt). Updated: 2026, Nov 29. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^phun6n]: [docs.ovhcloud.com](https://docs.ovhcloud.com/). [Introduction to the OVHcloud Load Balancer](https://docs.ovhcloud.com/pt/guides/network/load-balancer/use-presentation). Updated: 2026, Nov 28. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
