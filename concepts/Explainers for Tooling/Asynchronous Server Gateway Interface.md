---
aliases:
  - ASGI
site_uuid: 8c32c170-2240-48cd-85f4-2fbfc2d651d3
publish: true
title: Asynchronous Server Gateway Interface
slug: asynchronous-server-gateway-interface
at_semantic_version: 0.0.0.1
date_created: 2026-12-03
date_modified: 2026-12-04
cf_last_run: 2026-12-03T01:09:29.613Z
cf_last_run_model: Perplexity sonar-pro
tags:
  - Open-Specifications
  - Industry-Standards
  - Python-Ecosystem
  - Emergent-Innovation-Examples
for_clients:
  - Lossless
---

# Defining and Describing Asynchronous Server Gateway Interface

![Diagram showing an ASGI server exchanging scope, receive events, and send events with an asynchronous Python application](https://camo.githubusercontent.com/cee808224813ad125433d6592e53ef7122701d1c9fa218f386f5f4a5e9a97197/68747470733a2f2f6d69726f2e6d656469756d2e636f6d2f76322f726573697a653a6669743a323536302f312a474236745861755642614856474445344c5f466b59672e706e67)

_ASGI is the connective tissue that lets Python applications handle ordinary web requests and long-lived, event-driven connections through one asynchronous interface._

Asynchronous Server Gateway Interface (ASGI) is a Python interface specification defining communication between protocol servers and asynchronous applications. [^z25x6h] [^daeh68] It was designed to support HTTP, HTTP/2, and WebSocket-style protocols, extending the role that WSGI played for primarily synchronous web applications. [^66iuta] In the modern ASGI 3 design, an application is a single asynchronous callable receiving `scope`, `receive`, and `send` objects or functions. [^13k66f] [^66iuta] The separation allows servers such as Uvicorn, Daphne, and Hypercorn to run compatible frameworks and applications. [^2oihok] [^9u9t1n]

```mermaid
flowchart LR
S["ASGI server"] -->|"Provides connection scope"| A["Async application"]
A -->|"Receives protocol events"| R["Receive channel"]
A -->|"Sends response events"| T["Send channel"]
R --> A
T --> S
```

## Uses in Context

- In Python web development, ASGI denotes the application-server contract used by asynchronous frameworks such as Starlette and FastAPI. [^8cikzs] [^9u9t1n]
- In real-time systems, ASGI is invoked when an application must support WebSockets, long polling, or other connections that remain active beyond a single request-response exchange. [^daeh68] [^y9g15q]
- In deployment discussions, “ASGI server” usually refers to a server such as Uvicorn, Daphne, or Hypercorn that hosts an ASGI application. [^2oihok] [^9u9t1n]
- In framework comparisons, ASGI is contrasted with WSGI: WSGI targets synchronous callable applications, while ASGI uses an event-oriented asynchronous interface. [^13k66f] [^daeh68]
- In Django documentation and ecosystem discussions, ASGI identifies the deployment path for asynchronous views and protocols introduced through Django’s Channels project. [^13k66f] [^2oihok]

# History of Use

## Origins

- ASGI emerged from the Django Channels project, with Django core developer Andrew Godwin spearheading its design around 2016 to support real-time capabilities that conventional WSGI could not conveniently express. [^13k66f] [^2oihok]
- The project initially pursued a channel-based model; ASGI 2.0 later established a non-channel-layer specification, and ASGI 3.0 adopted the single-callable application style used today. [^66iuta]
- Unlike WSGI, which was formalized through Python Enhancement Proposals, ASGI was developed as an ecosystem specification rather than as a Python PEP. [^9u9t1n]

## Evolution

- **2003–2010:** WSGI was introduced through PEP 333 and updated for Python 3 as PEP 3333, providing a synchronous standard interface for Python web applications. [^13k66f] [^daeh68]
- **2016–2017:** Django Channels motivated ASGI’s event-oriented design, and ASGI 2.0 was published as the initial non-channel-layer specification. [^13k66f] [^66iuta]
- **2019:** ASGI 3.0 simplified the model around a single asynchronous callable, while retaining support for multiple protocol styles including HTTP and WebSocket. [^66iuta]

# Best Real-World Examples

- [Django Channels](https://channels.readthedocs.io/) — the project that drove ASGI’s creation to add real-time capabilities to Django. [^13k66f]
- [Uvicorn](https://www.uvicorn.org/) — an ASGI server commonly used to run Starlette and FastAPI applications. [^9u9t1n] [^y9g15q]
- [Daphne](https://github.com/django/daphne) — an ASGI server associated with the Django Channels ecosystem. [^2oihok]
- [Hypercorn](https://github.com/pgjones/hypercorn) — an alternative ASGI server implementation listed alongside Uvicorn and Daphne. [^2oihok]
- [Starlette](https://www.starlette.io/) — a lightweight ASGI toolkit for asynchronous web services. [^8cikzs] [^9u9t1n]
- [FastAPI](https://fastapi.tiangolo.com/) — an ASGI-based API framework built on Starlette and commonly deployed with Uvicorn. [^8cikzs] [^9u9t1n]
- [Django](https://www.djangoproject.com/) — a mature framework that added ASGI deployment support while retaining substantial synchronous internals. [^2oihok]

# Case Studies

Django Channels provides the clearest origin story for ASGI. Around 2016, Andrew Godwin and the Django community were extending Django beyond conventional request-response traffic toward real-time capabilities. [^13k66f] The resulting interface needed to represent asynchronous events and persistent connections rather than assume that one synchronous callable would complete each request. ASGI therefore shows how an open-source framework project can create an interoperability layer in response to a concrete limitation in an established interface. [^13k66f] [^2oihok]

The Starlette–Uvicorn–FastAPI combination illustrates ASGI’s ecosystem effect. Starlette supplies a lightweight ASGI toolkit, Uvicorn supplies the server, and FastAPI builds an API framework on top of that stack. [^8cikzs] [^9u9t1n] Because the interface is shared, applications can switch among compatible ASGI servers such as Uvicorn, Daphne, and Hypercorn without rewriting the application layer. [^9u9t1n] This demonstrates that ASGI’s main innovation is not a single framework but a modular contract between servers, protocol handling, and application code.

Django’s adoption illustrates gradual migration rather than wholesale replacement. Django can run under ASGI, and its newer asynchronous capabilities benefit from that deployment model, but parts of its ORM and internal machinery have remained synchronous according to ecosystem documentation. [^2oihok] The case shows ASGI functioning as a compatibility bridge: it enables asynchronous entry points and real-time protocols while allowing a large established framework to evolve incrementally. [^2oihok]


***

# Sources

[^13k66f]: 2026, Sep 15. [digest.kyomind.tw](https://digest.kyomind.tw/). [The 20-Year Evolution of Python Async](https://digest.kyomind.tw/en/python-async-evolution/). Updated: 2026, Oct 02. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^z25x6h]: [asgi.readthedocs.io](https://asgi.readthedocs.io/). [asgi.readthedocs.io](https://asgi.readthedocs.io/en/latest/_sources/index.rst.txt). Updated: 2026, Nov 03. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[3]: [asgi.readthedocs.io](https://asgi.readthedocs.io/). [asgi.readthedocs.io](https://asgi.readthedocs.io/en/latest/_sources/specs/index.rst.txt). Updated: 2026, Nov 11. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^daeh68]: 2025, Dec 06. [github.com](https://github.com/). [Understanding ASGI by Breaking Down an HTTP Request](https://github.com/fastapi/fastapi/discussions/14469). Updated: 2026, Oct 28. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^8cikzs]: 2026, Nov 25. [techintrends.com](https://www.techintrends.com/). [Django](https://www.techintrends.com/tools/django). Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^2oihok]: 2026, Mar 02. [toolsguruhub.com](https://www.toolsguruhub.com/). [Asgi Deployment](https://www.toolsguruhub.com/blogs/wsgi-vs-asgi). Updated: 2026, Oct 15. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[7]: 2026, Aug 06. [romain.dorgueil.net](https://romain.dorgueil.net/). [Python Web Frameworks - Wiki - Listening, Thinking, Building](https://romain.dorgueil.net/wiki/python/web-frameworks/). Updated: 2026, Nov 18. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^9u9t1n]: [fastapi.tiangolo.com](https://fastapi.tiangolo.com/). [Alternatives, Inspiration and Comparisons¶](https://fastapi.tiangolo.com//alternatives/). Updated: 2026, Nov 08. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^y9g15q]: 2026, Jan 19. [dev.to](https://dev.to/). [Uvicorn in Modern Python APIs](https://dev.to/hash01/uvicorn-in-modern-python-apis-4m79). Updated: 2026, Nov 29. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
[^66iuta]: 2026, Mar 25. [studylib.net](https://studylib.net/). [ASGI Documentation Release 3.0 - Technical Specifications](https://studylib.net/doc/28396798/asgi-readthedocs-io-en-latest). Updated: 2026, Nov 28. Generated: 2026, Dec 02. [Perplexity](https://www.perplexity.ai/) API response.
