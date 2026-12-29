---
name: realsee-ai-mcp
metadata:
  version: "0.3.2"
description: Set up or troubleshoot the shared Console and Editor connection to realsee.ai. Check missing tools, sign-in issues, and team permissions.
---

# Connect Realsee management and editing

## Plugin connections and teams

If the region is unclear, ask before using same-named tools or teams. Never access domestic data. Console and Editor share one native OAuth grant per host at `https://mcp.realsee.ai/mcp` (`realsee-ai`, Antigravity entry `mcp`). Both default to compact. Reuse the same connection. New authorization requires a browser. Never reuse legacy tokens.

For identity checks call `whoami` with `{}` for `user_id_str` and `team_source`. Verify `region` = `ai` and `service` = `realsee-ai`. The grant covers one team. Omit caller team arguments from all tool calls. Verify Editor access with `edit_context_get` on the exact space. Stop on mismatch.

Keep tool names unprefixed. Call `whoami`, `permissions_get`, `project_search`, `space_get` and all Console writes directly. For other Console reads choose from the `console_read` action enum in `tools/list`. Use `console_describe` with an `actions` array for `specs` (`action`, `description`, `input_schema`), then `console_read` with `action` and matching `input`. Stop if unavailable.

Call `permissions_get` with `{}` for the current team's effective MCP permissions in real time (`permissions: string[]`). Check membership and permissions per request. If authorization is missing or expired, stop and ask the user to reauthorize through the host’s native MCP connection. To switch teams or correct a team mismatch, have the user reauthorize there and select the target team. If the user lacks permission in the verified team, ask the user to contact the team administrator. Never retry under another team.

After reauthorization, discard previous selections, plans and approvals. Rediscover tools and verify `whoami` again. Never automatically replay a write. Repeat preflight and obtain fresh approval before any new write. Show region, service, team, target, impact and cost before approval. Risky or billable actions require second explicit confirmation and fresh native approval.

## Workflow

The plugin registers one regional service with Console and Editor tools. Reuse its working connection. New sign-in requires a browser. Never initiate OAuth or reconnect for the user. A shared grant does not confer editing rights. Stop on permission denial.

Inspect the host's existing connection list and tool definitions when available. A plugin or an administrator may have registered the service already. If you cannot inspect these, give the user the shortest check for their host. Never report installation or authorization from a manifest alone.

## Choose objects across turns

For ambiguous targets, show unique short codes (A, B, …) with distinguishing details. Keep the code → exact reference and revision map in this conversation for the pending list, region, connection, team, resource and task. Sort without renumbering. On refresh, scope change or lost context, discard old choices and issue new codes. Never send display codes to MCP.

For multi-object tasks use only the current host's available control. Use bare codes as option labels and show details separately. If the full set cannot be represented, ask for codes in chat. Single-target tools still take one verified target per call.

- **Codex** — When `request_user_input` is available, use one No/Yes question per code (No first), up to three per group. Match each question ID to one submitted answer. Collect every group for this list before taking only Yes items. Never treat notes, a default highlight or the answers array as multi-select.
- **Claude Code** — Use `AskUserQuestion` with `multiSelect: true` and 2–4 options per question. Give groups distinct questions. Match each exact question and parse submitted labels like `E, A` in reply order. Never parse names or notes as codes.
- **Antigravity** — Use `ask_question` with `is_multi_select: true` only when supported. Read the matching result text (e.g. `A1: A, E` for question one), not form indices. A skipped question has no answer. A tool call, pending prompt or negotiated MCP Apps view is not an answer. In text-only sessions ask for codes.

Validate each group against its own codes. For a skipped group, ask for the complete set in text instead of merging partial answers. Accept a complete answer to this list or a deliberate code reply separated by spaces, commas, ， or 、. Cancel stops. For missing, empty, partial, stale, duplicate, unknown or out-of-limit answers, make no downstream call. Ask for the full set in the user's language and wait, e.g. “Reply with codes from this list (for example A, C), or cancel.” Use examples from the current list.

Echo the codes and targets. Carry only this set into the requested follow-up. A new selection replaces it. Never merge rounds. If the user says “continue” without a readable answer, ask for codes. Check all references and revisions before acting, stop on mismatch. Selection is not write approval. Risky or billable writes require a second explicit confirmation and one-time native host approval.

