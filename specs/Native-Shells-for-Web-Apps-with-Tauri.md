---
title: Native Shells for Web Apps with Tauri
lede: The web apps we live in all day, like Plane and GitHub, get lost among browser tabs. Wrap each one in its own small native app, with its own Dock icon, window, login and notifications, so it feels like software you installed.
date_created: 2026-12-01
date_modified: 2026-12-02
date_authored_initial_draft: 2026-12-01
date_authored_current_draft: 2026-12-01
date_authored_final_draft:
date_first_published:
date_last_updated:
at_semantic_version: 0.0.0.2
categories:
  - Open Specifications
category: Open-Specification
type: Specs
status: Idea
tags:
  - Desktop-Apps
  - Web-Apps
  - Tauri
  - Browser-Engines
  - Developer-Experience
authors:
  - Michael Staton
augmented_with:
  - Claude Code on Claude Opus 5.5
slug: native-shells-for-web-apps-with-tauri
site_uuid: c7642b86-4bf2-4182-b2d3-dd4ccec59f98
publish: true
image_prompt: A messy browser window overflowing with dozens of identical tabs, and beside it a tidy desktop Dock where a few of those tabs have become their own glowing app icons, each in its own neat window. Calm, crisp, a little playful.
banner_image: https://ik.imagekit.io/xvpgfijuw/Image-Gin/2026-12/Native-Shells-for-Web-Apps-with-Tauri_banner_image_1796196010020_nl8_Gfysj.webp
portrait_image: https://ik.imagekit.io/xvpgfijuw/Image-Gin/2026-12/Native-Shells-for-Web-Apps-with-Tauri_portrait_image_1796196010927_3eVWKS454_.webp
square_image: https://ik.imagekit.io/xvpgfijuw/Image-Gin/2026-12/Native-Shells-for-Web-Apps-with-Tauri_square_image_1796196011377_VYHYdOCTh.webp
banner_image_taller: https://ik.imagekit.io/xvpgfijuw/Image-Gin/2026-12/Native-Shells-for-Web-Apps-with-Tauri_banner_image_taller_1796196011795_zsQhjVZ9hV.webp
---

# Native Shells for Web Apps with Tauri

## The problem

Much of the working day happens in web apps that have no desktop app of their own, or only a weak one. [[Plane]] is where the tasks live. [[GitHub]] is where the code, issues and pull requests live. Both run only in a browser tab.

In a browser they get lost. A tab has no Dock icon, no place in Cmd-Tab, no window you can put on its own screen or Space, and no badge that says something needs you. Finding Plane means hunting through thirty tabs across three windows. Closing the wrong window logs you out of nothing but loses your place in everything. Notifications arrive as the browser's, not the app's.

Native apps don't have this problem. Slack, Linear and Notion ship desktop apps that are mostly their web app inside a shell, and people prefer them anyway. The shell is what makes the app findable.

## The idea

**One small native app per web app, generated from a short manifest.** Each shell gets its own name, icon, bundle id, window and login session. It opens one site and keeps you inside it. Links that leave the site open in your normal browser.

Build the shells on [[Tauri]]. Tauri apps use the operating system's own web engine by default, so a shell is a few megabytes and starts fast, unlike [[Electron]], which ships a full copy of Chromium in every app. When a site needs a full browser engine, Tauri can now swap one in per app (see [Choosing the engine](#choosing-the-engine)).

A manifest might look like this:

```yaml
# shells/plane.yaml
name: Plane
id: group.lossless.shells.plane
start_url: https://app.plane.so/lossless/
scope:                     # URLs that stay inside the shell
  - https://app.plane.so/
  - https://api.plane.so/
auth_popups:               # sign-in flows allowed to open as in-app windows
  - https://accounts.google.com/
  - https://github.com/login/oauth/
icon: auto                 # fetch the site's icon, or a path to a .png/.icns
engine: system             # system | chromium | servo | ladybird
window: { width: 1400, height: 900, remember: true }
hotkey: Ctrl+Alt+P         # bring Plane to the front from anywhere
inject:
  css: shells/plane.css    # optional user styles
```

```yaml
# shells/github.yaml
name: GitHub
id: group.lossless.shells.github
start_url: https://github.com/notifications
scope:
  - https://github.com/
  - https://gist.github.com/
  - https://*.githubusercontent.com/
engine: system
handles_links: true        # github.com links clicked anywhere open here
```

A command turns the manifest into an installable app: `shells build plane`. Self-hosted instances are just a different `start_url`.

***

## Requirements

