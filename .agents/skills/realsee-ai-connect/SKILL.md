---
name: realsee-ai-connect
metadata:
  version: "0.3.2"
description: Connect Console and Editor on realsee.ai with a single sign-in from Codex, Claude Code, or Antigravity.
---

# Connect Realsee management and editing

## Plugin connections and teams

If the region is unclear, ask before using same-named tools or teams. Never access domestic data. Console and Editor share one native OAuth grant per host at `https://mcp.realsee.ai/mcp` (`realsee-ai`, Antigravity entry `mcp`). Both default to compact. Reuse the same connection. New authorization requires a browser. Never reuse legacy tokens.

For identity checks call `whoami` with `{}` for `user_id_str` and `team_source`. Verify `region` = `ai` and `service` = `realsee-ai`. The grant covers one team. Omit caller team arguments from all tool calls. Verify Editor access with `edit_context_get` on the exact space. Stop on mismatch.

Keep tool names unprefixed. Call `whoami`, `permissions_get`, `project_search`, `space_get` and all Console writes directly. For other Console reads choose from the `console_read` action enum in `tools/list`. Use `console_describe` with an `actions` array for `specs` (`action`, `description`, `input_schema`), then `console_read` with `action` and matching `input`. Stop if unavailable.

Call `permissions_get` with `{}` for the current team's effective MCP permissions in real time (`permissions: string[]`). Check membership and permissions per request. If authorization is missing or expired, stop and ask the user to reauthorize through the host’s native MCP connection. To switch teams or correct a team mismatch, have the user reauthorize there and select the target team. If the user lacks permission in the verified team, ask the user to contact the team administrator. Never retry under another team.

After reauthorization, discard previous selections, plans and approvals. Rediscover tools and verify `whoami` again. Never automatically replay a write. Repeat preflight and obtain fresh approval before any new write. Show region, service, team, target, impact and cost before approval. Risky or billable actions require second explicit confirmation and fresh native approval.

## Workflow

For add-on task details, private downloads, export quotes and generation use realsee-ai-deliverables. Confirm the exact task and keep signed URLs out of chat.

OAuth issuer `https://mcp.realsee.ai`. Use `/.well-known/oauth-protected-resource/mcp`, `/.well-known/oauth-authorization-server` and root `/oauth/*` on that origin. Retired endpoints do not redirect. When replacing a retired endpoint, require fresh consent. Never migrate an old token.

For remote setup, see realsee-ai-mcp. Only the user may confirm a return address, including a local one. Cancel if unsure.

Reply in the user's language. For advice only, explain without connecting. If the initial list omits `whoami`, search the selected connection by exact tool name, including deferred tools when supported. If unavailable, stop. Never substitute a department lookup.

## Choose the service first

- Route by outcome. The same menu function always uses one workflow, wherever it appears. Reuse Console for account checks, project lookup, structural VR inspection, space management (including ordinary renames, activation and renewal), sharing, albums, members, transfers, leads and analytics.
- Even from an Editor menu, use realsee-ai-media for library search, preview and library uploads, realsee-ai-deliverables for add-on quotes, generation and downloads, and realsee-ai-sharing for visitor links and access. Never turn a request to select existing media into an upload. For image-tag uploads or narration speech, use the Editor workflow in realsee-ai-inspect and check cost and approval first.
- Editor defaults to compact. Use the matching `specs[].tool` returned by `edit_context_get`. Expect `edit_read` or legacy `edit_read_*` for reads, one of five `edit_change_*` tools for writes. Never infer a route or retry another name. Pass `action` and `input`. Never route Editor through `console_read`. Require one-time native host approval for each Editor write.
- Use realsee-ai-inspect for Editor profiles, display, attachments, tours, annotations, point visibility and connections, model and image edits, snapshots and Five selections. Changing the initial view uses the same read, camera choice, approval and save from any entry.
- Check Editor permissions for this team and space. Use `edit_context_get` with the exact `resource_code` and optionally `for_actions`. Call `edit_capability_list` only for missing capability fields or an explicit full inventory. Stop if the connection, permission or requested tool is missing. Never substitute a Console write. Keep account details, source URLs, tickets and logs out of Editor replies and errors.
- Prefer native chat controls for Editor. If a choice is missing, ask in chat. Reuse a valid selection. Use Five WebUI only for missing FiveState or geometry required by the task, or when the user requests model visualization. Visual controls alone cannot grant approval. A choice never authorizes a write.
- For model replacement or discard, use the generated model preflight in realsee-ai-inspect. Filter changes submit full processing. Stop unless no charge is verified.
- For a single applied text or image tag, manual ruler or snapshot deletion, preflight without `plan_ref` under separate host approval. A deletion plan is not user approval. In chat, show the exact target, impact and possible cost, obtain a second explicit confirmation from the user, then require one-time native host approval for the exact execution call with the single-use `plan_ref`. Never approve for the user.