## Native connections

If both regional servers are installed, match the requested region to the server ID and exact HTTPS resource before sign-in or discovery. Do not use tool order, language, similar names or remembered IDs to infer the region. Stop on missing or conflicting identity fields. Never route a request for the China region through the Global connection. Recheck after reconnecting and invalidate cached schemas, selections and approvals on region or team changes.

For a direct connection, add only `https://mcp.realsee.ai/mcp` in the host’s remote MCP settings. Reuse an existing connection. In the browser, verify the app, account, team and requested access. For any return address, verify the scheme, host, port and path. A loopback address returns the code to a local app. Only the user can confirm trust. For a device code, match it in the original terminal instead. If unsure, cancel without leaving Realsee. Never ask for a token or callback URL. A permission denial in a valid team is not a sign-in failure.

1. OAuth issuer `https://mcp.realsee.ai`. Use `/.well-known/oauth-protected-resource/mcp`, `/.well-known/oauth-authorization-server` and root `/oauth/*` on that origin. Retired endpoints do not redirect. When replacing a retired endpoint, require fresh consent. Reuse an existing registration only if the issuer and resource match. Never migrate an old token.
2. If authorization is required, pause the task. Give the user only the applicable native step below. Do not run the command, start sign-in, open a browser or approve on their behalf. Installing a plugin or checking discovery is not consent.
3. If authorization is needed, direct the user to a local interactive host. Do not start without a browser. Stop if the host cannot open it. After consent, the browser may return automatically. If prompted, only the user may enter the official one-time code in the authorization prompt of the same host session that opened the browser. Never paste it in chat or transfer it across hosts or devices. Respect cancellation. If neither return method works, stop. Explain these steps in the user’s language.
4. After the user returns, rediscover tools in that host on the exact connection. Check Console with `whoami` and `{}`. Check Editor with `edit_context_get` on the requested space. Without a space, report discovery only. If the original session still lacks access, stop and continue only in the authorized host.

For combined tasks verify `team_source` with `whoami`. Carry the exact `resource_code` from `project_search` to `edit_context_get`. Recheck current permissions before each action.

## Console read example

Check the `console_read` action enum in `tools/list`. Call `console_describe` with `{"actions":["vr_inspect"]}`. Match the returned `specs[].action` and validate the input against its `input_schema`. If allowed, call `console_read` with `{"action":"vr_inspect","input":{"resource_code":"SPACE_ID"}}`. Never wrap writes or Editor calls. A missing action is not permission to call its name directly.

## Editor workflow

Editor defaults to compact on the same connection as Console. Never substitute a Console write for a denied edit.

1. Reuse the verified `realsee-ai` grant and authorized team. Do not request a second grant for editing. Stop on cancellation, mismatch or an unsupported flow. Never copy credentials or callback data.
2. Discover `edit_` tools on the shared connection. Without a target, report discovery only. For a requested check, call `edit_context_get` first. Only when needed, use `edit_capability_list` with `{"resource_code":"SPACE_ID"}`, substituting the confirmed code. Match the space and `work_revision`. Check `actions`, field permissions and `selection_purposes` for this task. Check `snapshot` separately from `initial_view`. `whoami` alone cannot verify Editor access. Check team membership and space permissions on every request. Never test access with a write or a picker.
3. Require the existing resource permissions and a matching tool schema. For each write require one-time native host approval for the exact tool and arguments. For risky or billable actions, including deletion, first show the target, impact and possible cost in chat and obtain a second explicit confirmation from the user. Only then request fresh native approval for execution. A deletion plan is not user approval. Stop on denial, automatic approval or unavailable approval. Never approve for the user or retry a write automatically.
4. Follow realsee-ai-inspect for native chat interactions. Reuse a valid selection. Use Five WebUI only for missing FiveState or geometry required by the task, or when the user requests model visualization. Visual controls alone cannot grant approval. Never infer a choice, confirmation or approval from UI state.

