---
type: Explorations
title: "Hosting, Versioning, and Publishing Individual Agent Skills"
description: "Where each agent skill should live, how it gets its own version history, and how people outside the team install it, without spending a GitHub repo per skill."
lede: "A skill is a folder with a SKILL.md. Giving each one its own version history shouldn't mean 130 GitHub repos."
publish: false
date_created: 2026-11-28
date_modified: 2026-11-28
date_authored_initial_draft: 2026-11-28
date_authored_current_draft: 2026-11-28
date_authored_final_draft:
authors:
  - Michael Staton
augmented_with:
  - Claude Code on Claude Opus 5.5
at_semantic_version: 0.0.0.1
status: Open
tags:
  - Exploration
  - Agent-Skills
  - Skill-Packs
  - Source-Control
  - Distribution
site_uuid: be923b81-d889-4815-bceb-94256e735d2b
hex_code: k5qntg
---

# Hosting, Versioning, and Publishing Individual Agent Skills

## The question

We have about 130 agent skills we wrote ourselves, spread across a dozen
repos. Each one should:

1. **Have one source of truth**, however many places it's used in (a product's
   plugin, an MCP server's skill folder, a site's download page, a harness's
   skills directory).
2. **Be versioned on its own**, so `competitive-analysis` can move to 1.3.0
   without touching `git-conventions`.
3. **Be installable on its own** by people outside the team: developers, and
   business users picking skills by role or type of firm.

The decision is where the source lives (the host), how its history is kept
(source control), and how it reaches other people (publishing). Those three
don't have to be the same place.

## Why we don't already know

- **The obvious answer is wasteful.** A GitHub repo per skill gives each one
  its own history and install URL, but 130 repos clutter the org and turn
  every cross-skill change into 130 commits.
