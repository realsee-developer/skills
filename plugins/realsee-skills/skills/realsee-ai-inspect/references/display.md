### Visitor display, entrance and music

Use `change` for each update. Choose presets from the matching read.

- `edit_marker_style_get` → `edit_marker_style_update` for point `type`, `color` (`#RRGGBB`), `scale` (0.5–2 in 0.1 steps) or `reverse` (fill). Switching to `normal` or `solid` removes fill.
- `edit_back_music_get` → `edit_back_music_update` with preset `music_id` or 0 alone to turn music off. Set `auto_play` only with a selected track. Playback may be blocked by the visitor's browser.
- `edit_page_components_get` → `edit_page_components_update` with top-level `component` (`popup` or `float`). Send `enabled` alone inside `change`. If `switch_off_only`, only disable. Otherwise edit an enabled component's `style`, integer `delay_seconds` (0–300) or `action` (`default` or `introduce`) separately from its switch.
- `edit_entrance_set_get` → `edit_entrance_set_update`. Send `animation` alone (`Floorplan` or `Panorama` from `presets`), or change the cover separately. Send `cover_type` = `animation` alone only if `can_use_animation`. When switching to `cover_type` = `static`, ensure the cover has `mode` (`auto` or `click`) and both images in the resulting state. For replacements request one-based `image_page` on the read and use `image_page.images` refs as `mobile_ref` and `pc_ref`.

- Use `edit_back_music_get` with audio_page and `edit_back_music_update` with change.audio_ref alone to replace the single custom MP3. This immediately changes playback if active. Otherwise re-read and separately approve change.music_id from custom.id.
- Use `edit_entrance_set_get` with image_page and `edit_entrance_set_update` with change.cover_type=animation and either logo_ref or logo_style=default. Static covers require both mobile and PC images.
- Use `edit_page_components_get` with image_page and `edit_page_components_update` with component=popup or float and change.image_ref instead of style. Re-enable a custom component only with its matching image_ref. Never supply URLs.
