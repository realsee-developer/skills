# Realsee Skills

Agent skills for **panorama reconstruction**, **VR space creation**, and **editable Blender spaces**. Use them with Claude Code, Codex, or another host supported by `npx skills`.

[![CI](https://img.shields.io/github/actions/workflow/status/realsee-developer/skills/ci.yml?branch=main&label=CI&style=flat-square)](https://github.com/realsee-developer/skills/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/realsee-developer/skills?display_name=tag&style=flat-square)](https://github.com/realsee-developer/skills/releases)

English | [简体中文](README.zh-CN.md)

[Choose a skill](#choose-a-skill) · [Install](#install) · [Use](#use) · [Documentation](#documentation) · [Versions](#versions) · [Development](#development)

## Choose a skill

| Category | Skill | Input → output | Requirements |
| --- | --- | --- | --- |
| Panorama reconstruction | [Argus](.agents/skills/argus/README.md) | 1–99 local 2:1 panoramas → EXR depth maps, merged GLB point cloud, camera poses, optional intrinsics, validated result index | Remote Realsee service; app credentials and upload consent; POSIX shell, Node.js 22+, npm 10+ |
| VR space creation | [PanoToVR](.agents/skills/panotovr/README.md) | Local panoramas + optional manifest → Realsee VR space and URL | Node.js 22+, npm 10+, app credentials, API access, upload consent |
| Editable space modeling | [Blender reconstruction](.agents/skills/realsee-blender-reconstruction/README.md) | Existing scan exports, point clouds, CAD, or panoramas → editable native `.blend` scene | Local Blender and an agent that can read files and run commands; no Argus credentials for local modeling |

Choose **Argus** to generate depth, point clouds, and poses from panoramas. Choose **Blender reconstruction** to build or refine an editable scene from existing evidence. Argus output can serve as reconstruction evidence; running one skill does not automatically run the other.

## AI agent entry

Start with [llms.txt](llms.txt) to select a skill and read its `SKILL.md` directly. Ask your agent:

> Read this repository’s llms.txt, select the skill for my task, install it for my host, check its prerequisites, and follow its instructions. Resolve missing configuration locally and obtain upload consent before sending files.

The [installation guide](docs/install-guides.md#agent-preflight) describes structured local diagnostics.

## Install

### Claude Code — all skills

Run in Claude Code:

```text
/plugin marketplace add realsee-developer/skills
/plugin install realsee-skills@realsee-developer-skills
```

The generated local plugin exposes `realsee-skills:panotovr`, `realsee-skills:argus` and `realsee-skills:realsee-blender-reconstruction`. [Claude Code guide](docs/claude-plugin.md).

### Codex — select a skill

Install the skill you need, or install each selected skill:

```bash
npx skills add realsee-developer/skills@v2.4.0 --skill argus --agent codex
npx skills add realsee-developer/skills@v2.4.0 --skill realsee-blender-reconstruction --agent codex
```

[Codex guide](docs/codex.md), including local-checkout installation.

### Other installation options

- **WorkBuddy:** install the complete Argus directory into `~/.workbuddy/skills/argus`; see the [WorkBuddy guide](docs/workbuddy.md) for dependency setup, discovery, and the local diagnostic tools included since v2.4.0.
- **Other agent hosts:** omit `--agent codex` to choose a host, or use `--agent '*'` for all detected hosts.
- **Local checkout:** use `npx skills add . --skill <skill-id> --agent codex` from a checkout containing the selected skill.
- **Arkclaw:** the release asset `argus.zip` contains only Argus and supports the CN region.
- **Repository Codex installer:** `npm run install:codex-skills` installs only Argus; it replaces the existing Argus target directory.

See the [installation guide](docs/install-guides.md) for dependencies, installation paths, and version pinning.

## Use

### Argus: panoramas → reconstruction data

Example request:

> Use $argus to upload /data/living-room.jpg and /data/hall.jpg to Realsee for processing. Start the task and report its workspace.

Inputs must be JPEG, PNG, or WebP, RGB8, and exactly 2:1. The workflow has three explicit commands: `start`, `status`, and `collect`. Collected outputs include `output.zip`, the algorithm manifest, and a validated local `result.json` index; partial results include a missing-image list.

Argus requires `REALSEE_APP_KEY`, `REALSEE_APP_SECRET`, and `REALSEE_REGION` (`global` or `cn`). Configure secrets locally and obtain consent before upload. Follow the [credential and usage guide](docs/usage.md#credentials-and-upload-consent) for setup and CLI examples.

[Official sample panoramas](.agents/skills/argus/references/examples.md) can be downloaded separately; they are not bundled with the skill. Downloading samples does not authorize uploading them.

### Blender: existing evidence → editable scene

Example request:

> Use $realsee-blender-reconstruction with the exports in data/. Rebuild the evidenced space as an editable Blender scene, save output/reconstruction_native.blend, and verify geometry and material edits after reopening.

The skill prioritizes layout, walls, floors, ceilings, openings, and connections, then refines the requested furniture, materials, and lighting. Walkthroughs, physics exports, and web previews are available when requested.

See the [Blender guide](.agents/skills/realsee-blender-reconstruction/README.md) for input preparation, local requirements, and deliverables. In Claude Code, use the plugin-qualified skill names shown above.

## PanoToVR: panoramas → VR space

Install with `npx skills add realsee-developer/skills@v2.4.0 --skill panotovr --agent codex`, or use `.` for a local checkout. Ask the agent to use PanoToVR to upload the selected panorama directory and create a VR space. See the [PanoToVR guide](.agents/skills/panotovr/README.md) for dependencies, credentials, commands, and polling recovery. It uses a separate API from Argus.

## Documentation

### Users

| Topic | Guide |
| --- | --- |
| Installation and supported hosts | [Install overview](docs/install-guides.md) · [Claude Code](docs/claude-plugin.md) · [Codex](docs/codex.md) · [WorkBuddy](docs/workbuddy.md) |
| Workflows and credential setup | [Usage](docs/usage.md) |
| Argus input, output, and examples | [Argus guide](.agents/skills/argus/README.md) · [Examples](.agents/skills/argus/references/examples.md) |
| Native scene reconstruction and editing | [Blender guide](.agents/skills/realsee-blender-reconstruction/README.md) |
| Troubleshooting and capability access | [Support](SUPPORT.md) · [Argus troubleshooting](.agents/skills/argus/references/troubleshooting.md) |

### Integrators and maintainers

| Topic | Reference |
| --- | --- |
| Argus interfaces | [Gateway OpenAPI](.agents/skills/argus/references/argus-gateway-openapi.json) · [Algorithm I/O](.agents/skills/argus/references/algorithm-io.md) · [Output schema](.agents/skills/argus/references/argus-output.schema.json) |
| Repository structure and agent discovery | [Architecture](ARCHITECTURE.md) · [Machine index](llms.txt) · [Agent guide](AGENTS.md) |
| Changes and releases | [Development](docs/development.md) · [Contributing](CONTRIBUTING.md) · [Release guide](docs/release.md) · [Distribution checklist](docs/public-distribution.md) |
| Security | [Security policy](SECURITY.md) |

Argus product resources: [Product](https://argus.realsee.ai/) · [Demo](https://h5.realsee.ai/argus) · [Research](https://argus-paper.realsee.ai/) · [Developer platform](https://developer.realsee.ai/). These describe the broader product; the installable Argus skill supports the panorama workflow above.

## Versions

| Source | Contents |
| --- | --- |
| Current `main` | Argus, PanoToVR, and Blender reconstruction |
| Stable release `v2.4.0` | All three skills, with Argus local checks, offline reports, and WorkBuddy guidance; pin `realsee-developer/skills@v2.4.0` |
| Previous `v2.3.1` | All three skills with the fast-uri advisory fixed |
| Previous `v2.3.0` | First version containing PanoToVR; the dependency advisory was fixed in v2.3.1 |
| Previous `v2.2.0` | Argus and Blender; does not contain PanoToVR |
| Previous `v2.0.0` | Argus only; does not contain Blender reconstruction |
| Legacy `v1.0.2` | Old square-image and single-GLB workflow; see [migration guidance](.agents/skills/argus/references/migration-v2.md) |

A merge into `main` does not update an existing release or its downloadable assets. Check [GitHub Releases](https://github.com/realsee-developer/skills/releases) for published tags and artifacts. Current Argus release metadata is recorded in `release-channel.json`.

## Development

Canonical skill sources live under `.agents/skills/`. Edit those sources and regenerate distributions; do not edit the copies in `plugins/realsee-skills/` or `arkclaw/argus/` directly.

```bash
npm run rebuild
npm run ci
```

See the [development guide](docs/development.md) for prerequisites and focused checks. Repository CI checks packaging and runtime contracts; it does not perform remote Argus processing or a Blender reconstruction.

## License

Source-available under the [Realsee SDK License Agreement](LICENSE). This is not an OSI-approved open source license.


### License update scope

The shared tooling package and non-Argus skills use the Realsee SDK License Agreement dated 2026-09-22. The Argus research project, model weights and Argus skill directories retain their separate existing licenses; their files are unchanged by this update.

## Realsee AI Public Beta (0.3.1)

Use Codex, Claude Code, or Antigravity with the [global MCP service](https://mcp.realsee.ai/mcp). These skills are available in this source tree only, outside the stable release. Start with [Connect](.agents/skills/realsee-ai-connect/SKILL.md). See the [setup guide](https://developer.realsee.ai/skills), ask in [#developer-help](https://discord.gg/JvxBZJkbNZ), or report a [skill issue](https://github.com/realsee-developer/skills/issues).

- [realsee-ai-account](.agents/skills/realsee-ai-account/SKILL.md) — Check your Realsee account ID, authorized team, and permissions on realsee.ai.
- [realsee-ai-albums](.agents/skills/realsee-ai-albums/SKILL.md) — Find or create space collections on realsee.ai.
- [realsee-ai-cli](.agents/skills/realsee-ai-cli/SKILL.md) — Install, update, or troubleshoot the optional Realsee AI CLI for realsee.ai. Sign in or out from your terminal.
- [realsee-ai-connect](.agents/skills/realsee-ai-connect/SKILL.md) — Connect Console and Editor on realsee.ai with a single sign-in from Codex, Claude Code, or Antigravity.
- [realsee-ai-deliverables](.agents/skills/realsee-ai-deliverables/SKILL.md) — Run read-only batch delivery checks on realsee.ai for missing, expired or restricted files. Download, quote or generate panoramas, RAW, models, point clouds, videos, floor plans or CAD on request.
- [realsee-ai-insights](.agents/skills/realsee-ai-insights/SKILL.md) — Review operations on realsee.ai. Compare traffic, visitor actions, sources and geography and flag declines.
- [realsee-ai-inspect](.agents/skills/realsee-ai-inspect/SKILL.md) — Check VR quality, floors, viewpoints, routes, VReo narration drafts and panorama authenticity on realsee.ai. Edit spaces, display, tours, tags, measurements, images, models and snapshots.
- [realsee-ai-leads](.agents/skills/realsee-ai-leads/SKILL.md) — Triage visitor messages and draft sales follow-ups on realsee.ai. Update lead status or notes on request.
- [realsee-ai-manage](.agents/skills/realsee-ai-manage/SKILL.md) — Manage projects, spaces, and departments on realsee.ai. Create, rename, copy, or delete spaces, check costs, and manage activation, renewals, internal notes, and batch operations.
- [realsee-ai-mcp](.agents/skills/realsee-ai-mcp/SKILL.md) — Set up or troubleshoot the shared Console and Editor connection to realsee.ai. Check missing tools, sign-in issues, and team permissions.
- [realsee-ai-media](.agents/skills/realsee-ai-media/SKILL.md) — Find and preview media on realsee.ai. Upload supported files directly with the CLI or through a secure relay.
- [realsee-ai-members](.agents/skills/realsee-ai-members/SKILL.md) — Find team members on realsee.ai, check their roles, edit their names, and move them between departments.
- [realsee-ai-projects](.agents/skills/realsee-ai-projects/SKILL.md) — Find project folders on realsee.ai. Search spaces by ID, owner, type, device, date or status. Check shared project permissions and capture details.
- [realsee-ai-sharing](.agents/skills/realsee-ai-sharing/SKILL.md) — Share a space on realsee.ai with a link, QR code, or embed. Prepare unbranded links and channel drafts, or set a six-digit visitor PIN privately.
- [realsee-ai-space](.agents/skills/realsee-ai-space/SKILL.md) — Look up a space on realsee.ai by code. Check project permissions, processing, activation, access, notes and task history.
- [realsee-ai-transfer](.agents/skills/realsee-ai-transfer/SKILL.md) — Check whether you can transfer spaces on realsee.ai, resolve blockers, and transfer ownership to a specific account and team.
