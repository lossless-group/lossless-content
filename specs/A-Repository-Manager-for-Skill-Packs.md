---
title: "A Repository Manager for Skill Packs"
lede: "See who changed which agent skill, what the change means, and which copy on your machine is the real one."
date_created: 2026-12-03
date_modified: 2026-12-07
date_authored_initial_draft: 2026-12-03
date_authored_current_draft: 2026-12-03
date_authored_final_draft:
date_first_published:
date_last_updated: 2026-12-07
at_semantic_version: 0.0.1.1
authors:
  - Michael Staton
augmented_with:
  - Claude Code on Claude Opus 5.5
category: Open-Specification
type: Specs
status: Spiked
publish: false
site_uuid: afbb79a7-a929-44bd-921e-2ee101084d49
hex_code: cd8j5z
tags:
  - Agent-Skills
  - Skill-Packs
  - Source-Control
  - Harness-Engineering
  - Context-Lakes
  - Open-Source
---

# A Repository Manager for Skill Packs

Part exploration, part spec. It says what we want, what already exists, and which small experiments ("spikes") would tell us what to build.

## Why care?

A **skill** is a folder of instructions an AI agent loads to do a job. A **skill pack** is a set of skills for one kind of work, such as running a VC firm or building our websites.

People will change packs to fit how they work. That's good, but soon nobody can answer four questions:

1. What changed?
2. Who has their own version, and how is it different?
3. Which changes should everyone get?
4. Which copy is my agent using right now?

Git already records most of the answers. No tool we found shows them for skill packs.

### The problem on one machine

Counted on one of our Macs on 2026-12-03, in the `context-v` skill folders of one monorepo:

| What we counted | Number |
|---|---|
| Skill folders | 100 |
| Different skill names | 74 |
| Names that appear more than once | 26 |
| Of those, names whose copies **don't match** | **20** |

Some copies may differ on purpose. Today we can't tell which.

On the same Mac, all 11 skill links for Gemini were broken. They pointed at a folder we had renamed.

Our own sync script adds to the problem. When two copies share a name, it links the **most recently changed file**. Git resets file times on checkout, so a fresh download can make an old copy win.

## The main idea: packs come first

A content repo is a **context lake**: one place that many people and agents draw from. A skill repo is the same thing. So the **pack** is the main object, with its own page, history, versions and forks. A skill gets its own view inside its pack.

The manager tracks four places a skill can be:

| Place | Plain meaning | In git |
|---|---|---|
| **Trunk** | The official version | The pack's main branch |
| **Variant** | Someone's own version | A branch or a fork |
| **Checkout** | The one working copy on a machine | A clone |
| **Install** | What an agent loads | A link to the checkout |

Every screen and command compares two of these places.

## What we want

### 1. See the history

One timeline per pack: commits, branches, merges, changelog entries and releases. Filter it to one skill.

### 2. Let people work their own way

A variant belongs to one level of the chain in 8.

- Anyone can have a variant, as a branch or a fork.
- The manager lists every variant it can see, and how far each is ahead of or behind trunk.
- A person can offer a change to trunk, take a change from trunk, or mark a difference **"mine on purpose"** so it stops being flagged.
- It never force-pushes and never overwrites someone's work.

### 3. Show what a difference means

A line-by-line diff doesn't say what kind of edit was made or who it's for. Show both: the **kind of edit** and **how far it has traveled** (see 8). Diffs read like an edited document, with what was added, refined or removed. An AI may write a one-sentence summary, always labeled as AI-written and always next to the real diff.

### 4. One source, linked everywhere

One checkout per pack per machine. Every agent's skills folder links to it, except agents that edit themselves (see 7). A short instruction file tells agents how:

- Edit the checkout, never an install.
- Use the manager to link. It may use GNU Stow or plain symlinks underneath.
- Where links don't work, make a copy stamped with its source commit, so a stale copy can be spotted.

### 5. Stop second sources of truth

A `doctor` check that is **read-only by default**. It reports:

- two folders with the same skill name, and whether they match
- installs that point at the wrong copy, or at nothing
- copies edited by hand
- different skills that share a name

Each finding comes with a proposed fix. It changes nothing until a person approves, and it saves a backup first.

### 6. Work with any git host

Anything git itself can do should work on GitHub, GitLab, Bitbucket, Codeberg or a plain server. Forks, pull requests and release pages aren't part of git, so each host needs a small adapter. A host with no adapter still gets history, diffs and installs.

### 7. Reach every agent, including ones that edit themselves

