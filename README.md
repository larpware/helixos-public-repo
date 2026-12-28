<p align="center">
  <img src="public/icons/helix.svg" width="88" alt="HelixOS logo" />
</p>

<h1 align="center">HelixOS</h1>

<p align="center">
  <strong>A modern web-based operating system built to be yours.</strong>
</p>

<p align="center">
  A browser-native desktop with a real window manager, a layered web kernel, deep personalization,
  built-in applications, and cloud services — working together as one coherent OS.
</p>

<p align="center">
  <a href="#what-is-helixos">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#applications">Applications</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#security">Security</a> •
  <a href="#roadmap">Roadmap</a>
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.15.0-8b5cf6?style=for-the-badge" />
  <img alt="React" src="https://img.shields.io/badge/React-19-61dafb?style=for-the-badge&logo=react&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.7-3178c6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-6-646cff?style=for-the-badge&logo=vite&logoColor=white" />
  <img alt="Node" src="https://img.shields.io/badge/Node.js-22%2B-5fa04e?style=for-the-badge&logo=node.js&logoColor=white" />
  <img alt="License" src="https://img.shields.io/badge/license-proprietary-444?style=for-the-badge" />
</p>

<p align="center">
  <sub>Web-native desktop · Personalization · Apps · Cloud services</sub>
</p>

---

## What is HelixOS?

HelixOS is a full desktop environment that runs in a web browser — not a mockup or a static theme.
It boots through its own BIOS and setup flow, manages real windows across workspaces, runs a
TypeScript kernel with permissions, services, drivers and a configuration registry, and ships
with a suite of native applications built on top of that system.

Everything from the lock screen to the taskbar, launcher, themes, apps and games is designed to
work as one coherent operating system — while still leveraging what only the browser can do:
instant access, cross-device reach, and cloud-connected services.

> **We make things happen.**

<p align="center">
  <strong>Desktop · Window manager · Web kernel · 49 catalogued apps · 21 themes · Games · Chat · AI</strong>
</p>

---

## Features

HelixOS brings desktop-level interaction, system services, applications, and personalization into a browser-based environment.

### Desktop shell & window management
- **Full window manager** — drag, resize, minimize, maximize, snap zones, snap layouts, fullscreen
  with an edge-revealed exit bar, focus management and taskbar previews.
- **Workspaces & overview** — multiple workspaces, sticky windows, move windows between
  workspaces, and a workspace overview with live snapshots.
- **Persistent desktop state** — validated session snapshots save open windows, geometry,
  workspaces and focus, then restore them on the next start.
- **Launcher, dock & taskbar** — full-screen launcher with categories and recents, floating dock or
  full-width taskbar, top panel, quick settings, notification centre and clock/volume/network panels.
- **Desktop tools** — widgets, free-drag or grid-aligned desktop icons, command palette, global
  shortcuts, context menus and a What's New card after each update.
- **Boot & system lifecycle** — HelixBIOS POST/setup screens, deterministic boot sequence, Setup
  Wizard, lock screen, standby/always-on display and a What's New / Update Log system.

### Personalization
- **21 built-in themes** — each with its own surfaces, colors, materials, lighting, elevation and
  typography persona, plus support for custom themes.
- **Deep appearance controls** — accents, custom accent colors, interface/monospace/display fonts,
  font sync with themes, icon packs, wallpaper library with live scenes, wallpaper scale/offset.
- **Per-region theming** — give windows, dock, top panel, overlays, lock screen and standby their
  own theme independently.
- **Layout presets** — Helix and Windows 11 layout systems, configurable independently per element.
- **Desktop configuration** — dock/taskbar mode, size, spacing, padding, opacity, radius, alignment,
  app-name labels and all-apps position.
- **Motion & display options** — Full or Ultra motion detail, reduced-motion support, responsive
  scaling and a TV mode with large focus rings.
- **Offline desktop copy** — install a local copy of HelixOS from Setup or Settings for faster
  startup and offline desktop use.

### Helix Web Kernel & developer platform
- **Layered web kernel** — boot order, health reporting, event bus, IPC broker with identity and
  validation, process lifecycle, cooperative scheduler, resource quotas, structured logging.
- **Service layer** — capabilities exposed over IPC, including logs, permissions, registry,
  configuration, themes, drivers, windows, apps, filesystem, storage, network, notifications,
  accounts, tasks, search, updates, compatibility, packages and system diagnostics.
- **Driver layer** — display, graphics, audio, storage, network, input and notification adapters
  that report truthful browser capabilities.
- **Typed registry** — hierarchical configuration database with bindings so Settings, apps and the
  registry all share one source of truth.
- **Package engine** — semantic version ranges, dependency resolution, conflict and cycle
  detection, install planning, SHA-256 digest checks, history and rollback.
- **Application SDK** — a typed API for apps and plugins, validated through the system communication boundary.
- **Virtual filesystem & storage** — per-app isolated storage with quotas, backed by browser
  storage with memory fallback and recovery.

