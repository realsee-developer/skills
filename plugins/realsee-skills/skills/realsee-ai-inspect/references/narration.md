### Narration and speech

Require the narration permission on this space. `edit_vreo_list` returns all entries, including drafts, the collection revision, `work_revision` and remaining capacity. Check `remaining` before adding to the 20 slots. Keep the narration code, caption reference and draft body revision separate.

#### Create, update and order

- `edit_vreo_get` takes `vreo_code` and returns the item revision. Use `include_script=true` only for a verifiable tool-authored draft. It reads timed subtitles, not speech transcription.
- Preview creation, update and reorder with `dry_run=true`. Require native approval for preview and execution separately. `edit_vreo_create` uses the list revision, a unique `title` (1–60 UTF-16 units) and exactly one of `draft` or `initialize_only=true` for an explicitly requested blank narration. Creation never publishes.
- `edit_vreo_update` requires `vreo_code` and the item revision. For renaming use only `change.title`. `change.replace_draft` replaces the timeline and audio. Require explicit confirmation of the full replacement, including any manual edits. Do not update or delete published entries. Check `status` and `verified`, then reread the item. Report `existing` separately from a new save.
- `edit_vreo_reorder` uses the list revision and the complete `vreo_code_list` in final order, including drafts and published entries. Confirm the visitor impact. Read back the exact order.
- `edit_vreo_delete` targets one unpublished `vreo_code` with the item revision. Preflight without `plan_ref`. Match `target_ref` to that code. Check summary, impact, costs and expiry. Obtain a second explicit user confirmation and fresh one-time native approval before resending the original arguments plus the single-use plan. Verify absence and unchanged peers. Never retry automatically.

#### Author a timeline and synthesize speech

- Use a verified client-produced draft with `work_revision`, a stable SHA-256 `plan_id` for the script, shots, model and voice, `duration_ms` (1,000–3,600,000) and up to 2,500 `keyframes`. Require unique UUIDs and non-overlapping ordered intervals per track inside the duration. Include `CameraMovement` in Panorama mode and `Prompter` subtitles. Each subtitle is at most 22 UTF-16 units and lasts at least 250 ms. For `BindTag` supply the applied collection `tag_revision` and verified image tag IDs. Never invent an ID, a camera or a file URL.
- `edit_tts_synthesize` is a standalone write. Use `resource_code`, `work_revision`, `request_id`, actual `model` and `voice`, and exactly one of `text` or `texts` (1–20 strings, each at most 100 UTF-16 units). No `expected_revision`. With separate approval, `dry_run=true` validates without generating clips. Real synthesis produces public audio and may incur charges. Stop if cost is unknown. Explain target, exposure, impact and cost. Obtain second explicit user confirmation and one-time native approval before synthesis. Never automatically repeat a failed or uncertain synthesis.
- Match clips in input order. Use the scoped `audio_ref` and exact measured `duration_ms` for each `BgMusic` frame. Never pass audio URLs. An `estimated=true` draft with no audio frames is for dry run only. Synthesis does not create, replace or publish a narration. Recheck timing and permissions before an independently approved save.

#### Edit and publish timed captions

- Use `edit_vreo_list` for vreo_ref, then `edit_vreo_draft_get` for captions and the body revision. Use this revision as expected_revision with a unique request_id.
- In `edit_vreo_draft_update`, supply 1–200 captions. INIT needs ordered non-overlapping start_ms/end_ms and text. STASH accepts only caption_ref and text. No links, voice or retiming.
- Before saving, explain target, impact and possible cost, obtain a second user confirmation and one-time host approval. Re-read after saving.
- For caption_only STASH, preview `edit_vreo_publish` without plan_ref. Show all captions, impact and possible cost. After separate user reconfirmation, repeat unchanged with plan_ref and one-time host approval within five minutes. Never auto-retry.