## Choose objects across turns

For ambiguous targets, show unique short codes (A, B, …) with distinguishing details. Keep the code → exact reference and revision map in this conversation for the pending list, region, connection, team, resource and task. Sort without renumbering. On refresh, scope change or lost context, discard old choices and issue new codes. Never send display codes to MCP.

For multi-object tasks use only the current host's available control. Use bare codes as option labels and show details separately. If the full set cannot be represented, ask for codes in chat. Single-target tools still take one verified target per call.

- **Codex** — When `request_user_input` is available, use one No/Yes question per code (No first), up to three per group. Match each question ID to one submitted answer. Collect every group for this list before taking only Yes items. Never treat notes, a default highlight or the answers array as multi-select.
- **Claude Code** — Use `AskUserQuestion` with `multiSelect: true` and 2–4 options per question. Give groups distinct questions. Match each exact question and parse submitted labels like `E, A` in reply order. Never parse names or notes as codes.
- **Antigravity** — Use `ask_question` with `is_multi_select: true` only when supported. Read the matching result text (e.g. `A1: A, E` for question one), not form indices. A skipped question has no answer. A tool call, pending prompt or negotiated MCP Apps view is not an answer. In text-only sessions ask for codes.

Validate each group against its own codes. For a skipped group, ask for the complete set in text instead of merging partial answers. Accept a complete answer to this list or a deliberate code reply separated by spaces, commas, ， or 、. Cancel stops. For missing, empty, partial, stale, duplicate, unknown or out-of-limit answers, make no downstream call. Ask for the full set in the user's language and wait, e.g. “Reply with codes from this list (for example A, C), or cancel.” Use examples from the current list.

Echo the codes and targets. Carry only this set into the requested follow-up. A new selection replaces it. Never merge rounds. If the user says “continue” without a readable answer, ask for codes. Check all references and revisions before acting, stop on mismatch. Selection is not write approval. Risky or billable writes require a second explicit confirmation and one-time native host approval.

## Host setup

Reuse a working connection. For new consent require a browser. Never initiate OAuth or approve for the user. Report only verified, requested fields.

If authorization is needed, direct the user to a local interactive host. Do not start without a browser. Stop if the host cannot open it. After consent, the browser may return automatically. If prompted, only the user may enter the official one-time code in the authorization prompt of the same host session that opened the browser. Never paste it in chat or transfer it across hosts or devices. The Agent must never request or accept credentials or copy or forward authorization links, codes, callbacks or tokens. No CLI proxy, tunnels or port forwarding.

- Codex — Choose Connect on the plugin’s MCP service.
- Claude Code — Select the service in `/mcp` and choose Authenticate.
- Antigravity — On desktop use Plugins → Installed → MCP Servers → Authenticate. In the CLI use `/mcp` → Authenticate. Choose the single `mcp` entry. For official code entry use **Enter authorization code** → **Submit** on desktop or the original CLI prompt.

