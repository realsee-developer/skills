### Image adjustments and task status

Explain scope, old and new values and recovery limits. Require second confirmation and one-time native approval for each write. Stop on unknown charges. Stop on a pending task (`default`, `processing` or `retrying`). Mosaic strength and fusion order save configuration without applying it or starting a paid task.

- `edit_mosaic_get` shows saved masks, application status, `apply_task` and any permitted portrait results. `edit_mosaic_strength_set` takes integer `gauss_radius` (1–40), strictly greater than the current positive radius for all existing masks. No weakening or drawing.
- `edit_filter_get` → `edit_filter_save` immediately submits the full edit pipeline for the whole VR. Explain the effect on the finished VR and possible cost. Stop for a draft, a save-only request, unknown cost or any possible charge. Only after verifying no charge and obtaining second explicit confirmation, send `style` from `presets`, integer `intensity` (1–100) and `submission_intent` = `submit_full_edit_no_charge` with one-time native host approval. A `submitted` status confirms submission only. Recheck settings and task status with `edit_filter_get` before reporting completion.
- `edit_fusion_get` lists `pano_indices`. Read again with one listed `pano_index` for its revision and `patch_refs`. `edit_fusion_reorder` takes the same index and all 2–5 `patch_refs` exactly once in new order. Check `unapplied` separately.
- Use `edit_image_replace_get` first. Only the latest failed six-face panorama job can reuse its original private ZIP. Never supply a path, URL or upload.
- Preview `edit_image_replace_retry` with `resource_code`, unique `request_id` and `failed_at` from `task.updated_at`. Explain package-wide overwrite, unknown point scope, no automatic rollback and possible fees.
- Obtain a second explicit user confirmation and one-time host approval. Repeat unchanged with `expected_revision` from `revision` and single-use `plan_ref` within five minutes. Submission is not completion. Recheck with `edit_image_replace_get`, never auto-retry.
- Read `edit_device_removal_get`. Preview `edit_device_removal_submit` with resource_code, request_id and action=execute (whole VR overwrite) or undo (one listed zero-based pano_index, ai_manual access, no custom history at that point).
- Check team costs separately (no quote). Explain target, overwrite or deletion before reprocessing, recovery limits and possible charges. Obtain explicit second user confirmation and one-time host approval.
- Repeat unchanged with expected_revision=revision and single-use plan_ref within 5 minutes. Submitted is asynchronous. Check `edit_device_removal_get` for task and point changes, never auto-retry.
- Call `edit_image_refine_get` with `resource_code` for the overview. Add a visible zero-based `pano_index` for only `point`, including `configured`, seven `adjust` values and `revision`. Only single global layers without masks or white-wall data are supported.
- For `edit_image_refine_point_save`, explain the public upload, target, overwrite, recovery and fees. Stop if cost is unknown. Obtain explicit second user confirmation and one-time host approval.
- Use the same space and point, all seven values from `point.adjust` with the requested changes, `point.revision` as `expected_revision` and a unique `request_id`. Saving does not apply changes. Re-read on uncertainty and never retry automatically.

#### Track an existing replacement package

- Use `edit_image_replace_package_get` with `resource_code` and `kind` (the exact six-face or panorama value from the returned schema). Pass back `task_ref` when polling to detect a newer package.
- `package_status` tracks processing only. Neither `latest_pipeline` nor `current_pano_indices` proves this package is live. Never auto-retry.
- New ZIP submission is unavailable in this integration. Never pass paths, URLs or storage tickets. Verify cost and impact, obtain explicit second user confirmation and require one-time host approval before any risky action.

#### Apply saved adjustments

- `edit_mosaic_apply` and `edit_fusion_apply` require nonempty pending saved lists. Review all masks for privacy and resolve any AI masks in Editor first.
- `edit_image_refine_apply` processes ALL saved single-layer whole-image settings. FD reports no pending flag, so obtain explicit consent to possible reapplication.
- Preview with `resource_code` and `request_id`. Verify team fees separately or stop. Explain all affected points, risks and costs, obtain a second user confirmation and one-time host approval, then reuse inputs with `plan_ref` and `expected_revision` from `revision` within five minutes.
- Submission is not completion. Check `edit_mosaic_get`, `edit_fusion_get` or `edit_image_refine_get` and inspect the result. Never auto-retry, including `unknown`.
