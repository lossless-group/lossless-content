---
site_uuid: c1b12fbe-60d1-4256-942c-2edd6b878d40
publish: true
title: Reverse Proxy
slug: reverse-proxy
at_semantic_version: 0.0.0.1
date_created: 2026-12-02
date_modified: 2026-12-02
cf_last_run: 2026-12-02T05:52:37.123Z
cf_last_run_model: Perplexity sonar-pro
tags:
  - Microservices-Infrastructure
  - Solutions-For-Scale
  - Platform-Mechanisms
---
[[concepts/Platform Engineering|Platform Engineering]]

# Defining and Describing Reverse-Proxy

![Diagram showing clients connecting to a reverse proxy that routes requests to multiple backend servers](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEipk3eTS1z0CIiYTyCifyJIUTQ5YQzz-WHN74w4XgN47R0CIFdkQhdS06VCBRV5bopnxu6VcvAba2_DLbKKfYjblNFx77OqHV6RKdDQx0M7lBj_7Jkyd1rB4wlHYSCEIeihSF7Er6ooTuyLvwq1VRViltsDpejiUJvnVGLycUn3CVllCqfW12qqIO5RXfU/w1200-h630-p-k-no-nu/narrative-text-vs-modular-rag-answer-capsules-chunking-comparison.webp)

_Reverse proxies make many backend systems appear to clients as one dependable service._

A **reverse proxy** is an intermediary server positioned in front of one or more origin or application servers. It accepts client requests as though it were the origin, forwards them internally, receives backend responses, and returns those responses to clients. [^jl2278] [^axc2nm] The arrangement can centralize TLS termination, routing, caching, access control, load balancing, and traffic protection while concealing backend addresses. [^axc2nm] [^qy4z4b]

```mermaid
flowchart LR
C["Clients"] --> P["Reverse proxy"]
P --> R["Routing and policy"]
R --> A["Application server"]
R --> B["Application server"]
A --> D["Response"]
B --> D
D --> P
P --> C
```

## Uses in Context

- In web infrastructure, “reverse proxy” describes a gateway that receives public HTTP traffic and forwards it to private web or application servers. [^axc2nm] [^qy4z4b]
- In security discussions, it refers to an externally exposed layer that can hide origin servers and apply filtering, authentication, web-application-firewall rules, or denial-of-service mitigation. [^axc2nm] [^474i9h]
- In performance engineering, it commonly denotes a caching or compression layer that serves repeat requests without contacting the backend every time. [^axc2nm] [^qy4z4b]
- In deployment architecture, it describes a routing layer that maps hostnames, paths, or protocols to different services. [^qy4z4b] [^3a0not]
- In distributed systems, the term can describe the edge component that presents several independent services as one coherent application. [^znbw3u]

# History of Use

## Origins

- Proxying predates the modern reverse-proxy pattern: a 1994 W3C paper by Ari Luotonen and Kevin Altis described CERN’s proxy server as a way for users on closed networks to reach external web resources through a firewall. [^axc2nm]
- The accelerator form emerged when caching was placed **in front of a web server**, rather than in front of users; Mike Schwartz announced the Harvest object cache’s “httpd accelerator” mode in 1995. [^18b1f0]
- Duane Wessels later forked Harvest’s non-commercial code and released Squid 1.0 in 1996, with accelerator mode becoming an early widely deployed reverse-proxy implementation. [^18b1f0]

## Evolution

- **1994–1996 — From forward proxy to accelerator:** Early web proxies primarily served clients seeking external resources, while accelerator deployments reversed the placement and put caching infrastructure before origin servers. [^axc2nm] [^18b1f0]
- **1998–1999 — From server acceleration to distributed delivery:** Tom Leighton and Danny Lewin founded Akamai in 1998, and Akamai delivered its first live traffic in 1999, extending the reverse-proxy idea across distributed edge infrastructure. [^18b1f0]
- **Cloud-native era — From gateway to service front door:** As applications decomposed into independent services, reverse proxies increasingly became routing layers that made those services appear as one application; modern deployments commonly combine them with CDNs, TLS termination, load balancing, and security controls. [^474i9h] [^znbw3u]

# Best Real-World Examples

