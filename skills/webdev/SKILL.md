---
name: webdev
description: "Build and deliver an initialized Manus website, mobile app or game: planning, design, development, Preview, configuration, checkpoints, publishing and saving/connecting code to GitHub. Use for ANY request to build a game, including simple browser/HTML5/canvas games and quick prototypes, unless the user explicitly asks for a different deliverable such as a single HTML file or a Python script. Not for Unity, Unreal Engine or other native-engine games except Godot. Load optional references only for capabilities or recovery the task actually needs."
---

# Webdev

Webdev tools are called through `mcp` on server `webdev-mcp`, and the `webdev.` prefix is part of each tool name (`"server":"webdev-mcp","name":"webdev.config"`).

## Before init or attach

Batch `tool.get` for `webdev.init_project` (existing project: `webdev.attach_project`) and `webdev.config` together with only the applicable pre-init page below; these names are exact, so `tool.list` is not needed. Then call init/attach alone (`init_project` owns `applicationKind`, `template` and `features` selection).

- **Local First (Studio / Cloud Computer):** Follow [Work Locally](worklocally/SKILL.md) for rediscovery and managed-versus-plain-local choice before entering this Addon workflow (local Game keeps its managed workflow).
- **Shopify storefront:** Read [Shopify](references/shopify.md) before init/stack selection.
- **Game:** Read [Game setup](references/game-setup.md) before init (batch [Game multiplayer](references/game-multiplayer.md) if online multiplayer is requested).

## Template guides (after init or attach)

Template-specific guides live at [Web guide](guides/web.md) and [Mobile guide](guides/mobile.md). Do not read them by default before `init_project` or `attach_project`—initialize or attach the matching template directly. Only read a template guide beforehand when the user asks about Manus platform capabilities, pricing, or stack compatibility (such as built-in AI/LLM, database, Redis, auth, storage, payments, or domains) and you need those facts before deciding or answering; `init_project` and `attach_project` return the bound project's exact guide path afterward, so reuse it if already in context. Continue an attached project's current request and accepted decisions without repeating initialization or planning.

## Game-specific routing notes

Game follows its delivered Game workflow. In Cloud, an existing Game repository is the user's ordinary repository when `not_attached` leaves no registered project entry to use or the user declines attach/init: make the requested edits, builds, commits and pushes with the user's own remote, via GitHub integration for GitHub. Game checkpoint, release and publishing rules do not apply; never present such commits as Manus checkpoints, releases or publications.

Read [setup](references/game-setup.md) before init. Follow the recorded engine: Three.js uses its starter receipt and Web build/checkpoints in [Web guide](guides/web.md); Godot uses its [workflow](references/game-workflow.md). Both require [Game sharing](references/game-sharing.md) before metadata/OG work or `game/sharing` writes, and [travel-facing, root-pinned, seamless 3D animation](references/game-assets.md#continuous-animation-and-alignment).

For Godot, read [Game Tweak language](references/game-runtime.md#tweak-presentation-language) before creating or editing Tweak parameters, including existing projects and after context loss.
