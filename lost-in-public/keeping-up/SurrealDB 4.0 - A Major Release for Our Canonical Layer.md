---
date_created: 2026-11-03
date_modified: 2026-11-28
title: SurrealDB 4.0 — A Major Release for Our Canonical Layer
lede: "SurrealDB 4.0 is out, and because it holds augment-it's shared canonical layer, a bad upgrade would reach client data."
slug: surrealdb-4-0-a-major-release-for-our-canonical-layer
tags: [Databases, Breaking-Changes, Security, AI-Agents, Agent-Memory, Model-Context-Protocol]
homepage: https://surrealdb.com/4
github_repo_url: https://github.com/surrealdb/surrealdb
og_favicon: https://surrealdb.com/assets/static/favicon-stop-choosing.BZXDGLvO.svg
og_last_fetch: 2026-11-22T04:45:34.000Z
---

https://surrealdb.com/releases/4.0

## Why This Matters

[[Tooling/Software Development/Databases/SurrealDB|SurrealDB]] 4.0.0 shipped November 3, 2026. It holds `augment-it`'s canonical layer: persons, organizations, affiliations and the observations log, shared across clients on one SurrealDB Cloud instance. A bad upgrade would reach client data.

The GitHub release body says only "Release v4.0.0," but the details are published: full [release notes](https://surrealdb.com/releases/4.0) and a [3.x to 4.0 guide](https://surrealdb.com/docs/operate/upgrading/3x-to-4x). The guide has since moved from its launch-day URL and was last revised November 24. On November 28 we reread both in full, including 4.0.1 (November 9), every behaviour change in the guide, and the bug-fix and security lists. We still haven't run 4.0 or connected to our instance for this post.

**Short version: don't upgrade yet.** Our JavaScript SDK would refuse a 4.0 server, the in-place upgrade can't be undone, and we still don't know which version production runs. The reread turned up two new items for the to-do list: the MCP image we run comes from an archived repo, and restoring from an export, our only way back from a bad upgrade, drops some access definitions.

## What's in 4.0

All of this is as SurrealDB describes it:

- **One executor.** The several query planners are replaced by a single executor that compiles statements to bytecode and caches the plan. A table's `SELECT` permission is planned together with the `WHERE`. Large scans run across threads, and sorts, groups and joins spill to disk past `SURREAL_MEMORY_LIMIT`.
- **PostgreSQL and MySQL dialects** over their own wire protocols, running against the same tables as SurrealQL, with pgvector's `vector` type and operators accepted.
- **`ALTER FIELD … MIGRATE EXISTING ROWS`**, which converts stored records on a type change. Each record converts when it's first read while a background job rewrites the table.
- **Sized numbers** (`u8` through `f32`) and new `date`, `time`, `timestamp`, `interval` and `bigdecimal` types. These only round-trip exactly over the new CBOR v2 protocol.
- **`BEGIN ISOLATION LEVEL SERIALIZABLE`** and `BEGIN READ ONLY`. SurrealKV refuses serializable outright rather than silently running weaker.
- **Smaller additions**, including named types (`DEFINE TYPE`), a `SPATIAL` index, stable file buckets with presigned URLs, cookie sign-in, `DEFINE API … SECURITY INVOKER`, and automatic retry of a single statement that loses a write conflict.
- **SurrealKV as the single storage engine.** RocksDB and IndexedDB are gone, and TiKV moved to a separate build.
- **SurrealML is removed.** A datastore that still holds a model won't start.
- **SurrealDS 1.0** for distributed storage in Enterprise and Cloud clusters, and **SurrealDB Earth**, a serverless offering on Cloudflare.

The [4.0 page](https://surrealdb.com/4) now pitches "the database and memory for every agent." It claims more than 240 fixes that no 3.x release contains, vector indexes built 7.4x faster, and filtered vector search down from 27 ms to 1.1 ms. We haven't verified these. The vendor's pages also disagree: the release notes say window functions work over the SQL dialects, while the 4.0 FAQ says they're refused.

### 4.0.1 (November 9)

The first patch is mostly about indexes:

- A `SELECT` inside a block, loop or function uses its index again for `WHERE field = $param`. In 4.0.0 it read the whole table, which slowed `DEFINE FUNCTION` and `DEFINE API` bodies. Results were correct either way, and parameters passed with a query weren't affected.
- An approximate KNN search (`<|K,EF|>`) on a field with no vector index is now an error. In 4.0.0 it returned no rows.
- The `LICENSE` file now names 4.0 under BSL 1.1 with a Change Date of 2030-11-03. 4.0.0 had shipped with 3.0's parameters.

## The Upgrade Is the Story

The guide is plainer than the marketing. The 4.0 page says every 3.x record stays readable, while the guide says the in-place upgrade is experimental and one-way:

- **Opt-in only.** A 4.0 node refuses a 3.x datastore and leaves its files untouched unless `SURREAL_EXPERIMENTAL_UPGRADE_FROM_3X=true` is set. Tooling for upgrading is "planned for SurrealDB 4.1."
- **No way back.** Once 4.0 opens a datastore, no 3.x release starts on it. The way back is restoring an export, or a copy of the data directory, which loses anything written on 4.0.
- **Start from the latest 3.3.** That's 3.3.5 (October 29). Our launch-day post said `surreal +3 db upgrade-check` would report what 4.0 refuses. No such command exists in 3.3.5, 4.0.1 or Surreal CLI 1.0.0; we checked all three. Upgrade tooling is "planned for SurrealDB 4.1." The check available today is to verify an export, then start 4.0 on a copy of the datastore.
- **Upgrade SDKs first.** JavaScript SDK releases before 2.1 refuse a 4.0 server. 4.0 also rejects the text-tagged datetimes, UUIDs and durations that some older Python, PHP and Go SDKs send.
- **Row order changes.** Without `ORDER BY`, rows arrive in any order, and `LIMIT` returns "some of the matching records, not the first ones by record id."
- **Indexes aren't rewritten.** They keep working, but some return wrong results until `REBUILD INDEX`. The ones that matter for us: B-tree indexes holding datetimes keep 3.x's text order, in which a whole second sorts after its own fractions. The guide also marks rebuilds as "optional" for faster `ORDER BY … LIMIT`, ranges and `count()`.

### What a Restore Actually Brings Back

Our rollback plan depends on exports, and the guide's export section has caveats:

- **`DEFINE ACCESS` with a signing key is not restored.** An export writes a placeholder for the key, and 4.0 refuses that placeholder. Access methods have to be defined again by hand afterwards.
- **`POST /import` now answers `422` on a partial import**, where it used to answer `200`. An import commits statement by statement and continues past a failure, so a "successful" restore on 3.x may already have been partial.
- **Table values in a 3.x dump are lost.** A value like `type::table('user')` exports as a bare name, and the import drops it.
- **`surreal export` against an HTTP/2 endpoint "such as SurrealDB Cloud"** was failing, and the fix ships in 4.0. The notes don't say whether a 4.0 CLI can export from a 3.x server, so we need to test how to take the export from our own instance before relying on it.

### Behaviour Changes, Checked Against Our Code

The guide lists more than 50 behaviour changes. Most concern features we don't use: vectors, full-text, buckets, extensions, the SQL dialects and views. These touch `augment-it`:

- **Compatibility levels split test from production.** An upgraded datastore stays at level 3 and behaves as before. A new 4.0 datastore starts at level 4, where a `SCHEMAFULL` table that holds records refuses a field change without `MIGRATE EXISTING ROWS`. Our CI resolver tests spawn a fresh in-memory server, so on 4.0 they'd run under rules production won't have until we raise it. A schema script could pass in production and fail in CI, or the other way round.
- **`UPSERT … WHERE`.** `setClientBrief` in `resolver.ts` upserts `relevance_briefs WHERE client = $client`. 4.0 decides whether to create a record from what matched rather than what was returned, and reports a schema error instead of silently writing nothing. Our call should behave the same, since it has no `RETURN NONE` and the table is schemaless, but it's the statement to test first.
- **Datetime index order.** `observations` has a `subject_predicate_time` index ending in `observed_at`. Ranges or `ORDER BY` served from that index can come back out of order until it's rebuilt on 4.0.
- **Writes that create a table need `DEFINE TABLE` permission.** A `VIEWER` user now gets an IAM error. That matters if we build the scoped MCP role the skill suggests.
- **Bearer tokens issued before the upgrade are refused.** We found no bearer access in the tree, but Cloud-side settings weren't checked.

We checked and ruled out: a top-level `RETURN` after other statements, as in our backfill scripts (only `RETURN` *inside* a transaction or `LET` value changed); `SPLIT`; `type::record` on strings; float-to-decimal equality; and BM25 scores.

## Checking Our Tree

Rechecked November 28 against `augment-it` at `2a44a59`:

| Layer | Version | Where |
|---|---|:---|
| JS SDK | `surrealdb@^2.0.4`, locked at 2.0.4 | `augment-it` root, `apps/person-enrichment`, `services/record-surrealdb-resolver` |
| Test server | v3.2.0, deliberately pinned | `.github/workflows/ci.yml` |
| Production | SurrealDB Cloud, **version not recorded in the docs we searched** | `Connecting-To-And-Using-SurrealDB` blueprint |
| MCP | `surrealdb/surrealmcp:latest`, `--pull always` | `scripts/mcp-surrealdb.sh` |

We found no other project in the tree using SurrealDB yet.

The "2.x" numbers are easy to misread. SDK 2.0.4 is the client, not the server, and the skill's note about `ORDER BY` calls it a "SurrealDB 2.x requirement" while CI tests against 3.2.0. That label may be a mix-up, or it may be accurate for production. Either way, it's the first thing to settle.

### The SDK Path Is Clear

`^2.0.4` permits the fix, but the lockfile still holds 2.0.4. The JavaScript SDK's releases since then:

- **2.1.0** (October 8) raised the maximum server version it accepts. That's the release the guide's "before 2.1" refers to.
- **2.2.0** (October 27) speaks CBOR v2 with 4.0, including sized numbers, and keeps its 3.x tests running against 4.0.
- **2.2.1** (November 3) added 4.0's new types, the `pgsql` and `mysql` methods, and URL-scoped endpoints. It also changed reconnects to retry without limit, capped at 20 seconds apart.
- **2.2.2** (November 4) is current. It runs the embedded Node and Wasm engines on 4.0.0.

The guide says 4.0-era SDKs work against 3.x servers as well, so the bump can ship and be tested on its own, before any server change.

### The MCP Image Is Orphaned

The [`surrealmcp`](https://github.com/surrealdb/surrealmcp) repository is archived. Its last push was July 31, 2026, and its last tagged release is the v0.4.0 pre-release from September 2025. Our script still pulls its `latest` image on every start.

SurrealDB moved MCP into the database in 3.1: `surreal db mcp` runs it over stdio, and a running server exposes it at `/mcp`. For Cloud, the docs point to a hosted SurrealDB MCP Server that adds organisation and instance management. 4.0 adds `--allow-mcp` and `--deny-mcp` to switch individual tools on or off.

The High-rated MCP statement-injection advisory, [GHSA-cr79-9p8r-p5wx](https://github.com/surrealdb/surrealdb/security/advisories/GHSA-cr79-9p8r-p5wx), names that built-in server. We didn't determine whether the archived image shares the flaw, but an archived image won't get a fix either way.

## The Security Argument Cuts the Other Way

Waiting has a cost. The 4.0.0 notes list 18 issues covering 23 GitHub advisories. Ten of the issues are rated High, and every one affects "`v3.3.5` and earlier" and is fixed only in 4.0. Among them:

- `REFERENCE ON DELETE` bypassing the target table's permissions
- computed fields with escaped names bypassing field-level `SELECT` permissions
- parameters shadowing `$auth`, `$access`, `$token` and `$session`
- `/export` ignoring table and field `SELECT` permissions
- DDL statements creating a namespace or database without authorization

Several of these are permission bypasses, and our instance separates clients with permissions. We haven't checked which of them our schema would actually expose.

Older advisories matter too. A critical cross-tenant issue for system users, [GHSA-w5v9-jc5f-5rmc](https://github.com/surrealdb/surrealdb/security/advisories/GHSA-w5v9-jc5f-5rmc), is fixed in 3.3.0. If production is below that, the patch is needed regardless of 4.0.

## What We Don't Know

- Which server version our Cloud instance runs.
- Whether Studio's one-click Cloud upgrade carries the same risks as self-hosting, beyond the notes saying the instance "updates and restarts automatically." The guide's opt-in variable is written for self-hosted nodes.
- Whether a 4.0 CLI can take an export from our Cloud instance while it still runs 3.x.
- Which of our access definitions use a signing key, and so wouldn't survive a restore.
- Whether the skill's `ORDER BY` projection rule still applies.

## What We'd Do

1. **Read the instance's version in Studio.** If it's below 3.3, plan that move first. Land on 3.3.5 either way.
2. **Bump the SDK to 2.2.2** and run the resolver tests against the current server. This stands alone and can ship now.
3. **Replace the MCP launcher.** Move `scripts/mcp-surrealdb.sh` to the built-in `/mcp` endpoint or the hosted Cloud server, off the archived image.
4. **Rehearse a restore before we need one.** Take an export, import it into a scratch instance, and list what came back missing, starting with access methods.
5. **Start 4.0.1 on a copy** with `SURREAL_EXPERIMENTAL_UPGRADE_FROM_3X=true`. In a rehearsal on synthetic data, this kept access methods that an export-and-restore dropped, record access included.
6. **Add `ORDER BY`** to the `LIMIT 1` queries where duplicates are possible: `findPairEdge` in `org-relations.ts`, the `has_tag` check, and the LinkedIn lookup in `person-resolver.ts`.
7. **Point CI at 4.0.1 on a branch,** and set the test database to compatibility level 3 (`DEFINE DATABASE … COMPATIBILITY 3`), so it matches production after the upgrade. The docs list 3 as a valid level, but we haven't confirmed that a fresh 4.0 datastore accepts it. The resolver tests spawn a throwaway in-memory server, which makes them a cheap first signal.
8. **Upgrade a copy first, then production.** Afterwards, rebuild `subject_predicate_time` and the other B-tree indexes.

The stakes still justify waiting for early reports and possibly the 4.1 tooling. Steps 2 through 4 don't depend on that wait, though, and the security list means we shouldn't wait indefinitely.

Sources: <https://surrealdb.com/releases/4.0> · <https://surrealdb.com/docs/operate/upgrading/3x-to-4x> · <https://surrealdb.com/4> · <https://github.com/surrealdb/surrealdb.js/releases> · <https://github.com/surrealdb/surrealmcp> · <https://surrealdb.com/docs/integrate/ai-agents/mcp/embedded>
