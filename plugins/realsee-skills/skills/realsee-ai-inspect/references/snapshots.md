### Snapshots

Use `edit_snapshot_list` with optional `offset` and `limit`. Read `status` as 0 awaiting submission, 1 complete, 2 processing or 3 failed.

- `edit_snapshot_create` submits one ordinary snapshot using the **list revision**, `aspect_ratio` (`4:3`, `1:1`, `16:9`, `3:2`, `3:4` or `9:16`) and exactly one of `view` or a `snapshot` purpose `selection_ref`. Ask for a missing ratio in chat. Explain generation, storage and possible cost and obtain second confirmation before approval.
  - For a missing camera, use `edit_selection_open` with `{"resource_code":"SPACE_ID","purpose":"snapshot"}`. Follow the selection checks below.
  - Example `edit_snapshot_create` after approval for 16:9 with `{"resource_code":"SPACE_ID","aspect_ratio":"16:9","selection_ref":"SELECTION_REF","expected_revision":"LIST_REVISION","request_id":"NEW_REQUEST_ID"}`.
- `submitted` true only confirms task creation. Match `snapshot.snapshot_ref` on list readback. Report completion only at status 1. Never resubmit to check progress.
- `edit_snapshot_rename` takes `snapshot_ref` and a trimmed, valid file `name` (1–100 characters) only at status 1. Use the **item revision** for rename and deletion. Only status 1 or 3 permits deletion. Follow the single deletion workflow below. Related media stays in the library.

- For ordinary photos (default type 1), supply `aspect_ratio` and either a full `view` or a snapshot `selection_ref`. For standard panoramas (type 3, 12000 px wide), supply only a visible `pano_index` or snapshot `selection_ref` as the target. Requires panorama permission. No UHD or RAW.