1. **Its own identity.** Each shell is a real app: its own Dock icon, Cmd-Tab entry, Spotlight result, menu bar name and windows. It can be pinned, hidden, given its own Space and quit on its own.
2. **Its own session.** Each shell keeps its own cookies and storage, separate from the browser and from other shells. Logins survive restarts. Two shells can point at the same site with different accounts, such as a work GitHub and a personal GitHub.
3. **It stays in scope.** Links inside the manifest's `scope` open in the shell. Links outside it open in the default browser. Sign-in flows listed in `auth_popups` open as in-app windows and close themselves when done, so OAuth and SSO work.
4. **Links come to it.** With `handles_links`, a link to the site clicked in Slack, mail or the browser opens in the shell, not in a new tab. This needs a small link router, because macOS hands `https` links only to the default browser (see [Open questions](#open-questions)).
5. **Native notifications and badges.** The site's web notifications become system notifications from the shell, with the shell's name and icon. Unread counts, read from the page title or the favicon, show as a Dock badge.
6. **Reach it from anywhere.** An optional global hotkey brings the shell to the front. An optional menu bar mode keeps a small window one click away, for apps you check rather than live in.
7. **Window memory.** Size, position, zoom and the last URL are restored on launch.
8. **The everyday browser parts still work.** Back and forward, reload, find in page, zoom, copy link, print, downloads to the Downloads folder, file uploads and drag and drop.
9. **Light, optional customization.** A shell can inject CSS and small scripts into its site, in the spirit of user styles, to hide clutter or add a shortcut. Nothing is injected by default.
10. **The site updates itself; the shell updates rarely.** Shells hold no copy of the web app. When Plane ships a feature, the shell has it on next reload. Shells themselves update through Tauri's updater when the generator changes.
11. **Small and quick.** With the system engine, a shell should be under 15 MB and open to a usable window in about a second.
12. **Manifests are plain files.** Manifests live in a repo, so a person or an agent can add a shell by writing a dozen lines of YAML. Building every shell from the manifests is one command.

## Choosing the engine

Tauri talks to the web engine through a pluggable runtime, so the engine can be chosen per shell.

| Engine | What it is | Good for | Costs |
|---|---|---|---|
| **System** (default) | The OS engine through Tauri's `wry`: WebKit (WKWebView) on macOS, WebView2 (Chromium) on Windows, WebKitGTK on Linux | Most sites. Tiny apps, native scrolling, text and media keys on macOS | Behaves like Safari on macOS, so a site that only tests in Chrome may break. Weak WebRTC on Linux. No browser extensions |
| **Chromium** | The Chromium Embedded Framework through `tauri-runtime-cef`, published as a 3.0 alpha with the Tauri 3 alphas in September 2026 | Sites that need Chrome behavior: video calls, WebRTC on Linux, codecs, Chrome-only features | Each app grows by well over 100 MB. Alpha quality. H.264 and AAC need a custom Chromium build |
| **Servo** | The Rust engine from Mozilla's research, embedded through Verso and `tauri-runtime-verso` | Watching, and testing an open, Rust-native engine | Experimental. Many real sites won't render correctly yet |
| **Ladybird** | The independent engine from the Ladybird Browser Initiative, written from scratch. First downloadable alpha on 2026-11-23 | A Chromium alternative that isn't Chromium or WebKit, under a permissive license | Alpha: some sites break and it crashes. macOS and Linux only. No embedding API and no Tauri runtime yet |

The question "might we need an open-source browser inside?" comes down to this table. For Plane and GitHub, the system engine should do. GitHub supports Safari, and Plane is a standard modern web app, so WKWebView on macOS is a reasonable start. Chromium is the fallback for any site that misbehaves, and Servo and Ladybird are the long-term hopes for an engine that belongs to no browser company.

### Ladybird instead of Chromium?

[[Ladybird]] is the most interesting alternative to Chromium. It is a complete new engine (HTML, CSS, layout, JavaScript, WebAssembly) owned by a nonprofit, not forked from WebKit or Chromium. Its October 2026 update reported Web Platform Tests results ahead of Safari Technology Preview, and its first alpha shipped on November 23, 2026. It is further along on real sites than Servo.

Three things stand in the way today:

- **No way to embed it.** Ladybird ships as a browser, not a library. Nothing like WebView2 or CEF exists for it, and there is no Tauri runtime. Someone would have to write `tauri-runtime-ladybird`.
- **Alpha quality.** The project says some sites won't work and it will sometimes crash. Plane and GitHub are heavy JavaScript apps, so a shell that crashes is worse than a browser tab.
- **Weight.** It runs as several processes (a hub, a compositor, request servers, media and video decoders, and one web content process per page). It is not yet lighter than Chromium, and every shell would carry its own copy.

There is a promising route in, though. Ladybird's own windows (AppKit on macOS, Qt on Linux) are thin front ends over a shared library, LibWebView, which drives those engine processes. A shell could do the same in one of two ways:

1. **A Tauri runtime over LibWebView.** Write `tauri-runtime-ladybird`, the way `tauri-runtime-verso` wraps Servo. The shell keeps Tauri's windows, menus, tray, updater and manifest. This is the cleanest fit with this spec, and the most work.
2. **A stripped Ladybird front end per site.** Skip Tauri for these shells. Fork Ladybird's AppKit front end, remove the tabs and address bar, and add the manifest features (scope, session, hotkey, badges). Less glue, but we would maintain a fork of a fast-moving browser's UI.

**Recommendation:** don't replace Chromium with Ladybird yet. Keep the system engine as the default and Chromium as the fallback. Add Ladybird as an experiment once it offers a supported embedding API or reaches beta. Until then, run Plane and GitHub in the Ladybird alpha now and then, and record what breaks, so we know when it's ready.

***

## Prior art

- **Safari's "Add to Dock"** (macOS Sonoma and later): turns any site into a Dock app with its own cookies, with no build step. This is the baseline to beat. It has no link routing beyond its own domain, no global hotkey, no menu bar mode, no injected styles and nothing to keep in a repo.
- **Chrome and Edge "Install app"**: the same idea for Progressive Web Apps, through the Chromium browser. It works best for sites that ship a web manifest, and the apps belong to the browser.
- **[Pake](https://github.com/tw93/pake)**: a CLI that wraps any site into a Tauri app with one command (`pake https://github.com --name GitHub`), producing apps of a few megabytes. The closest existing tool and the quickest way to test this spec. It's configured by command-line flags rather than manifests in a repo.
- **WebCatalog, Unite, Fluid**: commercial and older Mac tools that make per-site apps. They prove that people want this.
- **Nativefier**: the Electron-based version of the idea. It is no longer maintained, and every app it made carried its own Chromium.
- **Wavebox, Ferdium, Rambox**: many web apps in one container app with a sidebar. They solve tab clutter, but by building a second browser rather than separate apps.
- **[[Orion]], [[Zen Browser]], [[Dia Browser]]**: browsers working on tab clutter from inside the browser.

## How we'd get there

1. **Try Pake.** Wrap Plane and GitHub with Pake and use them for two weeks. Write down what is missing, such as OAuth popups, notifications, link routing and separate accounts.
2. **Write the generator.** A small Tauri template plus a CLI that reads `shells/*.yaml` and builds one app per manifest. Use the system engine only. Cover requirements 1 to 3, 5, 7, 8 and 12.
3. **Add the native extras.** Global hotkeys, menu bar mode, badges, the link router and injected styles.
4. **Add engine choice.** Wire in `tauri-runtime-cef` behind `engine: chromium` once it stabilizes, and keep `engine: servo` as an experiment.
5. **Try Ladybird.** When Ladybird offers an embedding API or reaches beta, prototype `engine: ladybird`, by writing a Tauri runtime over LibWebView or by forking its AppKit front end.

## Open questions

1. **Link routing on macOS.** Only the default browser receives `https` links. Do we ship a tiny "router" app set as the default browser, which sends each URL to the right shell or on to the real browser (as Finicky and Velja do)? Or is in-shell scope enough?
2. **Password managers.** Browser extensions like 1Password's don't run in WKWebView. How much of macOS password AutoFill reaches a WKWebView inside a third-party app? Is that enough, or does that alone push some shells to Chromium?
3. **Passkeys and hardware keys.** Do WebAuthn sign-ins work in each engine inside a Tauri window? GitHub relies on them.
4. **Signing and distribution.** Shells built locally can be self-signed. Sharing them with a team means Apple notarization. Do we sign them, or does each person build their own from the manifests?
5. **Many shells, one engine.** Ten Chromium shells means ten copies of Chromium. Is there a way to share one runtime across shells, as Tauri has said it plans to install and manage Verso once per machine?
6. **Ladybird's embedding plans.** Does the Ladybird project intend to support embedding at all, and would it accept a stable LibWebView API upstream? Ask before building a runtime on internals that change every week.
7. **Where it lives.** Does the generator belong in `ai-labs/` as its own repo, with the manifests in each person's dotfiles?