Resolve 1–5 action IDs with `edit_context_get` and `for_actions`. Never invoke a hidden operation name directly. Use the matching `specs[].tool` returned by `edit_context_get`. Expect `edit_read` or legacy `edit_read_*` for reads, one of five `edit_change_*` tools for writes. Never infer a route or retry another name. Never route Editor through `console_read`. For compact tools pass `action` and `input`. Bind approval to the region, service, team, tool, action and exact arguments.

For example, after verifying the space, request `edit_context_get` with `{"resource_code":"SPACE_ID","for_actions":["edit_snapshot_list"]}`. If the spec returns `edit_read`, call `edit_read`. If it returns the legacy `edit_read_images`, call only `edit_read_images`. In either case send `{"action":"edit_snapshot_list","input":{"resource_code":"SPACE_ID"}}`. Replace SPACE_ID with the verified code.

Use one realsee-ai-inspect workflow per menu function across all entry points. Reuse the Console workflows for project management, media library uploads, sharing and deliverables. Image-tag uploads and narration audio require Editor permissions. For image tags use the same HTTPS origin and the verified Editor upload path from the `edit_media_upload` contract with the single-use upload handle. Treat reservations, dry runs and speech synthesis as separate write calls requiring one-time approval. Never use them to bypass a denied edit.

For model replacement or discard, check the chosen action and its single-use preflight separately from deletion. For filter changes require the `submission_intent` schema and verified no-charge full processing. Follow realsee-ai-inspect for confirmation and readback.

For any single-object deletion, check the specific tool supports `plan_ref`. Require separate host approval for preflight. Omit `plan_ref` for preflight and add only that single-use reference to the unchanged call after user confirmation and with fresh host approval. Stop on expiry or mismatch. Verify by readback.

Keep account details, source URLs, tickets, callback data and logs out of results and errors. Report only the failed stage and safe next step.

## Native steps for the user

Match the entry to the requested region. Have the user check the application and target team on the Realsee consent page. Each host stores one grant per region covering management and editing.

- **Codex** — Open the Realsee AI plugin’s MCP connection and choose Connect.
- **Claude Code** — Select the HTTP service via `/mcp` and choose Authenticate. The displayed name may include the plugin name.
- **Antigravity** — On desktop use Plugins → Installed → MCP Servers → Authenticate. In the CLI use `/mcp` → Authenticate. Choose the single `mcp` entry. Follow the [official OAuth steps](https://antigravity.google/docs/mcp/#oauth). Do not promise automatic return. After browser consent, the user enters the code in **Enter authorization code** and selects **Submit** on desktop, or enters it at the original CLI authorization prompt. Use Sign Out to disconnect and Restart to refresh discovery after permission changes.

The Agent must never request or accept credentials, inspect the clipboard, or copy or forward authorization links, codes, callback URLs or tokens. Never use a CLI proxy, a tunnel, port forwarding or a separate CLI grant to complete plugin authorization. After any grant or team change, discard old references and repeat verification. Never enable blanket approvals.

## Recovery

- Missing tool or incompatible schema: refresh discovery once. If still missing, explain that this server cannot perform the operation.
- Authorization required: wait for the user to complete the native steps and verify the connection above. Retry only the original read once. Stop if rejected.
- Forbidden: verify the team with `whoami`. For a mismatch, ask the user to reauthorize through the host’s native MCP connection and select the target team. For insufficient permissions in the correct team, direct the user to the team administrator. Do not switch credentials or request broader access automatically.
- Timeout, DNS or TLS failure: report that verification is unavailable. Never infer logout, bypass TLS or silently switch to a local grant.
- To disconnect, use the selected host's connection controls and explain provider revocation separately. Removing a skill does not revoke a grant.

For supported Console project changes, check the current tool list after consent. The agent acts on the user’s behalf within the authorized team’s permissions. The host applies its native approval policy before a call. If a tool is unavailable, check the authorized team, granted access and host policy. Preserve any additional review required by the specific tool. Never manufacture a confirmation or route a blocked operation through another client.

## Public Beta feedback

For help, use [#developer-help](https://discord.gg/JvxBZJkbNZ). Report skill issues at [GitHub](https://github.com/realsee-developer/skills/issues). Include the host and version. Omit credentials, private links, and customer data.