### Accounts, permissions & security
- **HelixOS accounts** — username + password accounts with server-side sessions, optional email,
  guest sessions, scrypt-hashed passwords, friend codes and profiles.
- **Supabase integration** — linked accounts, profiles, avatars, social, community apps, game
  profiles and verification data guarded by row-level security.
- **Capability permissions** — apps declare capabilities in their manifests; prompts, kernel checks,
  service-level enforcement and an audit trail decide what they can use.
- **Owner controls** — designated owners get an Owner Console; owner-only apps are hidden in the UI
  and enforced by the backend.
- **Helix Shield** — ad, tracker and popup blocking enforced inside the proxy path, with
  per-site allowlists, blocked counts and a low-data mode.
- **Server-side secrets** — API keys and provider credentials stay on the server; the browser never
  receives them.

### Networking & proxies
- **HelixOS Browser** — tabbed browsing with proxied frames, each with its own history, plus bookmarks,
  history and downloads.
- **HelixVPN** — automatic quick-connect endpoint discovery, explicit endpoint connection,
  connection validation, fail-closed protection for proxied traffic and path-by-path status.
- **Proxied apps** — Drive, Discord, Spotify, Figma, Notion, Photopea, Gmail, Reddit, Twitch and
  many more open in native HelixOS windows through the shared proxy.
- **Local proxy cache** — persisted proxy assets, local HTTP response cache, shared
  content-versioned runtime and service-worker updates.

### Games & media
- **HelixOS Games** — a native game library with thousands of titles, search, categories,
  favourites, play history and profiles.
- **Cloud Games** — browse Raccoon (Stratus) and EasyFun catalogues, check daily allowance, link
  provider accounts and launch games in built-in cloud players.
- **Instant Play** — 54 portal titles: Y8 games in an in-app portal player and EasyFun titles that
  open in a new tab.
- **QMovies** — movies, series and live sports with TMDb/OMDb metadata, an in-app HLS player and
  a dedicated media backend.
- **Local media** — Music library and Media player for your own audio and video files.

### Social, chat & AI
- **HelixChat** — servers, channels, DMs and calls in a bundled chat workspace.
- **Helix Community** — social feed, people, communities, notifications, posts, comments and
  moderation tools.
- **Helix AI** — streamed AI chat with conversation history, model selection and local conversation storage.
- **Helix Verify Hub** — game ownership verification and Community App review workflows.

---

## Applications

HelixOS ships with **49 catalogued built-in applications** (plus personal and community apps that
appear once added). Highlights:

| Category | Applications |
| --- | --- |
| **System & shell** | Settings, Files, Trash, Notes, Helix Dev, System Manager, Registry Editor, HelixOS Store, Wallpaper Library, Helix Workshop, Personal Apps, Update Log, Legal |
| **Internet & proxied** | HelixOS Browser, HelixVPN, Drive, Discord, Spotify, Audiomack, Canva, Photopea, CodeSandbox, Gmail, Reddit, Bluesky, Twitch, SoundCloud, Bandcamp, itch.io, CrazyGames, Notion, Trello, Figma, Excalidraw, CodePen, Desmos, Speedtest and more |
| **Games & media** | Games, QMovies, Music, Media, Calculator |
| **Social & services** | HelixChat, Helix Community, Helix AI, Helix Verify Hub, Owner Console |
| **Store & extensibility** | HelixOS Store, Helix Workshop, Personal Apps, themes, accents, wallpapers, plugins |

---

## Architecture

HelixOS is organized in layers. Each layer communicates with the one below it through defined
interfaces. Applications use supported system APIs, while services manage permissions and shared state.

```text
┌──────────────────────────────────────────────────────────────────────┐
│  USER                                                                │
│  pointer · keyboard · touch · intent                                 │
├──────────────────────────────────────────────────────────────────────┤
│  DESKTOP ENVIRONMENT                                                  │
│  window store · desktop · launcher · taskbar · themes · wallpapers    │
├──────────────────────────────────────────────────────────────────────┤
│  SYSTEM APPLICATIONS                                                  │
│  Settings · Files · Dev · Store · …                                  │
├──────────────────────────────────────────────────────────────────────┤
│  SYSTEM SERVICES                                                      │
│  communication · permissions · registry · storage · packages · …     │
├──────────────────────────────────────────────────────────────────────┤
│  SYSTEM LIBRARIES & APIs                                              │
├──────────────────────────────────────────────────────────────────────┤
│  HELIX WEB KERNEL                                                     │
│  boot · events · communication · permissions · processes · resources │
├──────────────────────────────────────────────────────────────────────┤
│  HELIX WEB DRIVERS                                                    │
│  display · graphics · audio · storage · network · input · notifications│
├──────────────────────────────────────────────────────────────────────┤
│  BROWSER PLATFORM & HOST OS                                           │
│  DOM · IndexedDB · Cache API · WebAudio                               │
└──────────────────────────────────────────────────────────────────────┘