- **The Agent Skills spec says nothing about versions or publishing.** It
  defines what a skill is. Semver for skills is still an open proposal
  ([agentskills discussion #415](https://github.com/agentskills/agentskills/discussions/415)).
- **The registry market is new and split.** Several registries appeared in
  2026, and a skill listed on one usually isn't on the others
  ([Termdock, "Cross-Agent Skills: Why They're the New npm"](https://www.termdock.com/en/blog/cross-agent-skills-new-npm)).
  None has won.
- **Our skills today are copies, not references.** The inventory in the
  skill-packs exploration found a skill in up to six places, with copies that
  have drifted, and an agent getting whichever copy has the newest timestamp.

## What exists (web search, 2026-11-28)

| Kind | Examples | How a skill gets a version | Public install |
|---|---|---|---|
| Registry that hosts the skill | [ClawHub](https://docs.openclaw.ai/clawhub) (OpenClaw), [Tessl](https://docs.tessl.io/creating-skills-and-plugins/publish-and-update), [localskills.sh](https://localskills.sh/blog/private-skill-registry) | `clawhub skill publish ./my-skill --version 1.2.0`; ClawHub's `sync` publishes new skills as 1.0.0 and bumps the patch on each change. On Tessl, every publish is versioned and old versions stay | Yes, by name |
| Self-hosted or enterprise registry | [SkillHub](https://github.com/iflytek/skillhub) (open source), [JFrog](https://docs.jfrog.com/ai-ml/docs/skills-registry), [Cloudsmith](https://cloudsmith.com/product/formats/ai-skills), [TrueFoundry](https://www.truefoundry.com/docs/ai-gateway/skills/skills-registry) | `jf agent skills install <name> --version <v>` | Behind your own login |
| npm as the registry | [skillpm](https://dev.to/sbroenne/skillpm-package-manager-for-agent-skills-built-on-npm-3d31), [skill-as-npm-package template](https://github.com/RaoHai/agent-skill-npm-boilerplate) | Package semver | Yes |
| Directory that indexes git repos | [skills.sh / `npx skills`](https://github.com/vercel-labs/skills) (Vercel), SkillsMP, [skilld.dev](https://github.com/skilld-dev/skilld) | Whatever the repo has; no versions of its own | Yes, from a public repo. `--skill <name>` takes one skill from a repo of many |
| Index published on your own site | [Agent Skills discovery index](https://evilmartians.com/chronicles/publishing-agent-skills-discovery-index) (schema 0.2.0) | A sha256 digest per skill in one JSON file | Yes, from your domain |
| Harness marketplace | [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugins/create-marketplace) | The plugin's `version` | Yes. One `marketplace.json` lists many plugins, and a plugin's `source` can be a subfolder of another repo (`git-subdir`) |
| Git hosting built for many small repos | Cloudflare Artifacts (open beta) | Git history and tags, per repo | **No.** Every clone needs a repo token |

## Options

### Option A: a GitHub repo per skill

**Pros:** The simplest mental model. Each skill gets its own history, issues,
pull requests and install URL, and every tool on the list above can read it.
**Cons:** 130 repos in the org. A change that touches many skills (a
frontmatter rule, a renamed sibling) becomes many commits in many repos.
Mounting them as submodules makes the pseudomonorepo four levels deep.

### Option B: one repo, a version per skill

All skills stay in `lossless-agent-skills`. Each one carries its own version
in frontmatter (`metadata.version`), and a release is a tag named for the
skill (`competitive-analysis@1.3.0`), the way npm monorepos version many
packages in one repo. The same repo serves a `marketplace.json` with one
plugin per pack, and `npx skills add lossless-group/lossless-agent-skills
--skill <name>` already works against it.

**Pros:** One repo, one place to search, one commit for a cross-cutting
change. Per-skill versions and tags. No new tooling to adopt.
**Cons:** History for one skill means filtering the repo's log by path.
Issues and pull requests are shared across all skills. Needs a small release
script to bump versions and cut tags.

### Option C: publish to a registry

Keep the source wherever it is (A or B) and publish each skill to a registry,
ClawHub or Tessl most likely, from CI on every tag.

**Pros:** Registries do what GitHub doesn't: versions you can install by
number, search, install counts, and (on Tessl, with Snyk) security scanning.
They're where outsiders who don't use GitHub go looking.
**Cons:** The market is split, so one registry reaches only part of it. A
publish step to keep in CI. The registry company may not last; the source
must never live only there.

### Option D: npm packages

Each skill ships as a scoped package (`@lossless-group/skill-…`) through a
tool like skillpm.

**Pros:** Real semver, dependencies between skills, a registry that will be
around for years. We already publish to JSR (`@lossless-group/lfm`).
**Cons:** Makes business users install Node to get a Markdown file. Package
churn for something that has no code. JSR is built for JS and TS modules, so
whether it suits a folder of Markdown is unverified.

### Option E: a Cloudflare Artifacts repo per skill

One `lossless-agent-skills` namespace in Artifacts, one repo per skill, and
nothing on GitHub but a single generated catalog repo.

**Pros:** Artifacts is built for millions of small repos, so 130 cost
nothing in clutter, and they fit in the monthly free tier (10,000 operations
and 1 GB-month; then $0.15 per 1,000 operations and $0.50 per GB-month). Each
skill gets its own history and tags. **Forks** give a cheap way to hold a
client's variant of a skill without copying it.
**Cons:** No anonymous read, so no one outside can install from it directly.
No issues, pull requests or browsing: it's storage, not a forge. Nothing
indexes it. It only works as a private source behind a public catalog that a
script rebuilds, which is a second system to keep running.

### Option F: publish an index from our own site

The `lossless-agent-skills` splash already renders a page per skill. Add the
discovery-index JSON (each skill's URL and digest) and serve the skill files
from the site.

**Pros:** We own the front door and the domain. An install button on each
skill page, written for a business reader. Cheap: the splash builds already.
**Cons:** Only tools that read the discovery index will find it. It's a way
to publish, not a place to keep history.

## Findings

- **Hosting, source control and publishing separate cleanly.** Every
  registry above takes a folder and a version; none cares where the folder's
  history lives. So the question "one repo per skill?" is only about source
  control, and per-skill versions don't require per-skill repos.
- **Per-skill versions inside one repo are the established answer** for many
  small units that change together: it's how npm monorepos release dozens of
  packages from one repo.
- **The Claude Code marketplace and `npx skills` both accept one repo with
  many skills**, so Option B costs nothing in install reach for developers.
- **Registries add what business users need and GitHub lacks**: search,
  versions by number, install counts, scanning. They also add a dependency on
  a young company.
- **Copies are the actual problem today**, not the hosting. Any option works
  only if the other places a skill appears are filled by a script from the
  source and never edited by hand. astro-knots-mcp's `sync-skills.mjs`
  already does this.
- **Artifacts' strength is forks, not hosting.** A fork per client for a
  skill with client-specific config is something none of the other options
  does well. Our current answer to that, a gitignored `config/private.json`,
  may already be enough.

## Making Option B work: history and endpoints for one folder

If every skill is a folder in one GitHub repo, each folder still needs what a
repo of its own would give it: a history, versions, and URLs to install from.
All of it can come from the one repo.

### History

- **Git already keeps it per folder.** `git log -- competitive-analysis/`
  lists only the commits that touched that skill. GitHub shows the same as a
  page: `github.com/lossless-group/lossless-agent-skills/commits/main/competitive-analysis`.
- **A `CHANGELOG.md` in each skill folder** gives the human-readable version,
  matching the `changelog-conventions` we use at repo level.
- **If one ever needs its own repo,** `git subtree split --prefix=<skill>`
  pulls out that folder with its full history. So choosing B doesn't rule out
  A or E later.

### Versions

- **The version lives in the skill's frontmatter** (`metadata.version`), so
  any copy says which version it is.
- **A release is a tag named for the skill.** Two naming conventions are in
  common use: `competitive-analysis@1.3.0` (npm monorepos) and
  `competitive-analysis/v1.3.0` (Go modules in subfolders). Pick one; the
  slash form sorts and filters better in `git tag -l 'competitive-analysis/*'`.
- **Each tag gets a GitHub Release** with that skill's changelog entry as its
  notes.
- **Tools can automate it.** release-please (`release-type: simple`, one
  entry per folder in `release-please-config.json`) bumps a folder's version,
  writes its changelog and tags it whenever commits touch that folder.
  Changesets does the same but expects a `package.json` per package. Both
  read Conventional Commits (`feat:`, `fix:`), which our `git-conventions`
  headers don't follow, so either we adapt the headers or write a short
  release script that reads ours.

### Endpoints

| Who | Endpoint |
|---|---|
| Claude Code | A plugin per pack in `marketplace.json`, `source: git-subdir` pointing at the pack folder (pinning to a tag or SHA: verify) |
| Any harness, via `npx skills` | `npx skills add lossless-group/lossless-agent-skills --skill competitive-analysis` |
| Pinned raw file | `raw.githubusercontent.com/lossless-group/lossless-agent-skills/<tag-or-sha>/competitive-analysis/SKILL.md`; jsDelivr's `cdn.jsdelivr.net/gh/<owner>/<repo>@<ref>/<path>` gives the same through a CDN (whether a tag containing `/` or `@` works there: verify) |
| A download | CI zips the folder on each tag and attaches it to that tag's Release, giving a stable `…/releases/download/<tag>/competitive-analysis.zip`. GitHub has no built-in per-folder archive, so this step is ours to add |
| Git users | `git clone --filter=blob:none --sparse …` then `git sparse-checkout set competitive-analysis` fetches only that folder |
| People on our site | The splash builds `/skills/<name>/` (exists), plus `/skills/<name>/SKILL.md`, a zip per version read from the tags, and the discovery index `/skills/index.json` with a digest per skill |
| Registries (Option C) | CI runs `clawhub skill publish ./<skill> --version <v>` or `tessl skill publish` on each tag |

The pattern: **one repo, one tag per skill release, and a CI job that turns
each tag into a Release, a zip, an updated index on the splash, and
optionally a registry publish.** Nothing about it needs a second repo. If
Artifacts forks are wanted later (Option E), the same job can `subtree split`
a skill and push it to its own Artifacts repo.

## Tentative direction

**B as the source of truth, with F and C for publishing:**

1. Every skill lives in `lossless-agent-skills`, in a pack folder, with
   `metadata.version` in its frontmatter and a tag per release.
2. The repo carries a `marketplace.json` (a plugin per pack) so developers
   install a pack or a single skill in one line.
3. The splash publishes the discovery index and an install button per skill.
4. CI publishes each tagged skill to one registry (ClawHub or Tessl, picked
   after a trial) for reach beyond GitHub.
5. Every other place a skill appears is generated from the source by a sync
   script.

**What would change this:**

- If a registry emerges as the clear default the way npm did, publish there
  first and treat the splash as secondary.
- If we need per-client variants of skills that `config/private.json` can't
  express, add Artifacts forks for those skills only (Option E, narrowly).
- If skills start depending on other skills by version, npm (D) handles
  dependencies better than tags do.

## Outcome

Open.

## Related

- [Organize Our Skills into Skill Packs](https://github.com/lossless-group/lossless-agent-skills/blob/main/context-v/explorations/Organize-Our-Skills-into-Skill-Packs.md): the inventory of all ~130 skills and Options A–E for skills shared between packs
- [Skill Name Collisions Across the Tree](https://github.com/lossless-group/lossless-agent-skills/blob/main/context-v/issues/Skill-Name-Collisions-Across-the-Tree.md): the renames to do before any of this publishes
- `cloudflare-artifacts-interface` skill: the Artifacts model, tokens and billing
- `ai-labs/studies/agent-skill-packs/`: profiles of four public packs and how each installs
