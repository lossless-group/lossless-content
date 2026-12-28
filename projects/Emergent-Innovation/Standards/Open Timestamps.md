---
url: https://opentimestamps.org/
date_created: 2026-03-30
date_modified: 2026-12-28
og_title: a timestamping proof standard
og_description: OpenTimestamps aims to be a standard format for blockchain timestamping.
og_image: https://opentimestamps.org/./assets/images/og.jpg
og_last_fetch: 2026-03-30T17:40:50.388Z
site_name: OpenTimestamps
publish: true
site_uuid: 3589100f-caa8-4349-8ae6-9ff0b192f776
at_semantic_version: 0.0.0.1
tags: [Open-Specifications, Standards-Organizations, API-Standards, Web3]
github_repo_url: https://github.com/opentimestamps/opentimestamps-client
aliases: [OpenTimestamps, opentimestamps.org]
---

OpenTimestamps is a free, open standard for proving that a file existed by a certain date, without trusting whoever says so. Peter Todd announced it in [September 2016](https://petertodd.org/2016/opentimestamps-announcement).

## How it works

1. A tool makes a fingerprint (a hash) of the file. The file itself isn't uploaded.
2. A public calendar server combines that fingerprint with many others and records the result in one Bitcoin transaction. Sharing a transaction is what makes it free.
3. You keep a small `.ots` proof file beside the original. It holds the path from your file's fingerprint to that transaction. Confirmation takes a few hours.
4. Anyone with the original and the proof can check it later. If one character of the file has changed, the check fails.

## What it proves, and what it doesn't

It proves that this exact file existed by that time. It doesn't prove who wrote it, whether it's true, or that nobody had it earlier. A proof can't be backdated, so it only helps from the day it's made.

## Using it

The [website](https://opentimestamps.org/) stamps and checks files in the browser. There's also a command-line tool:

```bash
brew install opentimestamps-client
ots stamp my-spec.md          # creates my-spec.md.ots
ots upgrade my-spec.md.ots    # completes the proof once Bitcoin confirms it
ots verify my-spec.md.ots     # needs a local Bitcoin Core node
```

It can also timestamp signed Git commits, which covers every file in the repository at that point. Keep the original file exactly as it was, because even a changed line ending breaks the match.

There are versions in Python, JavaScript, Rust and Java. Homebrew lists the command-line tool under LGPL-3.0-or-later.

## Where it could help us

- Dating private work, such as an unreleased spec, without showing it to anyone
- Dating major releases of the open standards we publish

We haven't used it yet. We first looked at it in [[Homebrew Roundup - 2026-03-30]].

## Sources

Checked December 28, 2026.

- [opentimestamps.org](https://opentimestamps.org/)
- [opentimestamps-client on GitHub](https://github.com/opentimestamps/opentimestamps-client)
- [Peter Todd's announcement](https://petertodd.org/2016/opentimestamps-announcement)
- [Homebrew formula](https://formulae.brew.sh/formula/opentimestamps-client)
