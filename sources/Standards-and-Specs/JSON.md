---
tags:
  - Primative-Data
  - File-Types
  - Document-Formats
date_created: 2024-12-31
date_modified: 2026-11-30
aliases:
  - JavaScript Object Notation
cf_last_run: 2026-11-30T01:11:59.684Z
cf_last_run_model: Perplexity sonar-deep-research
---

# Snapshot

_JSON is the thin waist of modern software: a tiny, language-independent notation that turned browser/server messaging into a universal interchange layer and then became infrastructure for APIs, configuration, identity, geospatial data, and machine-readable standards. Its authority is now **de-jure**, but stewardship is unusually dual-homed between the IETF’s semantic/interoperability standard and Ecma TC39’s syntax standard._ [^ds9r05] [^8nxz0o]

**Created by** [Douglas Crockford](https://www.crockford.com/) and [Chip Morningstar](https://en.wikipedia.org/wiki/Chip_Morningstar), then at State Software (2001) · **Maintained by** [Tim Bray](https://www.tbray.org/)’s RFC text through the IETF/RFC Editor, and Ecma TC39/TG1 for ECMA-404 · **Type:** de-jure [^em8l5a] [^7d75mn] [^6ny1od] [^y00drj]

> “Of the ten most popular web APIs…only one API exposes data in XML rather than JSON.” [^180r94]

JavaScript Object Notation is a lightweight, text-based, language-independent format for serializing structured data, derived from JavaScript/ECMAScript object-literal syntax. [^ds9r05] It constrains the representation of objects, arrays, strings, numbers, booleans, and null—not the application-level meaning or schema of those values—and provides the common substrate on which JSON Schema, [[projects/Emergent-Innovation/Standards/The Open API Initiative|OpenAPI]], JSON-RPC, [[GeoJSON]], [[JSON-LD]], and [[projects/Emergent-Innovation/Standards/JSON Web Tokens|JWT]] are built. [^27kolv] [^d9y3uj] [^tpzm6g] [^xda0tl] [^trw0pl] It is worth profiling now because the base grammar is mature, while active work has moved upward into stricter schemas, canonicalization, source-preserving parsers, immutable parsing, and typed JSON-adjacent formats. [^1dqyob] [^p8cuf8] [^fzig6a] [^h1qyp0]

# The Question this Spec Answers

Before JSON, browser-to-server applications commonly relied on XML, bespoke text encodings, embedded JavaScript, or plugin-mediated systems such as Flash and Java; prospective State Software customers were wary of adopting anything other than XML. [^6tfaav] [^abfk31] Crockford and Morningstar’s immediate problem was how to exchange structured application state with a browser without forcing developers through XML’s document-centric APIs or proprietary runtimes. [^7d75mn] [^cz6yxa] JSON recast familiar JavaScript object and array literals as a deliberately language-independent interchange notation, making lightweight browser/server messaging—and later REST APIs, configuration files, event payloads, and cross-language service integration—cheap enough to become routine. [^beix7t] [^s3i3cn] Its existence did not make XML or SOAP disappear, but it displaced XML as the default payload choice for mainstream web APIs and made per-language, per-vendor wire formats far less necessary. [^9ec4ex] [^180r94]

# Identity & Status

- **Full name:** JavaScript Object Notation; universally abbreviated **JSON**. [^ds9r05]
- **Type:** Textual data-interchange and structured-data serialization format, published as an IETF Internet Standard/RFC and an Ecma/ISO syntax standard. [^ds9r05] [^xn2r3o]
- **Authority type:** **De-jure.** RFC 8259 is Internet Standard STD 90, while ECMA-404 is an Ecma standard maintained by TC39/TG1 and adopted internationally as ISO/IEC 21778:2017. [^148qz0] [^y00drj] [^4yah5f]
- **Created by:** [Douglas Crockford](https://www.json.org/), CTO and co-founder of State Software, identified, named, constrained, and publicized JSON; [Chip Morningstar](https://en.wikipedia.org/wiki/Chip_Morningstar), Crockford’s State Software co-founder, participated in the first JSON-message experiment in April 2001. [^uywc7f] [^7d75mn] Crockford carefully describes his role as discovery rather than invention: “I identified it, gave it a name, and showed how it was useful.” [^em8l5a]
- **Created year:** **2001**, when Crockford says he made the discovery and when the first State Software message was exchanged; JSON.org followed in 2002. [^em8l5a] [^uywc7f]
- **Original publisher:** Crockford initially published the definition independently at **JSON.org**; the work originated commercially at State Software. [^uywc7f] [^7d75mn]
- **Maintained by:** The baseline is jointly stabilized by the **IETF/RFC Editor**, where [Tim Bray](https://www.tbray.org/) edited RFC 8259, and **Ecma TC39/TG1**, whose programme explicitly includes maintenance of ECMA-404. [^6ny1od] [^y00drj] TC39’s current chair group comprises Chris de Almeida of IBM and Rob Palmer of Bloomberg, with Aki Rose Braun and Samina Husain serving as Ecma secretaries. [^vi0lgs]
- **Current version:** The current IETF standard is **RFC 8259 / STD 90**, December 2017. [^148qz0] The current published Ecma version is **ECMA-404, 2nd edition**, December 2017, while TC39’s live draft is labelled a planned **3rd edition / 8 December 2026**. [^mgg5x4] [^shl0vi] ISO/IEC 21778:2017 was reviewed and confirmed in 2023 and remains current. [^xn2r3o]
- **Lifecycle stage:** **Stable / Internet Standard / Published International Standard.** The IETF JSONbis working group concluded after RFC 8259 was published in December 2017. [^3rl0ka] [^kc5ijq]
- **License:** RFC 8259 is copyrighted by the IETF Trust and identified authors under BCP 78 and the IETF Trust Legal Provisions; extractable code components receive the relevant BSD-style treatment under those provisions. [^ktyu5e] [^a90pjq] ECMA-404 grants permission to copy, modify, prepare derivative works, and distribute the text without fee or royalty, subject to preservation of Ecma’s attribution and change notices. [^8nxz0o]
- **Canonical URLs:** [RFC 8259 / STD 90](https://www.rfc-editor.org/rfc/rfc8259.html) for Internet interchange semantics and [ECMA-404](https://tc39.es/ecma404/) for the syntax grammar. [^4xvng7] [^8nxz0o]

# Why It Matters

## What it unlocks

- **A language-neutral interchange layer.** RFC 8259 explicitly describes JSON as language-independent and records use across JavaScript, Java, C, C#, Go, PHP, Python, Ruby, Erlang, Lisp-family languages, and others. [^beix7t]
- **Low-friction browser/server applications.** Crockford described JSON as having “become the X in Ajax,” while Yahoo developers reported that JSON APIs made applications faster and easier to write than their XML equivalents. [^s3i3cn] [^9ec4ex]
- **A common API substrate without mandatory code generation.** Producers and consumers can exchange structured values without first adopting a shared object model or compiler, which made public REST APIs and loosely coupled integrations much cheaper to publish. [^s3i3cn] [^mh3npw]
- **Composable standards above a minimal core.** JSON Schema adds machine-readable structural constraints; JSON Pointer and Patch add addressing and mutation; JSON-LD adds linked-data semantics; and JOSE/JWT adds signed, encrypted, or integrity-protected claims. [^27kolv] [^jk0a4w] [^xda0tl] [^1d5dpa]
- **Procurement portability.** UK government guidance says REST APIs should use the JSON Data Interchange Standard where possible, while Canadian API rules require JSON or JSON-based representations wherever possible. [^mh3npw] [^u0auiv]

## What impact it has had

- **It displaced [[projects/Emergent-Innovation/Standards/Extensible Markup Language|XML]] as the normal public-web payload.** Crockford recalled that Ajax developers found XML tedious and JSON easy, and the Library of Congress characterizes JSON as very widely used in web applications and adopted by nearly all of a cited top-ten API set. [^38vq0v] [^180r94]
- **It became part of language runtimes rather than an optional add-on.** Browsers expose built-in `JSON.parse` and `JSON.stringify`; Python, Go, PHP, and .NET ship standard JSON facilities. [^cv3gqj] [^54ongs] [^v0g1x0] [^6oyk9v] [^ydw634]
- **It became a foundation for security and identity infrastructure.** JWT represents claims as JSON objects inside JWS or JWE structures, making JSON part of the OAuth/OpenID deployment stack. [^trw0pl]
- **It became a policy default.** UK guidance calls JSON the first choice for web APIs, Canada mandates JSON-oriented message structures where possible, and US federal open-data inventories are published as `data.json` under DCAT-US. [^d6ffoj] [^u0auiv] [^6nv7g2]
- **It did not win every workload.** gRPC defaults to Protocol Buffers for typing, backwards compatibility, size, and performance; CBOR and MessagePack deliberately offer more compact binary representations; Cap’n Proto eliminates a conventional encode/decode step. [^lz7wzt] [^jpzj23] [^oe6uda] [^8g0yzb] [^8ff832]

# Position in the Ecosystem Stack

## What it depends on

- **ECMAScript / ECMA-262:** JSON’s object, array, string, number, boolean, and null syntax was derived from JavaScript object literals as standardized in ECMAScript. [^beix7t]
- **Unicode:** JSON strings are sequences of Unicode characters, although malformed or unpaired surrogate handling remains a source of parser divergence. [^v8smf7] [^ke21u5]
- **UTF-8:** RFC 8259 requires JSON exchanged outside a closed ecosystem to use UTF-8. [^v8smf7]
- **IEEE 754 binary64 as an interoperability floor:** The grammar does not impose a number range, but RFC 8259 says broad interoperability is obtained by staying within binary64 precision and, for exact integers, the range from `-(2^53)+1` to `(2^53)-1`. [^32lsm4]
- **Internet media-type conventions:** The RFC lineage registered and maintains `application/json`; RFC 4627 was the original media-type specification superseded by RFC 7159 and then RFC 8259. [^ds9r05]

## What depends on it

- **JSON Schema** — Defines a JSON-based media type for describing and validating the structure of JSON documents. [^27kolv]
- **OpenAPI** — Models an API description as a JSON object that may be serialized in JSON or YAML. [^pq1tb3]
- **JSON-RPC 2.0** — Defines transport-independent RPC request, response, and error structures using JSON values. [^d9y3uj] [^f0m70i]
- **JSON-LD 1.1** — Adds RDF and linked-data semantics while retaining valid JSON serialization. [^xda0tl]
- **GeoJSON** — Encodes geographic geometries, features, and feature collections as JSON objects. [^tpzm6g]
- **JWT / JOSE** — Encodes claims and security metadata as JSON objects inside signed or encrypted containers. [^1d5dpa]
- **JSONPath** — Standardizes query expressions over JSON values and explicitly inherits JSON’s duplicate-name and Unicode ambiguities. [^2kkles]
- **Activity and government-data profiles:** Standards such as DCAT-US use JSON serializations as an operational publication and exchange layer. [^6nv7g2]

## Companion specs

The most important companions are **I-JSON (RFC 7493)**, which rules out dangerous but technically legal constructs such as duplicate member names; **JSON Pointer (RFC 6901)** for identifying a value inside a document; **JSON Patch (RFC 6902)** and **JSON Merge Patch (RFC 7396)** for mutation; **JSON Text Sequences (RFC 7464)** for record-oriented streaming; and **JSON Canonicalization Scheme (RFC 8785)** for deterministic signing and hashing. [^t0b67c] [^jk0a4w] [^8p70gx] [^w8bltf]

**Strategic positioning:** JSON owns the human-inspectable, schema-optional interchange layer between programming-language objects and higher-level protocols; competitors therefore tend to attack its weak points—size, typing, canonicality, streaming, or parser consistency—rather than attempting to dislodge its universal tooling footprint. [^vkb83v] [^oe6uda] [^8g0yzb]

# Lineage

## Predecessors

- **JavaScript/ECMAScript object literals** — Supplied JSON’s recognizable object and array notation, but executable JavaScript allowed functions, identifiers, comments, and evaluation behavior unsuitable for language-neutral data interchange. [^beix7t] [^hz412q]
- **XML** — Brought mature namespaces, schemas, mixed content, and document tooling, but browser developers found it verbose and tedious for application-state exchange; JSON inherited neither its document model nor its extensibility machinery. [^s3i3cn] [^38vq0v]
- **Ad-hoc JavaScript-literal transport** — Netscape developers were reportedly sending JavaScript arrays as data as early as 1996, but Crockford’s contribution was to name, constrain, document, and promote an interoperable subset. [^em8l5a] [^zgg0e2]
- **Lisp/Rebol-style data-as-program notation** — Crockford identifies Rebol and Lisp-like homoiconicity as conceptual influences, while deliberately reducing JSON to a small set of universal data structures. [^zgg0e2]

## Parallel efforts

- **YAML** — Bets on human-authored configuration, comments, anchors, and a richer information model; YAML 1.2 deliberately makes JSON a subset, so it complements and competes with JSON rather than cleanly replacing it. [^m5kpc4] [^i6wfid]
- **Protocol Buffers** — Bets on schemas, generated native bindings, compact binary messages, and controlled evolution; Google describes it as “like JSON, except it’s smaller and faster.” [^vkb83v]
- **MessagePack** — Preserves a JSON-like schema-free model but serializes it in a smaller binary representation. [^8g0yzb]
- **CBOR** — Provides an IETF-standard binary data model designed to be more compact than JSON and better suited to constrained systems. [^oe6uda]
- **BSON** — Extends JSON-like documents into an ordered binary format and is distributed primarily through MongoDB’s driver ecosystem. [^ewe0y6] [^219yvb]

## Likely successors

No universal successor is visible: JSON’s installed base and role as a lowest-common-denominator text format remain stronger than any single alternative’s distribution. [^180r94] The likely future is **specialization around JSON**, not wholesale replacement—CBOR or MessagePack for compact transport, Protobuf/Avro for typed internal systems, I-JSON/JCS for security-sensitive exchange, and JSON Schema or the proposed JSON Structure family for richer contracts. [^oe6uda] [^8g0yzb] [^8hiucz] [^w8bltf] [^h1qyp0]

# Governance & Stewardship

## Editors, chairs, and sponsoring partners

[Douglas Crockford](https://www.json.org/) wrote RFC 4627 and the overwhelming majority of the text inherited by later RFCs. [^ds9r05] [Tim Bray](https://www.tbray.org/) served as editor of RFC 7159 and RFC 8259 on behalf of the IETF JSON and JSONbis processes. [^6ny1od] [^h6cfok] The original IETF JSON working group was chaired by Matthew A. Miller and Paul E. Hoffman; JSONbis was chaired by Miller, with Alexey Melnikov as responsible area director during its final period. [^32im8l] [^i7r363]

On the Ecma side, Douglas Crockford was ECMA-404’s original project editor; John Neumann chaired TC39 during the 2013 IETF/Ecma dispute, and Allen Wirfs-Brock was ECMA-262 project editor. [^0hx092] Wirfs-Brock identifies himself as project editor and lead author of ECMA-404’s 2017 second edition. [^v2yvfm] TC39/TG1 now formally maintains ECMA-404, under the broader TC39 chair group led by Chris de Almeida and Rob Palmer. [^y00drj] [^vi0lgs]

## Where decisions get made

The completed IETF base-format work is archived on the public `json@ietf.org` mailing list and IETF Datatracker; the original JSON and JSONbis groups are concluded. [^32im8l] [^i7r363] Ecma syntax maintenance occurs through TC39/TG1, TC39 meeting agendas and notes, and the `tc39/ecma404` and `tc39/ecma262` GitHub repositories. [^y00drj] [^yw5y9t] [^bwq3jm] Active higher-layer work, particularly JSON Schema, now occurs in the IETF JSON Schema working group, its mailing list, Zulip channel, meetings, and Datatracker documents. [^v4dieb] [^xb3la0]

## Pace and versioning

The foundational standard moved from JSON.org in 2001–2002 to RFC 4627 in 2006, ECMA-404 first edition in 2013, RFC 7159 in 2014, and aligned RFC 8259/ECMA-404 second editions in 2017. [^2skgu7] [^rp4l3h] RFCs are immutable and superseded by new RFC numbers; Ecma publishes numbered editions, while TC39 can maintain a live draft between formal General Assembly editions. [^148qz0] [^shl0vi] The base format has consequently evolved on a multi-year—not annual—cadence, while adjacent JSON standards continue to move more quickly. [^d83zi0] [^3dme2h]

## Stewardship transition

The transition was gradual rather than a single ceremonial handoff. Crockford first published the format independently, then authored the 2006 IETF RFC; in 2013, Ecma TC39 published ECMA-404 while the IETF revised RFC 4627, producing a temporary two-standard conflict. [^uywc7f] [^6pe106] [^umj6lw] W3C’s Technical Architecture Group warned that two slightly different specifications could create industry confusion and interoperability problems, while Ecma asked the IETF to normatively defer to ECMA-404’s grammar. [^g6bo8y] [^03oowg] The eventual settlement was parallel stewardship: ECMA-404 defines syntax, RFC 8259 adds semantic and interoperability guidance, and both texts promise an identical grammar and coordinated correction of inconsistencies. [^8nxz0o] [^b8wkww]

That transition changed JSON from a reputation-governed, creator-led convention into a de-jure standard with public working-group procedure, liaison politics, immutable RFC publication, and an Ecma/ISO track. [^3rl0ka] [^4yah5f] It also separated political responsibility: the IETF governs Internet-interchange guidance, while TC39 maintains the syntax and JavaScript-facing behavior. [^8nxz0o] [^y00drj]

## Political fault lines

The defining dispute was whether the IETF or Ecma should own the normative grammar, especially when ECMA-404 permitted any top-level JSON value while the then-IETF text retained the older object-or-array restriction. [^m673mn] Duplicate names were another fault line: working-group consensus acknowledged that they should not be used but stopped short of making them grammatically invalid, leaving implementations free to reject them, preserve all values, or apply last-value-wins behavior. [^jbru59] [^v8smf7] The coalition now holds because both standards promise syntactic alignment, but the underlying split—minimal permissive grammar versus safe interoperable profile—survives in the distinction between JSON and I-JSON. [^9n1poc] [^t0b67c]

# Adoption — by Tier

## Incumbents

- [ECMAScript `JSON`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON) — The built-in browser and JavaScript-runtime implementation of parsing and serialization. [^s8vbsf]
- [Python `json`](https://docs.python.org/3/library/json.html) — Python’s standard-library encoder and decoder, with hooks for custom integer and floating-point handling. [^54ongs]
- [Jackson](https://github.com/FasterXML/jackson) — The dominant JVM data-binding, streaming-parser, and generator suite, and Spring Boot’s preferred default mapper. [^e9gxzh] [^mix75z]
- [System.Text.Json](https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/overview) — Microsoft’s built-in high-performance, UTF-8-oriented JSON stack for modern .NET. [^ydw634]
- [Go `encoding/json`](https://pkg.go.dev/encoding/json) — Go’s standard encoder/decoder, historically defined against RFC 7159 and now complemented by an RFC 8259-oriented v2 API. [^v0g1x0] [^tnn4m3]
- [PHP JSON extension](https://www.php.net/manual/en/book.json.php) — PHP’s core, always-enabled JSON implementation. [^h5rd5j] [^6oyk9v]

### [ECMAScript JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON)

**Steward:** Ecma TC39 specifies the JavaScript-facing `JSON` object, while browser and server-runtime vendors implement it; TC39 also maintains ECMA-404’s syntax. [^m7s6a3] [^1lvo14]  
**Coverage of the spec:** The namespace exposes `JSON.parse` and `JSON.stringify`, with reviver, replacer, and custom `toJSON` behavior layered above the base interchange grammar. [^s8vbsf] [^9740sr]  
**Adoption signal:** The API is built into browsers and JavaScript environments rather than distributed as an optional library. [^cv3gqj]  
**Why it matters:** JavaScript supplied JSON’s original syntax and remains its strongest distribution channel, setting practical expectations for duplicate properties, numeric conversion, and serialization behavior. [^loii8j] [^beix7t]

### [Jackson](https://github.com/FasterXML/jackson)

**Steward:** FasterXML and its contributor community maintain Jackson independently of the JSON standards bodies. [^e9gxzh]  
**Coverage of the spec:** Jackson provides streaming parsing/generation, object-to-JSON data binding, and modules for adjacent formats including CBOR, Smile, XML, YAML, Avro, and Protobuf. [^e9gxzh]  
**Adoption signal:** Spring Boot identifies Jackson 3 as its preferred and default JSON library, and Spring controllers render JSON by default when Jackson is present. [^mix75z] [^d45kdt]  
**Why it matters:** Jackson controls a major enterprise-Java distribution channel, translating the minimal JSON model into strongly typed JVM application objects. [^e9gxzh] [^mix75z]

### [System.Text.Json](https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/overview)

**Steward:** Microsoft maintains System.Text.Json as part of .NET, positioning it as the platform-native successor for many workloads previously served by Json.NET. [^ydw634]  
**Coverage of the spec:** It provides UTF-8 readers and writers, serializers, customization APIs, and an in-memory DOM; Microsoft emphasizes high performance and low allocation over maximal feature breadth. [^ydw634] [^p8v8pt]  
**Adoption signal:** It ships in the .NET platform rather than requiring a third-party package. [^ydw634]  
**Why it matters:** Platform bundling gives Microsoft leverage over default JSON behavior across ASP.NET and the broader .NET ecosystem. [^p8v8pt]

## Challengers

- [simdjson](https://simdjson.org/) — SIMD-accelerated, fully validating C++ parser targeting gigabytes-per-second workloads. [^3rb8uh]
- [Json.NET / Newtonsoft.Json](https://www.newtonsoft.com/json) — Feature-rich .NET library that remains one of NuGet’s most-downloaded packages despite Microsoft’s platform-native alternative. [^eeg76a] [^m2ngf7]
- [RapidJSON](https://github.com/Tencent/rapidjson) — Tencent-backed C++ SAX/DOM parser and generator with optional SSE acceleration. [^hk3n62]
- [nlohmann/json](https://nlohmann.github.io/json/) — Header-oriented “JSON for Modern C++” that prioritizes idiomatic C++ ergonomics. [^khb5d9] [^46y1iv]
- [Gson](https://github.com/google/gson) — Google-maintained Java object/JSON serialization library and a continuing alternative to Jackson. [^orm3r0] [^wmn4bt]
- [Serde JSON](https://github.com/serde-rs/json) — Strongly typed JSON integration for Rust’s generic Serde serialization framework. [^0m3t26]

### [simdjson](https://simdjson.org/)

**Steward:** The simdjson open-source project maintains the C++ implementation independently of IETF and Ecma, competing on parser architecture rather than grammar ownership. [^3rb8uh]  
**Coverage of the spec:** It fully validates JSON, validates UTF-8, supports DOM and on-demand processing, and applies SIMD and microparallel algorithms to parsing. [^3rb8uh]  
**Adoption signal:** Named users include Node.js, ClickHouse, Meta Velox, Google Pax, Microsoft FishStore, Apache Doris, StarRocks, Milvus, and Ladybird. [^h67gtx] [^pxsd3x]  
**Why it matters:** simdjson demonstrates that text-format compatibility need not imply low throughput, weakening the performance case for abandoning JSON in data-intensive systems. [^3rb8uh]

### [Json.NET / Newtonsoft.Json](https://www.newtonsoft.com/json)

**Steward:** James Newton-King, the Newtonsoft project, and the .NET Foundation maintain Json.NET as an independent, early .NET JSON implementation. [^m2ngf7]  
**Coverage of the spec:** It supports serialization, deserialization, LINQ-style document access, converters, and integrations for JSON Patch and ASP.NET content negotiation. [^f8le8q] [^n2med6]  
**Adoption signal:** The project reports more than one billion downloads, while the NuGet profile records billions of downloads and tens of thousands of dependent packages. [^eeg76a] [^m2ngf7] [^n2med6]  
**Why it matters:** Json.NET represents the mature, feature-rich compatibility coalition that Microsoft must accommodate while promoting System.Text.Json. [^f8le8q] [^eeg76a]

### [nlohmann/json](https://nlohmann.github.io/json/)

**Steward:** Niels Lohmann and community contributors maintain the project as an independent modern-C++ implementation. [^khb5d9]  
**Coverage of the spec:** The library maps JSON values to idiomatic C++ operators and containers and can be integrated through a single primary header. [^khb5d9] [^46y1iv]  
**Adoption signal:** Its releases continue through the 3.x line, including version 3.12.0. [^6frzek]  
**Why it matters:** It competes less on raw parsing speed than on API ergonomics, making JSON feel native in a language that has no built-in dynamic object model. [^neg1m9]

## Innovators

- [orjson](https://github.com/ijl/orjson) — Rust-backed Python library combining strictness, NumPy/dataclass support, and substantially lower latency than Python’s standard module. [^giems1]
- [yyjson](https://github.com/ibireme/yyjson) — Portable ANSI C parser/writer pursuing gigabyte-per-second performance without explicit SIMD. [^zs5000] [^mio4dl]
- [sonic-rs](https://github.com/cloudwego/sonic-rs) — SIMD-based Rust library supporting typed Serde conversion, selective field extraction, and lazy iteration. [^xiuw3k] [^izsd5p]
- [simd-json](https://github.com/simd-lite/simd-json) — Pure-Rust port of simdjson with Serde compatibility and fuzz/property-testing emphasis. [^5eutgx] [^aymjc2]
- [JSON5](https://github.com/json5/json5) — A human-oriented superset that experiments with comments and ECMAScript-like conveniences absent from JSON. [^dgu38i]
- [Hjson](https://github.com/hjson/hjson) — A “user interface for JSON” aimed at more comfortable human-authored configuration. [^kpttp1]

### [orjson](https://github.com/ijl/orjson)

**Steward:** The `ijl/orjson` contributor community maintains orjson as a third-party Python alternative rather than part of CPython’s standard library. [^giems1]  
**Coverage of the spec:** It parses and serializes JSON while adding native handling for Python dataclasses, datetimes, and NumPy values. [^giems1]  
**Adoption signal:** Its published benchmarks report consistently lower serialization and deserialization latency than Python’s `json` module. [^giems1] [^w33gd6]  
**Why it matters:** orjson shows how language-specific type support and a native-code core can outperform a ubiquitous standard implementation without changing the wire format. [^giems1]

### [yyjson](https://github.com/ibireme/yyjson)

**Steward:** YaoYuan/ibireme and contributors maintain yyjson under an independent open-source project. [^ss6cgc]  
**Coverage of the spec:** It provides reading and writing in portable C89, optional in-situ operation, and extensions covering JSON5, JSON Pointer, Patch, and Merge Patch. [^zs5000] [^ss6cgc]  
**Adoption signal:** Project benchmarks report parse and stringify throughput in the gigabytes-per-second range on modern CPUs. [^mio4dl]  
**Why it matters:** yyjson is the scalar counterargument to SIMD-first designs: careful memory layout and branch behavior can produce high throughput while retaining broad C portability. [^zs5000] [^ss6cgc]

### [sonic-rs](https://github.com/cloudwego/sonic-rs)

**Steward:** CloudWeGo maintains sonic-rs as a Rust, SIMD-oriented JSON project. [^xiuw3k]  
**Coverage of the spec:** It supports Serde-compatible typed deserialization, selective field extraction, and lazy array/object iteration, with UTF-8 validation enabled in its comparison methodology. [^xiuw3k] [^izsd5p]  
**Adoption signal:** The project publishes dedicated optimization documentation for on-demand parsing and container skipping. [^msmb9v]  
**Why it matters:** sonic-rs explores a frontier where applications avoid building a full document tree and instead extract only the fields required for a request or analytical query. [^msmb9v]

## Notable Holdouts

[gRPC](https://grpc.io/) supports alternative encodings but defaults to Protocol Buffers and explicitly recommends Protobuf for backwards compatibility, type checking, and performance. [^lz7wzt] [^jpzj23] [MessagePack](https://msgpack.io/) positions itself as JSON-like interchange that is “faster and smaller,” sacrificing native text readability. [^8g0yzb] [CBOR](https://www.rfc-editor.org/rfc/rfc8949.html) was designed to encode a JSON-adjacent model more compactly, particularly for constrained systems. [^oe6uda] [Cap’n Proto](https://capnproto.org/) rejects conventional textual serialization entirely in favor of a binary representation usable directly in memory, eliminating a separate encode/decode stage. [^8ff832]

# Critique & Open Disputes

- **Nicolas Seriot** ([independent security researcher](https://seriot.ch/security/parsing_json.html)) — “JSON’s apparent simplicity hides parser disagreement over duplicate keys, malformed Unicode, numbers, and invalid inputs, creating exploitable interoperability gaps.” [^853k36] [^iv0jn8]
- **Tim Bray** ([RFC 8259 editor](https://www.tbray.org/ongoing/When/201x/2017/12/14/RFC-8259-STD-90)) — “Protocol designers should prefer I-JSON to unconstrained RFC 8259 because base JSON still permits legal-but-dangerous constructs such as duplicate names.” [^9n1poc]
- **Anders Rundgren** ([IETF JSON participant](https://www.ietf.org/ietf-ftp/ietf-mail-archive/json/2018-04.mail)) — “Outside the IEEE 754 binary64 universe, JSON numbers provide almost no dependable cross-language interoperability.” [^0u4sgp]
- **mcyoung** ([independent systems writer](https://web.archive.org/web/20250830160551/https:/mcyoung.xyz/2024/12/10/json-sucks/)) — “JSON’s largest defect is not one syntax choice but the diversity of parser behavior across language ecosystems.” [^t987ee]

The editors themselves acknowledge that duplicate names produce unpredictable behavior, number precision may vary by implementation, and malformed Unicode or oversized inputs can damage interoperability. [^v8smf7] [^jf4oym] Bray additionally calls the absence of a date type a design error and records persistent pressure for comments, especially when JSON is used as configuration rather than interchange. [^u7iwot]

The archived standards conflict centered on whether Ecma should own the grammar, whether top-level scalar values were valid, and whether duplicate names should be prohibited rather than merely discouraged. [^03oowg] [^m673mn] [^jbru59] The compromise preserved permissive JSON and created stricter profiles instead of breaking the installed base. [^t0b67c] [^9n1poc]

# Frontier & Open Questions

- **Will ECMA-404’s third edition remain purely editorial, or alter the division between ECMA-404 grammar and ECMA-262 parsing semantics?** TC39 editors and contributors working on the reopened ECMA-404 repository and ECMA-262 parsing refactor will drive the answer; a third-edition draft is targeted for December 2026. [^shl0vi] [^bwq3jm]
- **Can JSON Schema finally become an IETF Proposed Standard without fragmenting its widely deployed dialects?** Lisa Dusseault, Austin Wright, Henry Andrews, chair Paul Hoffman, and the JSON Schema working group are advancing `draft-ietf-jsonschema-json-schema-04`, but the draft warns implementers not to replace deployed versions yet. [^1dqyob] [^cb4a3n] [^v4dieb]
- **Will JSON Structure complement or compete with JSON Schema?** Clemens Vasters’ draft proposes strict typing, modularity, and determinism, with separate validation, relation, import, and semantic-annotation extensions. [^h1qyp0] [^4sx8a2] [^n1ozr2]
- **Should parsers expose source text and immutable parsing modes to avoid precision loss and mutation hazards?** Richard Gibson’s source-text proposal reached TC39 Stage 4 for the 2026 ECMAScript edition, while the newer JSON.parse Options proposal was at Stage 2.7 in November 2026. [^p8cuf8] [^twp6yp] [^fzig6a]
- **Will secure protocols converge on I-JSON plus canonicalization rather than raw JSON?** RFC 7493 and JCS already eliminate duplicate properties, constrain strings and numbers, and provide deterministic property ordering, making their adoption a protocol-design question rather than a base-syntax revision. [^t0b67c] [^w8bltf]
- **Can duplicate-key behavior ever be tightened without breaking deployed software?** The IETF concluded that duplicate names should be avoided but retained permissive grammar, while ECMAScript commonly applies last-value-wins behavior and other parsers reject or preserve duplicates. [^jbru59] [^loii8j] [^v8smf7]

# Media, Voices, and Coverage

## Editor & Maintainer Voices

- **[Douglas Crockford — “The Discovery of JSON”](https://nofluffjuststuff.com/blog/douglas_crockford/2008/01/the_discovery_of_json)** — Crockford’s concise first-person account of finding, naming, and publicizing the format in 2001. [^em8l5a]
- **[Douglas Crockford — “JSON: The Fat-Free Alternative to XML”](https://www.json.org/fatfree.html)** — The canonical argument for JSON as a simpler distributed-application format and “the X in Ajax.” [^s3i3cn]
- **[Tim Bray — “The Last JSON Spec”](https://www.tbray.org/ongoing/When/201x/2017/12/14/RFC-8259-STD-90)** — The RFC 8259 editor explains the IETF/Ecma détente and recommends I-JSON for new protocols. [^9n1poc]
- **[Tim Bray — “JSON Redux AKA RFC 7159”](https://www.tbray.org/ongoing/When/201x/2014/03/05/RFC7159-JSON)** — A candid account of duplicate keys, broken Unicode, and the “standards-organization kitten-fight.” [^umj6lw]
- **[TC39 ECMA-404 draft](https://tc39.es/ecma404/)** — The live syntax text and the best surface for tracking the planned third edition. [^shl0vi]

## Implementer Coverage

- **[simdjson](https://simdjson.org/)** — Performance research, parser architecture, bindings, and named production deployments. [^pxsd3x]
- **[Microsoft System.Text.Json documentation](https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/overview)** — Microsoft’s design priorities around UTF-8, allocation, DOM access, and .NET platform integration. [^ydw634]
- **[Spring Boot JSON documentation](https://docs.spring.io/spring-boot/reference/features/json.html)** — A useful signal for which JVM JSON libraries become enterprise defaults. [^mix75z]
- **[orjson](https://github.com/ijl/orjson)** — Detailed performance and correctness comparisons across Python JSON libraries. [^giems1]

## Critic Coverage

- **[Nicolas Seriot — “Parsing JSON is a Minefield”](https://seriot.ch/security/parsing_json.html)** — The essential parser-differential and security critique, including the CouchDB duplicate-key exploit pattern. [^853k36]
- **[mcyoung — “Nobody Gets Fired for Picking JSON, but Maybe They Should?”](https://web.archive.org/web/20250830160551/https:/mcyoung.xyz/2024/12/10/json-sucks/)** — A systems-level critique of parser diversity, human readability, and underspecified edge behavior. [^t987ee]

## Conferences & Working Group Forums

- **[IETF JSON mailing-list archive](https://mailarchive.ietf.org/arch/browse/json/)** — The record of duplicate-name, number, Unicode, and IETF/Ecma disputes. [^i7r363]
- **[IETF JSON Schema working group](https://datatracker.ietf.org/wg/jsonschema/about/)** — The active standards forum for the most strategically important contract layer above JSON. [^v4dieb]
- **[TC39](https://tc39.es/)** — The forum for ECMA-404 maintenance and JavaScript-facing evolution such as source-preserving parse behavior, raw JSON, modules, and parse options. [^rn0qck] [^p8cuf8] [^c0suek]

# Adjacent Specs and Standards

- **ECMAScript / ECMA-262** — Supplies JSON’s syntactic ancestry and specifies JavaScript’s built-in parsing and serialization behavior. [^1lvo14]
- **I-JSON / RFC 7493** — A safer interoperability profile that prohibits duplicate member names and constrains Unicode and numeric behavior. [^t0b67c]
- **JSON Schema** — Adds reusable structural description, validation, references, vocabularies, and dialects to otherwise schema-free JSON. [^27kolv]
- **JSON Pointer / RFC 6901** — Identifies nested values inside JSON documents and underpins patching and many schema-reference mechanisms. [^jk0a4w]
- **JSON Patch / RFC 6902 and JSON Merge Patch / RFC 7396** — Define operation-based and merge-based document updates. [^jk0a4w] [^3bzl9l]
- **JSON Canonicalization Scheme / RFC 8785** — Produces deterministic JSON suitable for hashing and digital signatures. [^w8bltf]
- **CBOR / RFC 8949** — A compact binary representation with a JSON-adjacent data model for constrained and high-efficiency environments. [^oe6uda]
- **YAML 1.2** — A human-oriented superset that accepts JSON documents while adding comments and richer authoring constructs. [^m5kpc4]


***

# Sources

[^4xvng7]: 2017, Dec 13. [rfc-editor.org](https://www.rfc-editor.org/). [RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/info/rfc8259/). Updated: 2026, Nov 29. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[2]: 2017, Dec 01. [dl.acm.org](https://dl.acm.org/). [RFC 8259: The JavaScript Object Notation (JSON) Data ...](https://dl.acm.org/doi/pdf/10.17487/RFC8259). Updated: 2026, Nov 12. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[3]: 2005, Mar 06. [en.wikipedia.org](https://en.wikipedia.org/). [JSON - Wikipedia](https://en.wikipedia.org/wiki/JSON). Updated: 2026, Nov 29. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[4]: 2021, Feb 04. [ecma-international.org](https://ecma-international.org/). [ECMA-404](https://ecma-international.org/publications-and-standards/standards/ecma-404/). Updated: 2026, Oct 02. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[5]: [rfc-editor.org](https://www.rfc-editor.org/). [RFC Editor](https://www.rfc-editor.org/rfc/rfc8259.txt). Updated: 2026, May 07. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^2skgu7]: [ecma-international.org](https://ecma-international.org/). [ECMA-404, 2nd edition, December 2017](https://ecma-international.org/wp-content/uploads/ECMA-404.pdf). Updated: 2026, Nov 24. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[7]: [rfc-editor.org](https://www.rfc-editor.org/). [RFCs about JSON | RFC Editor](https://www.rfc-editor.org/subjects/json/). Updated: 2026, Nov 26. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^ds9r05]: [rfc-editor.org](https://www.rfc-editor.org/). [rfc8259 - RFC Editor](https://www.rfc-editor.org/rfc/inline-errata/rfc8259.html). Updated: 2026, Oct 27. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^rp4l3h]: 2024, May 07. [loc.gov](https://loc.gov/). [Sustainability of Digital Formats: Planning for Library of Congress Collections](https://loc.gov/preservation/digital/formats/fdd/fdd000381.shtml). Updated: 2026, Nov 14. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[10]: [ecma-international.org](https://ecma-international.org/). [The JSON Data Interchange Format](https://ecma-international.org/wp-content/uploads/ECMA-404_1st_edition_october_2013.pdf). Updated: 2026, Nov 26. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[11]: [json.org](https://www.json.org/). [JSON](https://www.json.org/json-en). Updated: 2026, Oct 07. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[12]: [ecma-international.org](https://ecma-international.org/). [The JSON Data Interchange Syntax](https://ecma-international.org/wp-content/uploads/ECMA-404_2nd_edition_december_2017.pdf). Updated: 2026, Nov 23. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[13]: 2017, Dec 01. [dl.acm.org](https://dl.acm.org/). [RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format | Guide books](https://dl.acm.org/doi/pdf/10.17487/RFC8259?download=true). Updated: 2026, Oct 31. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[14]: [datatracker.ietf.org](https://datatracker.ietf.org/). [draft-ietf-jsonbis-rfc7159bis-03 - The JavaScript Object Notation ...](https://datatracker.ietf.org/doc/draft-ietf-jsonbis-rfc7159bis/03/). Updated: 2026, Nov 28. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[15]: 2024, May 07. [loc.gov](http://www.loc.gov/). [Sustainability of Digital Formats: Planning for Library of Congress Collections](http://www.loc.gov/preserv/digital/formats/fdd/fdd000381.shtml). Updated: 2026, Nov 04. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^em8l5a]: 2008, Jan 16. [nofluffjuststuff.com](https://nofluffjuststuff.com/). [The Discovery of JSON](https://nofluffjuststuff.com/blog/douglas_crockford/2008/01/the_discovery_of_json). Updated: 2026, Oct 05. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[17]: [json.org](https://www.json.org/). [JSON: The Fat-Free Alternative to XML](https://www.json.org/fatfree.html). Updated: 2026, Sep 25. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^uywc7f]: 2017, Sep 21. [twobithistory.org](https://twobithistory.org/). [The Rise and Rise of JSON](https://twobithistory.org/2017/09/21/the-rise-and-rise-of-json). Updated: 2026, Nov 13. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^7d75mn]: 2016, Nov 18. [mamund.site44.com](http://mamund.site44.com/). [The JSON Saga](http://mamund.site44.com/rwcbook/the-json-saga/). Updated: 2026, Mar 10. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^cz6yxa]: 2026, Oct 12. [mytinyutils.com](https://mytinyutils.com/). [The History of JSON – Douglas Crockford, No Comments and the 2⁵³ …](https://mytinyutils.com/blog/history-of-json). Updated: 2026, Nov 28. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[21]: 2022, Dec 20. [hackernoon.com](https://hackernoon.com/). [The History of JSON and the People That Created It](https://hackernoon.com/the-history-of-json-and-the-people-that-created-it). Updated: 2026, Nov 28. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[22]: 2012, Apr 01. [computer.org](https://www.computer.org/). [Discovering JavaScript Object Notation](https://www.computer.org/csdl/magazine/co/2012/04/mco2012040006/13rRUwfqpH5). Updated: 2026, Sep 27. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^6tfaav]: 2026, Mar 10. [scribd.com](https://www.scribd.com/). [The History and Impact of JSON | PDF - Scribd](https://www.scribd.com/presentation/43571533/jsonsaga). Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[24]: [historytools.org](https://www.historytools.org/). [Origins of JSON - History Tools](https://www.historytools.org/software/json-complete-history). Updated: 2025, Nov 04. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[25]: 2007, Mar 14. [en.wikipedia.org](https://en.wikipedia.org/). [Douglas Crockford - Wikipedia](https://en.wikipedia.org/wiki/Douglas_Crockford). Updated: 2026, Nov 16. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[26]: [json.org](https://www.json.org/). [The x in Ajax](https://www.json.org/json.pdf). Updated: 2026, Nov 24. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[27]: 2011, Oct 30. [es.slideshare.net](https://es.slideshare.net/). [Jsonsaga 100605143125-phpapp02](https://es.slideshare.net/slideshow/jsonsaga-100605143125phpapp02/9951569). Updated: 2026, Apr 21. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[28]: 2024, Mar 13. [glideapps.com](https://www.glideapps.com/). [Intro to JSON: The Internet's Standard Data Format](https://www.glideapps.com/blog/what-is-json). Updated: 2026, Nov 29. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[29]: [datatracker.ietf.org](https://datatracker.ietf.org/). [RFC 8259 - The JavaScript Object Notation (JSON) Data ...](https://datatracker.ietf.org/doc/rfc8259/). Updated: 2026, Nov 26. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[30]: [datatracker.ietf.org](https://datatracker.ietf.org/). [Concluded WG Javascript Object Notation Update (jsonbis)](https://datatracker.ietf.org/wg/jsonbis/history/). Updated: 2026, Oct 23. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^3rl0ka]: 2017, Dec 18. [datatracker.ietf.org](https://datatracker.ietf.org/). [Concluded WG Javascript Object Notation Update (jsonbis)](https://datatracker.ietf.org/group/jsonbis/history/). Updated: 2025, Oct 15. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[32]: [datatracker.ietf.org](https://datatracker.ietf.org/). [JavaScript Object Notation (json)](https://datatracker.ietf.org/wg/json/about/). Updated: 2026, Nov 25. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^32im8l]: [datatracker.ietf.org](https://datatracker.ietf.org/). [RFC 8259 - The JavaScript Object Notation (JSON) Data ...](https://datatracker.ietf.org/doc/html/rfc8259). Updated: 2026, Oct 30. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^6ny1od]: [datatracker.ietf.org](https://datatracker.ietf.org/). [Concluded WG Javascript Object Notation Update (jsonbis)](https://datatracker.ietf.org/wg/jsonbis/charter/). Updated: 2026, Sep 17. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^i7r363]: [datatracker.ietf.org](https://datatracker.ietf.org/). [Javascript Object Notation charter-ietf-json-02](https://datatracker.ietf.org/doc/charter-ietf-json/writeup/). Updated: 2026, Oct 20. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[36]: [datatracker.ietf.org](https://datatracker.ietf.org/). [JSON Schema (jsonschema)](https://datatracker.ietf.org/wg/jsonschema/about/). Updated: 2026, Nov 19. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[37]: [datatracker.ietf.org](https://datatracker.ietf.org/). [Tim Bray](https://datatracker.ietf.org/person/Tim%20Bray). Updated: 2026, Oct 17. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^v4dieb]: [datatracker.ietf.org](https://datatracker.ietf.org/). [Web-based Working Group email archives](https://datatracker.ietf.org/list/wg/). Updated: 2026, Nov 26. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^h6cfok]: [datatracker.ietf.org](https://datatracker.ietf.org/). [JSON Web Proofs (jwp)](https://datatracker.ietf.org/wg/jwp/about/). Updated: 2026, Nov 26. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[40]: [datatracker.ietf.org](https://datatracker.ietf.org/). [JSON Schema charter-ietf-jsonschema-01](https://datatracker.ietf.org/doc/charter-ietf-jsonschema/writeup/). Updated: 2026, Nov 16. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[41]: 2017, Dec 17. [tbray.org](https://www.tbray.org/). [ongoing by Tim Bray · The Last JSON Spec](https://www.tbray.org/ongoing/When/201x/2017/12/14/RFC-8259-STD-90). Updated: 2026, Oct 02. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[42]: [datatracker.ietf.org](https://datatracker.ietf.org/). [Javascript Object Notation Update charter-ietf-jsonbis-01](https://datatracker.ietf.org/doc/charter-ietf-jsonbis/writeup/). Updated: 2026, Oct 20. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[43]: [ietf.org](https://www.ietf.org/). [1wg-charters.txt](https://www.ietf.org/ietf-ftp/ietf/1wg-charters.txt). Updated: 2026, Oct 01. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[44]: [pkg.go.dev](https://pkg.go.dev/). [json package - encoding/json](https://pkg.go.dev/encoding/json). Updated: 2026, Nov 24. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[45]: [pkg.go.dev](https://pkg.go.dev/). [json](https://pkg.go.dev/encoding/json@go1.25.8). Updated: 2026, Aug 10. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^h5rd5j]: [docs.python.org](https://docs.python.org/). [JSON encoder and decoder — Python 3.15.2 documentation](https://docs.python.org/3/library/json.html). Updated: 2026, Nov 29. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^ydw634]: 2026, Aug 27. [developer.mozilla.org](https://developer.mozilla.org/). [Working with JSON - Learn web development | MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/JSON). Updated: 2026, Oct 03. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^e9gxzh]: 2025, Nov 20. [developer.mozilla.org](https://developer.mozilla.org/). [JSON - JavaScript | MDN - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON.). Updated: 2026, Oct 12. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[49]: [pkg.go.dev](https://pkg.go.dev/). [json](https://pkg.go.dev/encoding/json@go1.27.1). Updated: 2026, Oct 05. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^p8v8pt]: [pkg.go.dev](https://pkg.go.dev/). [Documentation ¶](https://pkg.go.dev/encoding/json@go1.25.6). Updated: 2026, Jan 16. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
