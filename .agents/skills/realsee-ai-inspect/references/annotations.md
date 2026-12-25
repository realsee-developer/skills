### Area, object and video annotations

Page with offset and limit. Verify the selected item and unchanged geometry after each write.

- Use `edit_area_list` or `edit_object_list` for ref and expected_revision. `edit_area_rename` and `edit_object_rename` accept name, color (#RRGGBB) or opacity (0–0.8 in 0.1 steps). Only eligible areas accept introduction. Keep geometry unchanged.
- `edit_pano_video_guide_update` accepts text or a style_type from `edit_pano_video_list` style_types. Only successful videos with editing enabled are eligible. Never submit media URLs.
- For `edit_area_delete`, `edit_object_delete` or `edit_pano_video_delete` preflight one ref without plan_ref. Explain loss and unknown fees, obtain a second user confirmation via the Agent, then replay identical arguments plus plan_ref with one-time host approval. Never retry unverified writes.

#### Choose the smallest area edit

- Resolve existing prisms by reference and distinguishing details. For a name, color or opacity change use `edit_area_rename`; for height alone omit selection_ref from `edit_area_shape_update`. Do not redraw or recreate an area to edit its attributes.
- A floor plan room name does not establish a 3D boundary. For a new footprint check the allowed action, floor, and list revision before asking for geometry. Reuse only an unused matching selection. Ask for a new polygon only if needed. Never invent coordinates, floor mappings or heights.

#### Create or redraw a room area

- For ordinary room prisms, use `edit_area_create` with name, `edit_floor_list` floor_ref, height (0.1–100 m in 0.1 m steps), and the list revision from `edit_area_list`.
- Use `edit_area_shape_update` with ref and item revision to replace the footprint on its original floor, set height, or both. Creation and redraw require a fresh Five polygon selection_ref (3–32 ordered hits, no repeated endpoint or crossings).
- Before either write explain the target, geometry and viewpoint changes and possible costs, obtain second user confirmation and one-time host approval, then supply request_id and expected_revision. Re-read after an uncertain result.