- [Squid](https://www.squid-cache.org/) — an open-source proxy and caching system whose accelerator mode helped establish early reverse-proxy deployments. [^18b1f0]
- [NGINX](https://nginx.org/) — [[Tooling/Software Development/Developer Experience/DevTools/Nginx|Nginx]] — a widely used web server and reverse proxy that routes requests with mechanisms such as `proxy_pass` and can connect to application servers through FastCGI and related protocols. [^axc2nm]
- [HAProxy](https://www.haproxy.org/) — a reverse-proxy and load-balancing implementation commonly used for high availability. [^axc2nm] [^obn2y1]
- [Apache HTTP Server](https://httpd.apache.org/) — supports reverse proxying through `mod_proxy` and related modules, including load-balancing functionality. [^axc2nm] [^qy4z4b]
- [Traefik](https://traefik.io/) — a cloud-native reverse proxy commonly associated with container and service-discovery environments. [^obn2y1]
- [Caddy](https://caddyserver.com/) — a modern reverse proxy known for automatic HTTPS in typical deployments. [^obn2y1]
- [Cloudflare](https://www.cloudflare.com/) — a distributed reverse-proxy service that combines edge routing with caching, web security, and denial-of-service protection. [^axc2nm] [^5ns4ag]

# Case Studies

Squid illustrates how a small open-source ecosystem, rather than a single incumbent technology company, shaped the early reverse-proxy pattern. Harvest’s accelerator mode placed an object cache before a web server in 1995, and Duane Wessels’s Squid 1.0 release in 1996 made that approach broadly deployable. [^18b1f0] The case shows that reverse proxying first gained practical importance as a response to web-server performance and caching constraints.

Akamai extended the pattern from one intermediary server to a geographically distributed edge network. Tom Leighton and Danny Lewin incorporated the company in 1998, and its first live traffic was delivered in 1999 for a Disney site. [^18b1f0] The change demonstrated that a reverse proxy could do more than shield or accelerate one origin: it could move content and traffic decisions closer to users at internet scale.

Entain’s later Cloudflare deployment shows the reverse proxy as a combined performance and reliability layer rather than merely a routing hop. Entain adopted Argo Smart Routing to detect congestion and select faster network paths, then used Cloudflare Spectrum to extend reverse-proxy capabilities to TCP and UDP applications. [^i1df9d] The case illustrates the modern expansion of the concept into network optimization, application protection, and support for protocols beyond ordinary web requests. [^i1df9d]


***

# Sources

[^jl2278]: 2026, May 20. [buyresidentialproxy.com](https://www.buyresidentialproxy.com/). [What is a Reverse Proxy?](https://www.buyresidentialproxy.com/what-is-a-reverse-proxy/). Updated: 2026, Nov 29. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^axc2nm]: 2026, Sep 17. [edgepedia.org](https://www.edgepedia.org/). [Reverse proxy](https://www.edgepedia.org/reverse-proxy). Updated: 2026, Nov 26. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^18b1f0]: 2026, Oct 09. [ppc.land](https://ppc.land/). [Explaining reverse proxy](https://ppc.land/reverse-proxy/). Updated: 2026, Dec 01. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^qy4z4b]: 2026, Apr 26. [adamdjellouli.com](https://adamdjellouli.com/). [Reverse Proxies | Adam Djellouli](https://adamdjellouli.com/articles/backend_engineers_guide/03_server_technologies/07_reverse_proxies). Updated: 2026, Oct 08. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^474i9h]: 2026, Mar 29. [codelit.io](https://codelit.io/). [Reverse Proxy Architecture — SSL Termination, Caching, and Load...](https://codelit.io/blog/reverse-proxy-architecture). Updated: 2026, Nov 21. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^3a0not]: 2026, May 28. [ip2geo.dev](https://ip2geo.dev/). [Reverse Proxy Explained: nginx, Caddy, and the Architecture Pattern - Ip2Geo](https://ip2geo.dev/blog/reverse-proxy-explained). Updated: 2026, Nov 14. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^obn2y1]: 2026, May 02. [mamalinux.com](https://www.mamalinux.com/). [www.mamalinux.com › what-is-a-reverse-proxy-in-nginxWhat Is a Reverse Proxy in Nginx (September 2026 ...](https://www.mamalinux.com/what-is-a-reverse-proxy-in-nginx/). Updated: 2026, Oct 02. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^znbw3u]: 2026, Aug 02. [glossary.cloud](https://glossary.cloud/). [What is a reverse proxy?](https://glossary.cloud/terms/reverse-proxy/). Updated: 2026, Nov 02. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^5ns4ag]: 2026, May 04. [mamalinux.com](https://www.mamalinux.com/). [What is the Difference Between a Forward and Reverse Proxy ...](https://www.mamalinux.com/what-is-the-difference-between-a-forward-and-reverse-proxy/). Updated: 2026, Sep 30. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^i1df9d]: [cloudflare.com](https://www.cloudflare.com/). [Entain](https://www.cloudflare.com/es-la/case-studies/entain/). Updated: 2026, Nov 26. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