When the user returns, rediscover tools and schemas in that host. Verify team and access before resuming.

The optional terminal CLI has its own grant. Never use it to repair or verify a plugin connection. Compare grants only on request and stop on mismatch.

## Read projects and VRs

Use `project_search` for candidates and `space_get` for details. Confirm ambiguous spaces. For structure use `console_read` with action `vr_inspect`.

- For “Check this folder's deliveries”, use realsee-ai-projects for exact membership, realsee-ai-space for each project's access, realsee-ai-deliverables for existing files and realsee-ai-inspect for quality checks. Use explicit selections if folder scope cannot be verified. Never widen to all projects, infer project rights from team permissions, generate, download or share during a check.
- Use realsee-ai-inspect for route reachability and save verification, VReo draft review and panorama authenticity questions. Keep reviews read-only.
- Use realsee-ai-insights for traffic changes and realsee-ai-leads for a sales follow-up list. Never identify visitors from analytics, change lead status or send messages as part of a review.

## Manage projects in this host

Use only current, discovered tools. For a user-requested change, verify the team and availability of the requested action, resolve the exact target, and follow the host’s native approval policy. Stop on denial. Never provide confirmation on the user's behalf or retry an uncertain mutation. Use the management skill when available.

## Console tool reference

Replace example values with verified business data. For transfers, DEST identifies the receiving team.

<!-- realsee:contract -->

Console and Editor share one authorized team per regional MCP connection. Check the team with `whoami {}`. For a missing action or denied permission, stop and explain the limit. Only ask the user to reauthorize through the host’s MCP settings for missing or expired sign-in or to switch teams. Verify the team again before continuing. Use listed standalone tools directly. For `console_read`, check `console_describe` first, then call e.g. `{"action":"lead_list","input":{"status":"unprocessed"}}`.

Folder admins on realsee.ai can use `project_search` with `{"folder_keyword":"East"}` to find folders. Confirm ambiguous names by ID. For the read-only member view, use `{"folder_id":"1","folder_keyword":"","page_size":1,"verify_spaces":true}`. An empty keyword lists all projects. A nonblank keyword filters projects. Omitting `folder_keyword` selects the admin view. Membership is checked on each member-view request. On denial or error, stop without switching views. Keep the same arguments and pass each nonempty `folder_page.next` as `after`, even after an empty page. Only use `pair_verified` rows for space checks.