Packs should be easy to use from Hermes, OpenClaw, Instinct, Town, Paperclip, Glen, Supermemory and whatever comes next. We shouldn't write a custom integration for each. Publish each pack through a few shared routes, and add a small adapter only where none works. **Spike G result (2026-12-03), from docs and source code, nothing installed:**

| Tool | Can it load our packs? | Does it edit skills? |
|---|---|---|
| Hermes | Yes: a folder, GitHub, or the older `/.well-known/skills/` web index | Yes, in place, **even in linked outside folders it can write to** |
| OpenClaw | Yes, from local folders. Its git install takes one skill per repo, so not packs | Yes, its learning tool uses its own folder |
| Paperclip | Yes, from GitHub or an allowed folder. Rejects links that lead outside | Yes by default; GitHub skills are read-only until forked |
| Glen | Only by copying skills in through its MCP server | Yes |
| Town | Not proven. Accepts outside MCP servers, so it may work | Yes |
| Instinct | Not found; no developer docs | Not found |
| Supermemory | No, it stores searchable memory. A one-way copy only | No |

Build these routes, in order:

1. **A plain git repo linked into local folders.** Hermes, OpenClaw, Claude Code, Codex.
2. **The same repo, installable from a URL** as `skills/<name>/SKILL.md`. Paperclip, Hermes, `npx skills`. Keep a GitHub copy, since other hosts aren't proven there.
3. **A marketplace file.** Claude Code.
4. **A web index at `/.well-known/skills/` and `/.well-known/agent-skills/`.** The second is still a draft standard.
5. **An MCP server**, last. The MCP Skills extension is in beta, and Hermes and OpenClaw don't support it yet. Add a small adapter for Glen.

**Agents that rewrite their own skills need a different rule.** If their skills folder links straight to our checkout, their edits land in the official copy. Instead:

- Each self-editing agent gets **its own variant**: a branch in a separate working folder that only it writes to.
- Its edits are saved as commits under its own name, so they can be seen and undone.
- It can take updates from trunk and offer changes back. **A person approves anything that joins trunk.**
- Tools that keep memory rather than files get a one-way, stamped copy. Trunk stays the source.
- Never send a private pack to an outside service unless a person chose to.

### 8. Decide how far each edit should travel

GitHub and GitLab are built for code, where any commit might break the system, and a change is either merged or not. Skill and context edits are mostly added context. The useful question isn't "is this safe to merge?" It's **"who is this useful to?"**

**The chain**

> Public > Community > Organization > Team > Individual

An edit starts with the person or agent that made it. It moves outward one step at a time, as far as it's useful, and can stop anywhere. Stopping at Team is a finished result, not an unmerged branch. Updates flow the other way, from Public in to Individual.

| Level | Holds | Who accepts an edit here |
|---|---|---|
| **Public** | What's true for anyone | Pack maintainers |
| **Community** | What people in one field share, such as VC firms | Community stewards |
| **Organization** | One firm's way of working | Someone the firm names |
| **Team** | One group's habits | Anyone on the team |
| **Individual** | One person's, or one agent's, preferences | That person |

**The kinds of edit**

| Kind | Example | Usual path |
|---|---|---|
| **Concision** | Same meaning, fewer words | Moves outward easily. Its test: did any meaning get lost? |
| **Nuance**, scoped to who | "For seed rounds, skip the revenue section" | Stops at the group it's true for, and sits beside other nuances |
| **Feature change** | The skill does an existing step differently | Moves outward only if each wider group wants the new way |
| **Feature addition** | The skill can do something new | Can be offered to wider groups as an option |

Two more to consider: **Correction** (it was wrong, so it should travel the whole chain) and **Removal** (it no longer applies to this group). The tool suggests a kind and a level, and a person can change either.

**Content that coexists**

Two nuances can both be right for different people, so merging shouldn't have to pick a winner. Each level is a **layer** over the wider one:

- **Complementary:** keep both, each labeled with who it's for.
- **Duplicate:** combine them. If several teams wrote the same nuance, suggest moving it up a level.
- **Contradictory:** the narrower level wins *for its own people*. Nobody else's copy changes.
- **Too crowded:** suggest a concision edit, or move nuances into a reference file. Every added line costs the agent attention.

What an agent loads is the stack for that person: Public + Community + Organization + Team + Individual. Agents expect one `SKILL.md`, so the manager may have to build that file from the layers instead of linking straight to a checkout. It would keep a note of which layer each part came from, so an edit can go back to the right one. Spike H tests this.

**Two checks**

- **Privacy on the way out.** Before an edit moves to a wider level, flag names, deals and internal details.
- **Anything that acts.** A new script or permission is shown to people before it reaches them, at any level.

## What already exists

