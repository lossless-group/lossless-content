---
title: Changelog Release Autogeneration at Product Marketing Polish
lede: Turn the commits, merged PRs and changelog entries a team already writes into release notes polished enough to send to customers, without a product marketer rewriting every one.
date_authored_initial_draft: 2026-11-25
date_authored_current_draft: 2026-11-25
date_authored_final_draft:
date_first_published:
date_last_updated:
at_semantic_version: 0.0.0.1
augmented_with:
  - Claude Code on Claude Opus 5.5
category: Open-Specification
date_created: 2026-11-25
date_modified: 2026-11-25
status: Stub
publish: true
site_uuid: e5908698-fd21-4779-8847-597dc07d4dd2
hex_code: lzzn0p
tags:
  - Product-Marketing
  - Changelogs
  - Agentic-Engineering
  - Product-Management
  - User-Experience
authors:
  - Michael Staton
type: Specs
image_prompt: A workbench where a stack of plain engineering notes passes through a polishing machine and comes out the other side as glossy, illustrated release-note cards with headlines, screenshots and the faces of the people who shipped them. Warm, crafted, optimistic.
---

## Thesis

Engineering teams already write down what they ship: commit messages, merged pull requests, `changelog/` entries. Customers almost never see any of it, because turning that record into something worth reading takes a product marketer's afternoon every release.

The best release notes show what that afternoon produces. [[Tooling/Web Browsers/Dia Browser|Dia Browser]]'s [1.57, "Find your flow"](https://www.diabrowser.com/release-notes/1-57-find-your-flow) is a good benchmark:

- **A theme and a title for the release**, not a version number alone.
- **A headline feature per section**, written as what you can now do ("Your tab groups can now hold groups of their own"), with a screenshot.
- **A prompt to try it**: *"Try: make a Figma Slides with our end of year plans."*
- **"Shipped by" credits** with the face and name of the person who built it.
- **A "What else is new" list** for the smaller changes, each one line.
- **A link to the full changelog** for anyone who wants every change.
- **An archive of past issues**, numbered and dated, each with its own title and image.

Nearly all of that can be derived from what the team already wrote. The commits say what changed and who changed it. The changelog entry says why it matters. Screenshots can be captured from the running product. What's missing is the editorial pass: grouping, choosing the headline, writing in the customer's voice, and picking the image.

This spec is for a tool that does that pass automatically, and leaves a person only to approve it.

## Open questions

- What's the source of truth: commits, PRs, `changelog/` entries, or all three merged?
- How does it pick the headline feature and decide what goes in "What else is new"?
- Can it capture screenshots of new features itself, by driving the product in a browser?
- How does "Shipped by" map commit authors to the names and photos a team wants public?
- Where does it publish: a page on the product site, an email, in-app, or all of them from one source?
- How does it learn a product's voice, so the notes don't all read the same?

## Related

- [[specs/User-Experience-Starter-Kit-for-Enterprise-AI|User Experience Starter Kit for Enterprise AI]]: product marketing and release notes are among the utilities that kit should include.
