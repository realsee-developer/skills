---
name: realsee-ai-cli
metadata:
  version: "0.3.0"
description: Install, update, or troubleshoot the optional Realsee AI CLI for realsee.ai. Sign in or out from your terminal.
---

# Use the optional Realsee CLI

Use only the Realsee AI connection for realsee.ai. Match the selected connection to `realsee-ai` and its verified origin. If the intended service is unclear, confirm it before signing in or querying. Never retry with another service or transfer its credentials.

Use this workflow for local or terminal requests. Remote account checks do not require the CLI. The commands below are guidance for the user. In a host without an authorized terminal, show the relevant steps without claiming to run them. An installation or configuration change requires a request for that action.

## Install or reuse

1. Check for an existing `realsee-ai` command before installing. Use `realsee-ai --version` and `realsee-ai doctor` for a requested local diagnostic. Check platform, version, installation, channel and update configuration. A required version is a compatibility target, not proof of a deployed service.
2. For a machine without Node.js, select one verified native release for macOS, Linux or Windows, matching arm64 or x64. Verify SHA-256 against the trusted release's SHA256SUMS. Name it `realsee-ai` or `realsee-ai.exe` on Windows. On macOS and Linux preserve executable permission. Use a user-owned directory on PATH and restart the host if needed. Do not bypass system security warnings.
3. For npm, use Node.js 22.18 or newer. Check the [CLI guide](https://developer.realsee.ai/ai/cli) first. For Public Beta, verify that the npm `beta` channel points to `0.3.0` before installing. Pin it with `npm install -g @realsee/realsee-ai-cli@0.3.0`. Stop if the channel or version does not match. For an approved offline package, first verify the archive and use `npm install -g --offline --ignore-scripts ./realsee-ai-cli-VERSION.tgz` from its directory, substituting the actual version. Never invent download links, assume public availability or install both copies on PATH.
4. Verify the resulting version and doctor output. If a prerequisite is missing, explain what to fix. Do not install a different tool or replace an existing binary without intent.

## Authorize the CLI independently

- Start with `realsee-ai auth status`. If the user only asked for status, report it and stop. An active grant needs no second sign-in. A refreshable grant can refresh during the next authorized read.
- When signed out or expired, use `realsee-ai login` only on an explicit sign-in request. Require a local browser. Stop if unavailable. The user approves in the browser. Recheck status. Never request credentials in chat.
- For an explicit terminal team check use `realsee-ai whoami`. Only return the requested fields. The CLI’s team may differ from the one in a plugin. A missing CLI grant tells you nothing about a host's sign-in.

## Plugin connections and teams

Apply this section only to plugin requests. A terminal status check needs no MCP call.

If the region is unclear, ask before using same-named tools or teams. Never access domestic data. Console and Editor share one native OAuth grant per host at `https://mcp.realsee.ai/mcp` (`realsee-ai`, Antigravity entry `mcp`). Both default to compact. Reuse the same connection. New authorization requires a browser. Never reuse legacy tokens.

For identity checks call `whoami` with `{}` for `user_id_str` and `team_source`. Verify `region` = `ai` and `service` = `realsee-ai`. The grant covers one team. Omit caller team arguments from all tool calls. Verify Editor access with `edit_context_get` on the exact space. Stop on mismatch.

Keep tool names unprefixed. Call `whoami`, `permissions_get`, `project_search`, `space_get` and all Console writes directly. For other Console reads choose from the `console_read` action enum in `tools/list`. Use `console_describe` with an `actions` array for `specs` (`action`, `description`, `input_schema`), then `console_read` with `action` and matching `input`. Stop if unavailable.

Call `permissions_get` with `{}` for the current team's effective MCP permissions in real time (`permissions: string[]`). Check membership and permissions per request. If authorization is missing or expired, stop and ask the user to reauthorize through the host’s native MCP connection. To switch teams or correct a team mismatch, have the user reauthorize there and select the target team. If the user lacks permission in the verified team, ask the user to contact the team administrator. Never retry under another team.

After reauthorization, discard previous selections, plans and approvals. Rediscover tools and verify `whoami` again. Never automatically replay a write. Repeat preflight and obtain fresh approval before any new write. Show region, service, team, target, impact and cost before approval. Risky or billable actions require second explicit confirmation and fresh native approval.

Check each host grant independently. Never infer plugin authorization from the terminal, start a local server or copy a grant.

## Maintain or disconnect

For a standalone build, check `realsee-ai update --check`. If configured, use `realsee-ai update` for an explicitly requested update. Restart the host. For an npm installation, use npm with the verified release and matching channel. Do not mix installation methods. If updates are unavailable, preserve the current version.

Before `realsee-ai logout`, explain that sign-out affects the terminal and any manually configured processes using its CLI grant. It does not disconnect a separately authorized host. Report a failed revocation and direct the user to provider account controls. Never print keyring contents, browser callbacks, authorization codes or tokens.

## Public Beta feedback

For help, use [#developer-help](https://discord.gg/JvxBZJkbNZ). Report skill issues at [GitHub](https://github.com/realsee-developer/skills/issues). Include the host and version. Omit credentials, private links, and customer data.
