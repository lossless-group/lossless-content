---
url: https://www.rabbitmq.com/
og_title: One broker to queue them all | RabbitMQ
og_image: https://www.rabbitmq.com/img/rabbitmq-social-media-card.svg
og_favicon: https://www.rabbitmq.com/img/rabbitmq-logo.svg
og_last_fetch: 2026-11-30T01:06:47.440Z
date_created: 2026-11-30
date_modified: 2026-12-02
og_description: RabbitMQ is a powerful, enterprise grade open source messaging and streaming broker that enables efficient, reliable and versatile communication for applications — perfect for distributed microservices, real-time data, and IoT.
tags:
  - Message-Brokers
  - Solutions-For-Scale
  - Open-Source-Alternatives
  - Internet-Of-Things
  - Microservices-Infrastructure
  - Realtime-Applications
site_name: RabbitMQ
site_uuid: d1b0e68e-89aa-4f1e-820d-5da070b480ca
publish: true
title: RabbitMQ
slug: rabbitmq
at_semantic_version: 0.0.0.1
cf_last_run: 2026-12-02T00:15:57.815Z
cf_last_run_model: Perplexity sonar-pro
cf_retrieved_source_count: 1
cf_last_run_retrieval: 2026-12-02T00:15:57.815Z
---

[[concepts/Event-Driven Architecture|Event-Driven Architecture]]
Alternative to [[Tooling/Data Utilities/Kafka|Kafka]]

## Value Proposition & Features

RabbitMQ is an open-source messaging and streaming broker for reliable, flexible, and scalable communication between applications, components, and people. [^E1] It accepts messages from publishers, routes them through exchanges and bindings, stores them in queues, and delivers them to consumers. [^jcy1cj]

- **Flexible protocols:** Supports AMQP 0-9-1, AMQP 1.0, MQTT, and STOMP. [^jcy1cj]
- **Message routing:** Uses exchanges, queues, and bindings to implement routing topologies. [^jcy1cj]
- **High availability:** Quorum queues replicate queue state across cluster members and require a majority agreement. [^3zop0g]
- **Reliability controls:** Quorum queues support poison-message handling, at-least-once dead-lettering, delayed retry, and consumer timeouts. [^3zop0g]
- **Monitoring:** Includes built-in Prometheus and Grafana support. [^lau2tf]
- **Cross-site messaging:** Federation can replicate messages from upstream exchanges to downstream exchanges. [^5tpw9x]
- **Migration and integration:** Shovel provides a flexible mechanism for moving messages between brokers or locations. [^um3dxs]
- **Client ecosystem:** RabbitMQ maintains official client libraries and lists community-created clients, adapters, and tools. [^bnd0fm]

# History and Origin Story

RabbitMQ was presented publicly as a free, open-source message broker by Rabbit Technologies Ltd.; a 2009 QCon presentation describes it as “an open source message broker that just works.” [^3n34ky] The supplied entity metadata identifies 2007 as its founding year and London as its headquarters. [^E1] The available results do not reliably identify the founders, funding history, or ownership inflection points.

# Market Sizing

## Category, Market Size, and Category Growth

RabbitMQ belongs to the **message-broker, distributed-messaging, and [[Vocabulary/Streaming Data|Data Streaming]] infrastructure** categories. Its documented capabilities include message routing, queue-based delivery, replication, federation, and multi-protocol networking. [^3zop0g] [^q499y1] [^jcy1cj] [^5tpw9x] No credible market-size or category-growth estimate was returned by the available search results.

# Competitive Landscape

## Who it's for, who it's not for

RabbitMQ is suited to engineering teams building distributed applications that need reliable asynchronous communication, routing, queues, protocol flexibility, high availability, or cross-site message movement. [^E1] [^3zop0g] [^jcy1cj] [^5tpw9x]

It is not a strong fit when an organization needs only a simple in-process queue, has no operational capacity for broker administration, or requires a fully managed service with publicly documented pricing; no source in the available results establishes RabbitMQ’s managed-service pricing.