| Tool | Arguments | Result fields |
| --- | --- | --- |
| `lead_list` | `{"status":"unprocessed"}` | `page`, `page_size`, `total`, `total_pages`, `list` |
| `lead_update` | `{"resource_code":"SPACE_ID","id":1,"expected_revision":"0000000000000000000000000000000000000000000000000000000000000000","status":"processed"}` | `resource_code`, `id`, `status` |
| `space_distribution_get` | `{"resource_code":"SPACE_ID","channel":"embed"}` | `resource_code`, `channel`, `content`, `format` |
| `space_share_settings_update` | `{"resource_code":"SPACE_ID","expected_name":"Studio","action":"enable"}` | `resource_code`, `status`, `confirmation_url`, `expires_in` |
| `space_access_stats` | `{"start_timestamp":1767225600,"end_timestamp":1767830399,"resource_code":"SPACE_ID"}` | `start_timestamp`, `end_timestamp`, `resource_code`, `pv`, `uv`, `revisit_uv`, `avg_point_view`, `avg_stay_duration`, `stay_duration`, `graph_data`, `total_pv`, `actions` |
| `space_report_export` | `{"start_timestamp":1767225600,"end_timestamp":1767830399,"resource_code":"SPACE_ID","expected_name":"Studio","report":"operation"}` | `resource_code`, `status`, `confirmation_url`, `expires_in` |
| `space_share_get` | `{"resource_code":"SPACE_ID"}` | `resource_code`, `active`, `password_required`, `has_brand`, `visitor_live` |
| `space_share_link_get` | `{"resource_code":"SPACE_ID"}` | `resource_code`, `share_url` |
| `space_access_update` | `{"resource_code":"SPACE_ID","visitor_live":"close","expected_visitor_live":"inherit"}` | `status`, `project_id`, `resource_code` |
| `member_search` | `{}` | `page`, `page_size`, `total`, `total_pages`, `list` |
| `member_get` | `{"user_code":"USER_ID"}` | `user_code`, `biz_user_name`, `department_id`, `status`, `is_owner`, `is_self`, `roles` |
| `role_list` | `{}` | `page`, `page_size`, `total`, `total_pages`, `list` |
| `member_profile_update` | `{"user_code":"USER_ID","expected_department_id":1,"expected_name":"Team","name":"Studio"}` | `status`, `user_code` |
| `member_department_move` | `{"user_code":"USER_ID","expected_department_id":1,"department_id":2}` | `status`, `user_code` |
| `album_list` | `{}` | `page`, `page_size`, `total`, `total_pages`, `list` |
| `album_get` | `{"album_code":"ALBUM_ID"}` | `album_code`, `name`, `group_type`, `is_active`, `space_count` |
| `album_node_list` | `{"album_code":"ALBUM_ID"}` | `page`, `page_size`, `total`, `total_pages`, `list` |
| `album_space_list` | `{"album_code":"ALBUM_ID","node_code":"NODE_ID"}` | `page`, `page_size`, `total`, `total_pages`, `list` |
| `album_create` | `{"name":"Gallery"}` | `status`, `album_code`, `node_code` |
| `album_rename` | `{"album_code":"ALBUM_ID","name":"Gallery","expected_name":"Original"}` | `status`, `album_code`, `node_code` |
| `album_node_create` | `{"album_code":"ALBUM_ID","node_code":"NODE_ID","name":"Gallery"}` | `status`, `album_code`, `node_code` |
| `album_node_rename` | `{"album_code":"ALBUM_ID","node_code":"NODE_ID","name":"Gallery","expected_name":"Original"}` | `status`, `album_code`, `node_code` |
| `album_node_remove` | `{"album_code":"ALBUM_ID","node_code":"NODE_ID","expected_name":"Original"}` | `status`, `album_code`, `node_code` |
| `album_space_add` | `{"album_code":"ALBUM_ID","node_code":"NODE_ID","resource_code":"SPACE_ID"}` | `status`, `album_code`, `node_code` |
| `album_space_remove` | `{"album_code":"ALBUM_ID","node_code":"NODE_ID","resource_code":"SPACE_ID"}` | `status`, `album_code`, `node_code` |
| `album_primary_set` | `{"album_code":"ALBUM_ID","node_code":"NODE_ID","resource_code":"SPACE_ID"}` | `status`, `album_code`, `node_code` |
| `insight_operation_summary` | `{"start_timestamp":1767225600,"end_timestamp":1767830399}` | `pv`, `uv`, `revisit_uv`, `avg_point_view`, `avg_stay_duration`, `stay_duration`, `graph_data` |
| `insight_operation_list` | `{"start_timestamp":1767225600,"end_timestamp":1767830399}` | `page`, `page_size`, `total`, `total_pages`, `list` |
| `insight_increment_summary` | `{"start_timestamp":1767225600,"end_timestamp":1767830399}` | `total_pv`, `actions` |
| `insight_increment_list` | `{"start_timestamp":1767225600,"end_timestamp":1767830399,"dimension":"source"}` | `page`, `page_size`, `total`, `total_pages`, `list` |
| `insight_action_list` | `{"start_timestamp":1767225600,"end_timestamp":1767830399}` | `page`, `page_size`, `total`, `total_pages`, `list` |
| `media_list` | `{}` | `page`, `page_size`, `total`, `total_pages`, `list` |
| `media_preview` | `{"material_code":"MEDIA_ID"}` | `material_code`, `title`, `resource_type`, `file_size`, `create_timestamp`, `preview_url` |
| `media_upload_init` | `{"filename":"image.png","size":1024,"sha256":"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"}` | `upload_id`, `upload_url`, `expires_in` |
| `media_register` | `{"upload_id":"UPLOAD_ID"}` | `status`, `material_code` |
| `whoami` | `{}` | `user_id_str`, `team_source`, `region`, `service` |
| `permissions_get` | `{}` | `permissions` |
| `project_capture_get` | `{"project_id":"PROJECT_ID"}` | `project_id`, `name`, `create_timestamp`, `area`, `edit_area`, `observer_count`, `device_type`, `device_type_text`, `device_model`, `vr_app_version` |
| `entity_search` | `{"resource_code":"SPACE_ID","keywords":"Studio"}` | `page`, `page_size`, `total`, `total_pages`, `list` |
| `space_remark_get` | `{"resource_code":"SPACE_ID"}` | `resource_code`, `name`, `internal_remark`, `revision` |
| `space_remark_update` | `{"resource_code":"SPACE_ID","expected_name":"Studio","expected_revision":"0000000000000000000000000000000000000000000000000000000000000000","internal_remark":"Reviewed"}` | `status`, `project_id`, `resource_code` |
| `project_search` | `{"page":1,"page_size":10}` | `page`, `page_size`, `total`, `total_pages`, `pair_verified`, `folders`, `folder_page`, `list` |
| `space_get` | `{"resource_code":"SPACE_ID"}` | `project_id`, `resource_code`, `name`, `project_type`, `main_status`, `active_status`, `observer_num`, `status`, `device_type_text`, `create_timestamp`, `active_timestamp`, `in_active_period`, `password_required`, `project_access` |
| `project_get` | `{"project_id":"PROJECT_ID"}` | `project_id`, `name`, `project_type`, `device_type_text`, `status`, `status_text`, `sub_status` |
| `space_activity_list` | `{"resource_code":"SPACE_ID","page":1}` | `resource_code`, `page`, `page_size`, `total`, `total_pages`, `list` |
| `deliverable_quote` | `{"resource_code":"SPACE_ID","task_type":"panorama"}` | `resource_code`, `task_type`, `options`, `result`, `price`, `approval`, `expires_in` |
| `deliverable_generate` | `{"resource_code":"SPACE_ID","task_type":"panorama","expected_team":"TEAM","expected_name":"Studio","kind":"credits","units":1,"unit":"Credits","remaining":7,"plan_id":"AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"}` | `resource_code`, `status`, `confirmation_url`, `expires_in` |
| `deliverable_list` | `{"resource_code":"SPACE_ID"}` | `resource_code`, `task_types`, `products` |
| `deliverable_task_list` | `{"resource_code":"SPACE_ID","page":1}` | `resource_code`, `page`, `page_size`, `total`, `total_pages`, `list` |
| `deliverable_task_get` | `{"resource_code":"SPACE_ID","task_ref":"AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"}` | `resource_code`, `task` |
| `deliverable_download` | `{"resource_code":"SPACE_ID","expected_name":"Studio","task_ref":"AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"}` | `resource_code`, `status`, `confirmation_url`, `expires_in` |
| `project_create` | `{"name":"Example"}` | `status`, `project_id`, `resource_code` |
| `space_rename` | `{"resource_code":"SPACE_ID","name":"Example"}` | `status`, `project_id`, `resource_code` |
| `space_batch_preview` | `{"operation":"copy","resource_codes":["SPACE_ID"]}` | `operation`, `spaces`, `plan_id`, `expires_in` |
| `space_batch_copy` | `{"plan_id":"ppppppppppppppppppppppppppppppppppppppppppp","targets":[{"resource_code":"SPACE_ID","expected_name":"Studio"}]}` | `operation`, `results` |
| `space_batch_delete` | `{"plan_id":"ppppppppppppppppppppppppppppppppppppppppppp","targets":[{"resource_code":"SPACE_ID","expected_name":"Studio"}]}` | `operation`, `results` |
| `space_transfer_check` | `{"resource_codes":["SPACE_ID"],"to_source":"DEST","to_user_code":"USER"}` | `operation`, `spaces`, `plan_id`, `expires_in`, `to_source`, `to_user_code` |
| `space_transfer` | `{"plan_id":"ppppppppppppppppppppppppppppppppppppppppppp","targets":[{"resource_code":"SPACE_ID","expected_name":"Studio"}],"to_source":"DEST","to_user_code":"USER"}` | `operation`, `results` |
| `space_activate` | `{"resource_code":"SPACE_ID","expected_team":"TEAM","expected_name":"Studio","previous_expiry":0,"option":1,"duration":"1 month","expiry_text":"Expires in one month","auto_renewal":false,"kind":"quota","units":1,"unit":"Tour Hosting","plan_id":"ppppppppppppppppppppppppppppppppppppppppppp"}` | `resource_code`, `status`, `previous_expiry`, `active_timestamp`, `active`, `auto_renewal` |
| `space_renew` | `{"resource_code":"SPACE_ID","expected_team":"TEAM","expected_name":"Studio","previous_expiry":0,"option":1,"duration":"1 month","expiry_text":"Expires in one month","auto_renewal":false,"kind":"quota","units":1,"unit":"Tour Hosting","plan_id":"ppppppppppppppppppppppppppppppppppppppppppp"}` | `resource_code`, `status`, `previous_expiry`, `active_timestamp`, `active`, `auto_renewal` |
| `space_activation_quote` | `{"resource_codes":["SPACE_ID"]}` | `operation`, `approval`, `expires_in`, `spaces` |
| `space_renewal_quote` | `{"resource_codes":["SPACE_ID"]}` | `operation`, `approval`, `expires_in`, `spaces` |
| `space_batch_activation_check` | `{"resource_codes":["SPACE_ID"]}` | `spaces`, `options` |
| `space_copy` | `{"resource_code":"SPACE_ID"}` | `status`, `project_id`, `resource_code` |
| `space_deactivate` | `{"resource_code":"SPACE_ID"}` | `status`, `project_id`, `resource_code` |
| `space_cancel_renewal` | `{"resource_code":"SPACE_ID"}` | `status`, `project_id`, `resource_code` |
| `space_bind` | `{"resource_code":"SPACE_ID","entity_code":"ENTITY_ID","entity_name":"Example entity"}` | `status`, `project_id`, `resource_code` |
| `space_unbind` | `{"resource_code":"SPACE_ID","entity_code":"ENTITY_ID"}` | `status`, `project_id`, `resource_code` |
| `space_delete` | `{"resource_code":"SPACE_ID"}` | `status`, `project_id`, `resource_code` |
| `department_list` | `{"page":1}` | `page`, `page_size`, `total`, `total_pages`, `list` |
| `department_create` | `{"parent_id":1,"name":"Studio"}` | `status`, `department_id` |
| `department_rename` | `{"department_id":2,"name":"Studio"}` | `status`, `department_id` |
| `department_delete` | `{"department_id":2}` | `status`, `department_id` |
| `vr_inspect` | `{"resource_code":"SPACE_ID","page":1,"page_size":10}` | `page`, `page_size`, `total`, `total_pages`, `resource_code`, `from_type`, `has_model_reference`, `panorama_count`, `floors`, `viewpoints` |

<!-- /realsee:contract -->

## Public Beta feedback

For help, use [#developer-help](https://discord.gg/JvxBZJkbNZ). Report skill issues at [GitHub](https://github.com/realsee-developer/skills/issues). Include the host and version. Omit credentials, private links, and customer data.
