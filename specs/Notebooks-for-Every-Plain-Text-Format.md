---
title: "Notebooks for Every Plain-Text Format"
lede: "Obsidian-style notebooks treat Markdown as the only real note. Agents now write YAML, TOML, Lua, recfiles and AsciiDoc just as fluently, so the notebook should let people view and touch up all of them."
date_created: 2026-11-28
date_modified: 2026-11-28
date_authored_initial_draft: 2026-11-28
date_authored_current_draft: 2026-11-28
date_first_published: 2026-11-28
categories:
  - Open Specifications
tags:
  - Open-Specs
  - Notebooks
  - Plain-Text
  - Structured-Data
  - Agent-Native
authors:
  - Michael Staton
augmented_with:
  - Claude Code on Claude Opus 5.5
status: Idea
slug: notebooks-for-every-plain-text-format
site_uuid: e60da2dc-c08e-49ed-8515-12301e0342f3
at_semantic_version: 0.0.0.2
publish: true
---

# Notebooks for Every Plain-Text Format

## The problem

Obsidian, Logseq and SilverBullet made plain-text notebooks mainstream. You get a folder of files you own, links between them, backlinks, search, a graph, and quick edits without ceremony. But in each of them, **a "note" is a Markdown file**. Other plain-text formats are second-class. They show up as attachments, as code blocks inside Markdown, or only through community plugins.

That made sense when people wrote every file by hand. It makes less sense now. Agents write YAML, TOML, Lua tables, GNU recfiles and AsciiDoc as fluently as Markdown, and structured work often belongs in those formats. Examples include configuration, curricula, catalogs, schedules and records. The person who directs the agent still needs to **look at those files and make small touch-ups** that aren't worth an agent's time: fix a title, change a date, reword a line.

Today that means opening a code editor. Code editors are built for programmers, so a teacher, an editor or an analyst ends up looking at syntax instead of content. The gap shows up clearly in our own curriculum-format work. Five designs in five formats were equally clear to agents. The decision came down to which formats a human could open in a friendly tool, and only Markdown had one.

## The idea

A notebook in the Obsidian/Logseq tradition where **every plain-text format is a first-class note**. That includes at least these formats:

| Format | Shown as (generic view) |
|---|---|
| Markdown (with frontmatter) | a document, with a properties panel |
| AsciiDoc | a document, rendered as AsciiDoc |
| YAML, TOML, JSON | a properties panel or form, with long text fields shown as prose |
| Lua data tables | a properties panel or form, read statically and never executed to display |
| GNU recfiles | one card per record, or a table of records |
| CSV / TSV | a table |

The file on disk stays the truth. The notebook adds views and light editing over it, and never a hidden database.

***

## Requirements

1. **Every format is a note.** Files of any supported format appear in the file tree, full-text search, the quick switcher, the graph and backlinks, just as Markdown does.
2. **A readable view for each format.** Structured formats render as human-shaped views: a properties panel, a form, cards or a table. Prose-shaped values render as prose. A teacher opening a YAML or Lua file sees fields and paragraphs, not brackets and quotes. A source view is always one keystroke away.
3. **Lossless round-trip edits.** Editing a value in the view changes only that value on disk. Comments, key order, quoting style and formatting are preserved. A small touch-up produces a one-line diff, so git history stays readable and agents' work isn't churned.
4. **Links across formats.** Wikilinks and stable ids resolve in every format, in both directions. A YAML field can link to a Markdown note, and a recfile record can link to a Lua table. Backlinks show every format that points at a note.
5. **Schemas when present, never required.** If a schema exists, the notebook uses it for validation, field hints and autocomplete. That could be JSON Schema, a LinkML schema, a recfile `%rec` descriptor or a TOML schema. Autocomplete of references across sources is the territory of the companion spec [[JSON-Editor-like-Obsidian|Complete Me]].
6. **Queries across formats.** One query language, in the spirit of Dataview, runs across all formats. For example: "every file whose `type` is `lode` and whose `fit.age` centers on 14." The index behind it can be rebuilt from the files at any time.
7. **Agents and humans share the same files.** There's no app-only store and no sync layer that rewrites files. An agent working through the filesystem or a CLI sees exactly what the human sees. A command-line companion in the spirit of zk exposes the same index and queries to agents.
8. **Nothing runs to be displayed.** Formats that can execute, such as Lua, are parsed as data. Execution, if ever offered, is opt-in, sandboxed and clearly labelled.
9. **Files can be viewed as an app.** Beyond the generic panel, form, card and table views, a file can render as a finished, styled view, as if it were a page in an app. A lesson file looks like a lesson, and a catalog entry looks like a product card.

## Views as an app

People don't only want to inspect a structured file. They want to see it the way its audience will. That takes two things.

**Views per type.** A file declares its type (`type: lode`, `Type: Lode`, a `%rec` type, or a schema class). A view template registered for that type lays the fields out as a designed page, not a form. Templates are plain files in the notebook too, so agents can write and adjust them. Any type without a template falls back to the generic views. Every templated view keeps the same lossless editing: clicking a rendered title edits that one value in the source.

**Two tiers of styling.**
- **Common styles.** The notebook ships one shared look that every file and template uses by default. Users can restyle it, as Obsidian allows with themes and CSS snippets.
- **Brand styles.** A folder or project can carry its own brand: colors, type, spacing and components, as flave does for custom brands and styles. Views inside that folder render in that brand. The same file can be previewed in the common look or the brand look.

Brand and common styles are both expressed as design tokens, held in a plain file beside the content, for example a `DESIGN.md` following Google Stitch's open format. Templates use the tokens rather than hard-coded values. Switching a brand then never requires changing a template, and an agent can read the brand as easily as the content.

## Format adapters

Each format is supported through an adapter with four jobs:

- **Parse.** Turn a file into a tree of fields and prose blocks, with source positions.
- **Locate.** Map any field in that tree back to an exact span in the file.
- **Patch.** Apply an edit to that span and leave everything else byte-for-byte unchanged.
- **Describe.** Report the file's type, id, title and links, for the index, the graph and backlinks.

Adapters make new formats a plugin rather than a rewrite. KDL, Org, EDN and others can follow the same contract.

***

## Prior art

- **Obsidian, Logseq, SilverBullet**: the notebook experience to match. Markdown-first, and they edit Markdown frontmatter in a properties UI.
- **Emacs `rec-mode`** (GNU recutils): a real editor for recfiles, but Emacs-only.
- **Org mode**: a notebook built on a non-Markdown plain-text format, which proves the experience isn't tied to Markdown.
- **VS Code, Zed, Neovim**: excellent support for every one of these formats, but for programmers, as code.
- **zk**: a command-line notebook over plain files, a model for the agent-facing companion.
- **Dataview, MarkdownDB**: queries over frontmatter, with the files as the source of truth.
- **Obsidian themes and CSS snippets**: the model for restyling the common look.
- **flave**: the model for brand styles, with a document rendered in a custom brand.

## Open questions

1. How should prose inside structured formats be detected? A field marked as long text by the schema is easy. What about without a schema?
2. Should a structured file be able to embed into a Markdown note, and a Markdown section into a structured file? If so, how does each render?
3. How far can lossless round-trip go for YAML, whose comments and anchors many parsers drop?
4. Is this a new notebook, or a set of adapters for an existing one, such as an Obsidian plugin or flave?
5. Do view templates belong to the notebook, to the format's spec (a curriculum format shipping its own lesson view), or to the brand?