Based on public docs read on 2026-12-03. We read Skills Manager's source code for Spike E. We haven't run either product.

| What we want | [Tessl](https://docs.tessl.io/) | [Skills Manager](https://github.com/xingkongliang/skills-manager) (MIT license) |
|---|---|---|
| Versions and install | Yes | Installs, with snapshots; no pack versions |
| Groups of skills | Yes, plugins | Presets: named lists, no version or owner |
| Link to many agents | Says it works with every popular agent | Yes, 56 built in, symlinks by default |
| Spot drift and unmanaged copies | Yes, across connected repos | Partly, in registered project folders |
| Compare with the original | Not checked | Yes |
| Branch and merge picture | Not found | Merges devices, but no picture found |
| Track each person's fork | Not found; its inventory import **skips forks** | None found |
| Label edits by kind and audience | Not checked | None found |
| Git hosts | GitHub, GitLab, Bitbucket for scans | Remote git addresses; easy sign-in is GitHub only |
| Test whether a skill helps | Yes, evals | None found |

**Don't rebuild:** the table of where 56 agents keep skills (reuse it), a public registry, security scoring or evals.

**Worth building:** the pack timeline, variants, differences that mean something, and a trustworthy `doctor`.

**Spike E result (2026-12-03): build our own, reuse pieces of Skills Manager.** It manages one personal library, synced on one branch. Packs, variants and self-editing agents would need an estimated 10 to 15 weeks of changes to a fast-moving app with one main maintainer. Reuse its agent-folder table and safe-link rules, keeping the MIT notice. Based on reading the code at commit `240cc745`, not running it.

## Could we build on Scion instead of git?

Not on Scion itself. It's Anthropic's internal system, and there's no public version. [Anthropic says](https://www.anthropic.com/research/redesigning-source-control) it "is by no means a suitable replacement for git for general use." The site [anthropicscion.com](https://anthropicscion.com/) is an independent guide, not Anthropic's.

It also suits a different problem. Scion serves one huge repo with computers that are always online, and it discourages branches. We have many small repos, and branches and forks are the point.

**Keep git underneath, and borrow three Scion ideas:**

| Scion idea | How we'd use it |
|---|---|
| Programs can ask about history without a full copy of the repo | Our core library answers every question as JSON |
| Extra facts are worked out from the history and can be rebuilt | Save edit labels and skill histories in a cache that's safe to delete |
| Review treats different kinds of change differently | Supports our labels for kinds of edit |

**A possible add-on later:** [gitai](https://github.com/feder-cr/git-ai) is an independent, MIT-licensed project inspired by Scion that keeps git underneath. Its first version is dated October 2026. Its docs say it isn't a full replacement for the git command line. If we ever host packs on our own server, it could be one more host to support.

## Shape of the tool

- **A core library** reads git and the disk, and outputs JSON. The prototype reads and writes git through gitoxide and runs the `git` command only to push, because gitoxide can't push yet.
- **A command line** for agents and developers.
- **A local web page** for people, reading the same JSON.
- **A public, read-only pack page** later, on the `lossless-agent-skills` site.

Git stays the only source of truth. Any cache can be rebuilt. Delete the manager and nothing is lost.

Each pack gets a small manifest. Draft:

```yaml
pack: vc
version: 0.1.0
trunk: https://github.com/example/vc-skills
skills:
  - competitive-analysis
variants:
  - name: a-teammate
    url: https://codeberg.org/example/vc-skills
keep_different:
  - skill: competitive-analysis
    file: references/template.md
    why: This firm's memo format
```

Working command names: `status`, `log`, `variants`, `diff`, `offer`, `take`, `link`, `doctor`.

## The spikes

Each is small and thrown away afterward. Agents A to D can run at the same time, each in its own folder. All work on **copies** of our repos. None may touch a live skills folder or push anything.

| Spike | Question | Passes if |
|---|---|---|
| **A. Doctor** | Can we find every duplicate and say which is the source? | Finds all 20 mismatched names and 11 broken links above, changes no files, and flags nothing in a clean test folder |
| **B. Meaningful diff** | Can the tool suggest the right kind of edit and level? | Matches a person's label on at least 25 of 30 real past edits, for each of the two |
| **H. Layers** | Can five layers become one `SKILL.md` an agent follows? | The agent follows the right nuance for three test people, and an edit to the built file goes back to the right layer |
| **C. Timeline page** | Can a non-developer read a pack's history? | Someone says what changed last month, and who has their own version, in two minutes |
| **D. Variants on any host** | Do variants work beyond GitHub? | The same commands work on a GitHub repo, a Codeberg repo and a plain folder repo |
| **E. Extend or build** | Should we build on Skills Manager? | A written yes or no, from its code, with the three hardest changes named |
| **G. Every agent** | Which few routes reach the most agents? | A sourced table of each tool: how it loads skills, whether it edits them, and where |
| **F. Try gitai** (optional, last) | Does it add anything git can't do for packs our size? | Names one thing we need that git lacks, shown on a test pack |

Start with the fixtures: 30 past skill changes for B, labeled with a kind and a level by a person, and a test pack with a trunk and three variants for C and D.

**Spike A result (2026-12-03): passed.** It found all 20 mismatched names and 13 broken links (2 more than we knew of), changed nothing, and flagged nothing in the clean folder. Git history was enough to propose a source for 16 of the 20: 15 with high confidence and 1 with medium. The other 4 look intentional. Two lessons: the newest file isn't always the source, and **neither is the official copy**. For one skill, the project copy had a privacy edit that trunk lacked, so "always overwrite from trunk" would have undone it. Remotes weren't checked, and it ran on one Mac.

**First real case for Spike H:** two client copies of a `twenty-interface` CRM skill. Of 106 lines, 7 differ: the client's name and server address. So it's one Public skill plus a few lines at the Organization level, not two skills with two names. The test must also prove an agent never uses one client's connection for another, and stops to ask when it can't tell which client it's working for.

## Prototype result (2026-12-03)

A Rust prototype of the whole idea lives in `ai-labs/skill-packs-hub` (`src/`). Round two's spikes and results are in [[Round-Two-Spikes-A-Skill-Repository-with-Contributor-History]] there. It builds with gitoxide and reads and writes [git-ai](https://github.com/git-ai-project/git-ai)'s open authorship notes, so each line records which person or agent wrote it. It passed 21 Rust tests and a 29-step browser test.

**What it does**
- Pages for each pack and each skill, served on this computer.
- Make an edit, offer it to the next level, and accept, decline, or keep both.
- Compare any two levels, labeled by kind of edit.
- Switch between sample people to see each one's version of a skill.
- Spike H passed on real data: both client `twenty-interface` skills now build from one Public skill, one Community layer and two Organization layers, and both rebuild exactly. Neither client's server address showed up for the other client.

**Tools**
- **gitoxide fits.** It can't push yet, so people can clone a pack over HTTP but can't send changes back with git.
- **git-ai: use its format, not its code.** Its code brings a background service and a database.

**Not real yet:** sign-in (pick a name from a menu), people (made-up samples), agents (Claude, Hermes and Gemini haven't loaded these skills), the privacy check (it misses a secret reworded in other language), and saving (two programs saving at once could lose a change).

**Learned:** each level needs its own hidden repo. Otherwise anyone who clones a pack gets everyone's private layers.

**After the spikes:** keep what passed, agree on one JSON format, and build `doctor` and `status` first. They fix a problem we have today.

## Decisions still open

1. **One repo or one per pack?** People fork and get access to whole repos, not folders. That favors one repo per pack, especially for private packs. One shared repo is simpler for us to maintain. The manager should read both, and spikes A and D should inform the choice.
2. **Whose changes can it see?** Public forks can be listed. Private ones must be shared with us.
3. **Can a wider level lock a rule?** For example, an organization's compliance rule that a person can't override.
4. **Ours only, or a product?** Build for ourselves first.
5. **What's it called?** The repo is `skills-packs-hub` for now.
6. **Where does Lossless belong?** We run CRMs for several clients, so we aren't one Organization. The prototype makes us a Community.
7. **Can an edit skip levels?** Getting an edit from one person to Public takes four offers. Proposal: choose the final level in one offer, and each level still approves.
8. **Does every accepted nuance load for everyone?** Today it does, which makes skills longer. Proposal: load only the nuances that apply to that person.

## Risks

- **Skills run with real access.** Taking someone's change can run their script. Show "what it may do" changes before every `take` and `link`.
- **A bad "fix" could delete good work.** So `doctor` is read-only, with approval and backups.
- **The market moves fast.** Tessl already reports drift. If it adds fork tracking, stop and compare.
- **We keep starting and not finishing.** `doctor` must be useful alone, even if nothing else ships.

## Related

- [[Hosting-Versioning-and-Publishing-Individual-Agent-Skills]]: where skills live and how outsiders install them
- [[Zero-Complexity-Content-Repositories-for-Collaboration-on-Web-Content]]: the same problem for content
- [[Context Lakes]]
- `context-v/agent-skills/context-v/explorations/Organize-Our-Skills-into-Skill-Packs.md`
- `context-v/agent-skills/context-v/specs/Version-and-Release-Each-Skill-from-One-Repo.md`
