### Points, floor plans and model edits

- `edit_point_visibility_list` (`offset`, `limit`) includes recoverable hidden points. Use its list revision and zero-based `pano_index` for `edit_point_visibility_set` with boolean `visible`. Never send `display_number`, force a hide or hide the last visible point. Refresh context and observers after a visibility change.
- `edit_observer_connection_get` takes two distinct visible indices, `pano_index` and `other_index`. Check `connected` and `override`. For `edit_observer_connection_set` keep the same pair and add boolean `connected`. Both directions change. Disconnect only with a verified alternative path.
- `edit_floor_plan_get` → `edit_floor_plan_update` affects display only. Send `change.visible` alone. While visible, edit permitted booleans `room_name`, `room_area`, `rule_labels` or separately authorized `room_dimension` inside `change`. Outline indices cannot establish room geometry.
- `edit_model_pruning_list` requires `kind` (`clip`, `surface` or `contour`). Use that list revision for `edit_model_pruning_update` with the same `kind`, one `ref` and boolean `enabled`. This only toggles an existing draft entry.
- `edit_poincare_list` → `edit_poincare_rename` with its list revision, `ref` and nonempty plain `name` (up to 64 characters). Preserve point cloud geometry, processing settings and `unapplied` status. For both model and point cloud drafts, stop if `busy`. Neither write applies edits.

- Read `edit_floor_plan_get` for room_name, customized_name and name_index. `edit_floor_plan_update` changes display settings only.
- Use `edit_model_pruning_list` then `edit_model_pruning_update` with kind, ref and either enabled or contour_height (existing contour prism only, positive metres, max two decimals).
- Use `edit_poincare_list` then `edit_poincare_rename` with ref and name. To change a clip or beautify action, keep name unchanged and choose action from that item's actions. This resets it to draft.

#### Draw or apply a model draft

- Use `edit_model_pruning_list` for kind and revision. Before either write, explain the target, impact, recovery limits and possible charges, obtain second user confirmation and one-time host approval, and provide request_id and expected_revision.
- For single-floor VR, `edit_model_pruning_geometry` takes a fresh Five polygon selection_ref (3–32 ordered horizontal vertices), name to create or ref to redraw. Give height in metres for clip (inside) or contour (outside), omit it for surface (single auto-textured non-LOD patch).
- Use `edit_model_pruning_apply` without plan_ref to preview the first whole-model run for a sole enabled draft with kind and ref. Pause concurrent edits, review the preview and costs, then after confirmation and approval reuse identical arguments with its one-time plan_ref.
- Submission verifies only a new task. Check `edit_model_pruning_list` for status and inspect the model. Never automatically retry pending, failed or unknown writes.

#### Rename a room without losing floor plan assets

- To draft or translate names, read `edit_floor_plan_get` and group by floor_position. Preserve indices, detect collisions and compare existing aliases. Never infer room geometry or a physical floor number from this array. Return the proposed changes without saving.
- When asked to apply, preflight with `edit_floor_plan_room_list` using resource_code. If can_rename is false or revision is missing, show the draft and the returned blocked_reason, then stop. Do not open Five or switch write tools. Reconcile the exact room and old values before writing. Use its rooms[].ref and revision, not the display settings revision.
- Before `edit_floor_plan_room_rename`, explain the space, old/new alias, full-plan save, possible layout and visitor changes, stale image labels and unknown cost. Obtain second user confirmation and one-time host approval.
- Pass resource_code, room_ref, customized_name (1–80 plain characters), expected_revision and a fresh request_id. Avoid concurrent edits. Never retry an uncertain result automatically.
