### Fast tours and routes

Use the listed action schema. In compact mode follow `specs[].tool` even when related actions belong to different implementation groups. For narration and speech use the narration reference.

#### Tour stops

- Read `edit_fast_tour_list`, optionally by `fast_tour_ref`. The top-level `revision` covers the collection. Each stop also has a numeric `id` and its own `revision`. Check the visible panorama and current `work_revision`. Use `dry_run=true` before creating, batching or updating. Each call needs its own native approval.
- `edit_fast_tour_create` takes the collection revision, `name` (1–60 UTF-16 units), optional `title` and `description`, and exactly one of `pano`, `from_tag` or `view`. Only `pano` can take `look_at`, a different visible point. `from_tag` uses the numeric ID of an accessible applied tag. For `view` use a verified `pano_index`, longitude and latitude in radians and vertical `fov` in degrees (1 ≤ fov < 180).
- `edit_fast_tour_batch_create` takes `work_revision` plus the collection `expected_revision` and 1–10 `items`. Each needs `name` and a verified `view`. Do not repeat a name on the same panorama. Up to 200 stops total. Verify each result against its target. Distinguish `preview`, `created`, `already_exists`, `uncertain` and `not_sent`. Reconcile incomplete results by reading the list. Never replay the whole batch.
- `edit_fast_tour_update` requires numeric `id`, the item revision and nested `change`. Send only the requested name, title, description, playback or `change.view`. Reframing stays on the original panorama, regenerates thumbnails and clears the HD picture. Preserve audio. Check `after` against a fresh list. The response's top-level revision covers the collection.
- **Playback.** `edit_fast_tour_list` with `settings_only=true` supplies `move_speeds` and `play_speeds`. For a stop or defaults, use `move_speed` and `play_speed` from those lists, `move_effect` (`fly`, `montage`), `play_mode` (`left`, `right`, `left_right`, `right_left`) or integer `play_rotation` (0–360 degrees). `edit_fast_tour_settings_update` changes defaults and also accepts `can_play`.

#### Check a route or the impact of disconnecting two points

For “Can I walk from the entrance to the kitchen?” or “Which routes would break?”, stay read-only. Build the preview locally. Never call a write to simulate a change.

1. Resolve both endpoints using confirmed locations and visible zero-based `pano_index` values from `edit_observer_list`. Ask about ambiguous names. Open a visual view only if the user needs to identify a location. Never guess a room from an index.
2. Read `edit_work_get` for this space. Match `work_revision` and retain `graph_revision`. The returned `work.observers` already incorporates manual connections and disconnections. Keep original indices, exclude hidden points and use reciprocal edges from `accessible_nodes` or `accessibleNodes`. Never infer a link from proximity, line of sight or a fast tour. If the graph version is missing, adjacency is incomplete or the reads disagree, report unknown and stop planning.
3. Search the visible graph for a path, e.g. breadth first for the fewest hops. Show the ordered points and any break. For a specific pair check `edit_observer_connection_get` with `pano_index` and `other_index`. Match the graph version, `connected` and `override` (`default`, `connect` or `disconnect`).
4. For a proposed disconnection, remove the edge in both directions in the local copy. Look for a two-way alternative between the endpoints. Compare `edit_route_list` observer sequences in both directions for affected legs. Show detours and unresolved routes separately. Custom path length alone cannot prove impact. If no alternative is verified, stop. Suggest a repair for review without changing any connections.

#### Save or verify a route

Before any save, refresh context, graph and matching pair or route list. A change to `graph_revision`, visibility, permissions or the matching revision invalidates the preview and approval. Discard both, replan and preview again even if `work_revision` is unchanged. Neither route nor connection writes take a graph version or a dry-run flag. Require an explicit change request, explain visitor impact, recovery and cost, then obtain second explicit confirmation and one-time native approval per write.

- **Routes.** `edit_route_list` optionally by `route_ref`. `edit_route_create` takes a nonempty `name` and ordered `pano_indices` from `edit_observer_list` (at least two distinct visible points, no adjacent repeats). `edit_route_update` takes `route_ref` plus `name` or `panorama_visible` for either kind. Only `observer` routes support `model_visible` or a complete replacement `pano_indices` sequence. Preserve tagged endpoints and custom paths. `edit_route_reorder` may swap only same-kind slots.
- **Route defaults.** `edit_route_list` with `settings_only=true` → `edit_route_settings_update` for `auto_play` or first-point `animation` from `animations`.
- **Route readback.** Create and update use the route collection `revision` as `expected_revision`. It includes graph changes. Require `verified=true`, then reread `edit_route_list` and match the returned revision, `route_ref`, order, name and requested visibility or point sequence. Recheck reachability on the current graph. For a connection change follow [Points](spatial.md).
- For “Did that save?”, a timeout or a lost receipt, use only the matching reads. Compare against the last confirmed intent. Distinguish the observed state from proof of the earlier write. If uncertain, report the discrepancy and never resubmit automatically.

#### Order, settings and deletion

- For `edit_fast_tour_reorder` and `edit_route_reorder` show the proposed order and submit every current `refs` entry exactly once with the collection revision. Keep floors contiguous for 2–200 stops and swap only same-kind route slots.
- Use `settings_only=true` without an item reference for default settings. Pass that revision only to the corresponding settings update.
- For `edit_fast_tour_delete` or `edit_route_delete` preflight one `fast_tour_ref` or `route_ref` using the collection revision. Omit `plan_ref`. Check the target, impact, expiry and costs. After a second user confirmation and fresh one-time native approval, repeat the exact request with only the single-use plan added. Verify absence and unchanged peers. Never retry uncertain writes.
