### Visitor display, entrance and music

Use `change` for each update. Choose presets from the matching read.

- `edit_marker_style_get` → `edit_marker_style_update` for point `type`, `color` (`#RRGGBB`), `scale` (0.5–2 in 0.1 steps) or `reverse` (fill). Switching to `normal` or `solid` removes fill.
- `edit_back_music_get` → `edit_back_music_update` with preset `music_id` or 0 alone to turn music off. Set `auto_play` only with a selected track. Playback may be blocked by the visitor's browser.
- `edit_page_components_get` → `edit_page_components_update` with top-level `component` (`popup` or `float`). Send `enabled` alone inside `change`. If `switch_off_only`, only disable. Otherwise edit an enabled component's `style`, integer `delay_seconds` (0–300) or `action` (`default` or `introduce`) separately from its switch.
- `edit_entrance_set_get` → `edit_entrance_set_update`. In Panorama mode send `animation` alone (`Floorplan` or `Panorama` from `presets`), or change the cover separately. Send `cover_type` = `animation` alone only if `can_use_animation`. When switching to `cover_type` = `static`, ensure the cover has `mode` (`auto` or `click`) and both images in the resulting state. For replacements request one-based `image_page` on the read and use `image_page.images` refs as `mobile_ref` and `pc_ref`.

- Use `edit_back_music_get` with audio_page and `edit_back_music_update` with change.audio_ref alone to replace the single custom MP3. This immediately changes playback if active. Otherwise re-read and separately approve change.music_id from custom.id.
- Use `edit_entrance_set_get` with image_page and `edit_entrance_set_update` with change.cover_type=animation and either logo_ref or logo_style=default. Static covers require both mobile and PC images.
- Use `edit_page_components_get` with image_page and `edit_page_components_update` with component=popup or float and change.image_ref instead of style. Re-enable a custom component only with its matching image_ref. Never supply URLs.

#### Check model visibility and entrance together

For “Hide the 3D model and check how visitors enter”, read both settings before proposing a change. For a review or preview, stop after explaining the effect.

1. Request `edit_interface_get` with `{"resource_code":"SPACE_ID","fields":["show_3d_model"]}` and `edit_entrance_set_get` with `{"resource_code":"SPACE_ID"}`. Compare `fields.show_3d_model` with `show_3d_model`. Check `initial_mode`, `animation`, `presets` and `model_animation`. Check interface, initial mode and animation permissions separately, including all required update actions before the first write. Interface `capabilities` alone are insufficient. If required fields, permissions or revisions are missing or inconsistent, stop without writing.
2. Hidden requires both `initial_mode` and `animation` to be `Panorama`. A `Model` start or `Floorplan` animation conflicts. Offer to keep the model visible or switch to panorama entry before hiding. Wait for the user's choice. Preserve the inactive `model_animation`. Never change the initial camera view or cover to fix a conflict.
3. For a confirmed hide, skip unchanged steps. While visible, use `edit_entrance_set_update` with `{"change":{"initial_mode":"Panorama"}}` first if needed. In Panorama mode send `{"change":{"animation":"Panorama"}}` alone in a separate entrance update if offered in `presets`. Only after verifying both values use `edit_interface_update` with `{"change":{"show_3d_model":false}}`.
4. For the reverse change, show and verify the model first if hidden and the user agrees. Use `edit_entrance_set_update` for `initial_mode` = `Model`. Only in the resulting Model mode may `model_animation` be `Static` or `Dynamic`, optionally in the same change as the mode. Keep `animation` separate.
5. Examples show change fragments. Each write needs the same `resource_code`, a fresh `request_id` and the matching read's `revision` as `expected_revision`. Explain visitor impact, recovery and cost. Obtain second explicit confirmation and one-time native approval per risky write. Reread both settings after each save, including the last. Use fresh revisions. On a changed version, conflict or uncertain result, stop, report any verified partial changes and never replay.