## Viable Alternatives

- **Apache [[Tooling/Data Utilities/Kafka|Kafka]]:** A viable alternative for event-streaming workloads, though no comparative source was returned in the available results.
- **[[Tooling/Software Development/Cloud Infrastructure/NATS|NATS]]:** A lightweight alternative for cloud-native messaging, though no comparative source was returned in the available results.
- **Apache ActiveMQ:** A traditional enterprise message-broker alternative, though no comparative source was returned in the available results.
- **Amazon SQS:** A managed queueing alternative, though no comparative source was returned in the available results.
- **[[Tooling/Software Development/Databases/Redis|Redis]] Streams:** An alternative for stream-like messaging built around Redis, though no comparative source was returned in the available results.

## Competitor Table

| Competitor                                      | Description                                                                                                  |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| [Apache Kafka](https://kafka.apache.org/)       | Event-streaming platform; no comparative evidence was returned in the available results.                     |
| [NATS](https://nats.io/)                        | Cloud-native messaging system; no comparative evidence was returned in the available results.                |
| [Apache ActiveMQ](https://activemq.apache.org/) | Enterprise message broker; no comparative evidence was returned in the available results.                    |
| [Amazon SQS](https://aws.amazon.com/sqs/)       | Managed queueing service; no comparative evidence was returned in the available results.                     |
| [Redis](https://redis.io/)                      | In-memory data platform with stream features; no comparative evidence was returned in the available results. |


***

# Sources

[1]: [rabbitmq.com](https://www.rabbitmq.com/). [RabbitMQ Blog](https://www.rabbitmq.com/blog/rss.xml). Updated: 2026, Nov 20. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^3n34ky]: [blog.rabbitmq.com](https://blog.rabbitmq.com/). [RabbitMQ](https://blog.rabbitmq.com/resources/RabbitMQcon.pdf). Updated: 2026, Nov 30. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[3]: [rabbitmq.com](https://www.rabbitmq.com/). [RabbitMQ man Pages | RabbitMQ](https://www.rabbitmq.com/docs/3.13/man). Updated: 2026, Nov 08. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^3zop0g]: [rabbitmq.com](https://www.rabbitmq.com/). [Quorum Queues | RabbitMQ](https://www.rabbitmq.com//////docs/quorum-queues). Updated: 2026, Nov 19. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^lau2tf]: [rabbitmq.com](https://www.rabbitmq.com/). [Monitoring with Prometheus and Grafana | RabbitMQ](https://www.rabbitmq.com//////docs/prometheus). Updated: 2026, Nov 04. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^q499y1]: [rabbitmq.com](https://www.rabbitmq.com/). [Networking and RabbitMQ | RabbitMQ](https://www.rabbitmq.com//////docs/networking). Updated: 2026, Nov 04. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^jcy1cj]: [rabbitmq.com](https://www.rabbitmq.com/). [Publishers | RabbitMQ](https://www.rabbitmq.com//////docs/publishers). Updated: 2026, Nov 04. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^bnd0fm]: [rabbitmq.com](https://www.rabbitmq.com/). [Clients Libraries and Developer Tools | RabbitMQ](https://www.rabbitmq.com/client-libraries/devtools?spm=a2c4g.11186623.0.0.22d166975jyVxo). Updated: 2026, Nov 13. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^um3dxs]: [rabbitmq.com](https://www.rabbitmq.com/). [Shovel Plugin | RabbitMQ](https://www.rabbitmq.com//////docs/shovel). Updated: 2026, Nov 04. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^5tpw9x]: [rabbitmq.com](https://www.rabbitmq.com/). [Federated Exchanges | RabbitMQ](https://www.rabbitmq.com//////docs/federated-exchanges). Updated: 2026, Nov 04. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.

## Sources (retrieved)

[^E1]: [rabbitmq.com](https://www.rabbitmq.com/). [RabbitMQ](https://www.rabbitmq.com/). Generated: 2026, Dec 01. [Exa.ai](https://exa.ai) API response.
