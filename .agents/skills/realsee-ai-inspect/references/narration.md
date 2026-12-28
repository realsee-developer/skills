### Narration and speech

Require the narration permission on this space. `edit_vreo_list` returns all entries, including drafts, the collection revision, `work_revision` and remaining capacity. Check `remaining` before adding to the 20 slots. Keep the narration code, caption reference and draft body revision separate.

#### Review a VReo draft without changing it

For “What is missing before publication?”, use only discovered reads. Do not request a publish plan, synthesize speech, change the draft or incur charges.

1. Resolve one `vreo_code` in this space. Read `edit_vreo_get` for `item.vreo_ref`, title, state, publication flag and item revision. First publication requires `state=STASH` and `published=false`. Report an empty `INIT` or already published item and stop.
2. With that reference call `edit_vreo_draft_get` for the body revision, state and complete `captions`. Check text and ordered time spans. A Maker draft with `caption_only=true` supports the caption-only path. Report the caption span separately from any unknown playback duration. Never infer eligibility from subtitles alone.
3. For a standard player draft require validated `tracks`. Report `duration_ms`, `camera_frames`, `audio_frames`, `tag_frames` and caption count. For shot and voice timing, if offered, use `edit_vreo_get` with `include_timeline=true` on the same item revision. Compare `timeline.duration_ms` and redacted `keyframes` with the saved tracks and captions. List camera moves, subtitle timing and existing audio intervals. Flag gaps against the requested narration. Silence may be intentional. Timing cannot establish speech accuracy or playback quality. Never upload the redacted timeline or use its `source_revision` as a body revision.
4. Report findings, missing evidence and blockers separately. Stop on conflicting reads, missing permissions, unverified draft integrity, hidden points, invalid flight paths, unmatched applied tags, third-party audio, hidden extensions or unsupported tracks. A readable Maker original without either supported format cannot be published here. If a required check is unavailable, leave it unknown. Never recreate media to pass a check.

#### Create, update and order

- `edit_vreo_get` takes `vreo_code` and returns the item revision. Use `include_script=true` only for a verifiable tool-authored draft. It reads timed subtitles, not speech transcription.
- Preview creation, update and reorder with `dry_run=true`. Require native approval for preview and execution separately. `edit_vreo_create` uses the list revision, a unique `title` (1–60 UTF-16 units) and exactly one of `draft`, `derive_from` (only if offered for a separately requested same-space copy with supported display layers) or `initialize_only=true` for an explicitly requested blank narration. Creation never publishes.
- `edit_vreo_update` requires `vreo_code` and the item revision. For renaming use only `change.title`. `change.replace_draft` replaces the timeline and audio. Require explicit confirmation of the full replacement, including any manual edits. Do not update or delete published entries. Check `status` and `verified`, then reread the item. Report `existing` separately from a new save.
- `edit_vreo_reorder` uses the list revision and the complete `vreo_code_list` in final order, including drafts and published entries. Confirm the visitor impact. Read back the exact order.
- `edit_vreo_delete` targets one unpublished `vreo_code` with the item revision. Preflight without `plan_ref`. Match `target_ref` to that code. Check summary, impact, costs and expiry. Obtain a second explicit user confirmation and fresh one-time native approval before resending the original arguments plus the single-use plan. Verify absence and unchanged peers. Never retry automatically.

#### Author a timeline and synthesize speech

- Use a verified client-produced draft with `work_revision`, a stable SHA-256 `plan_id` for the script, shots, model and voice, `duration_ms` (1,000–3,600,000) and up to 2,500 `keyframes`. Require unique UUIDs and non-overlapping ordered intervals per track inside the duration. Include `CameraMovement` in Panorama mode and `Prompter` subtitles. Each subtitle is at most 22 UTF-16 units and lasts at least 250 ms. For `BindTag` supply the applied collection `tag_revision` and verified image tag IDs. Never invent an ID, a camera or a file URL.
- `edit_tts_synthesize` is a standalone write. Use `resource_code`, `work_revision`, `request_id`, actual `model` and `voice`, and exactly one of `text` or `texts` (1–20 strings, each at most 100 UTF-16 units). No `expected_revision`. With separate approval, `dry_run=true` validates without generating clips. Real synthesis produces public audio and may incur charges. Stop if cost is unknown. Explain target, exposure, impact and cost. Obtain second explicit user confirmation and one-time native approval before synthesis. Never automatically repeat a failed or uncertain synthesis.
- Match clips in input order. Use the scoped `audio_ref` and exact measured `duration_ms` for each `BgMusic` frame. Never pass audio URLs. An `estimated=true` draft with no audio frames is for dry run only. Synthesis does not create, replace or publish a narration. Recheck timing and permissions before an independently approved save.

#### Edit timed captions

- Use `edit_vreo_list` for vreo_ref, then `edit_vreo_draft_get` for captions and the body revision. Use this revision as expected_revision with a unique request_id.
- In `edit_vreo_draft_update`, supply 1–200 captions. INIT needs ordered non-overlapping start_ms/end_ms and text. Editable Maker STASH accepts only caption_ref and text. No links, voice or retiming. Never use this tool to patch a player draft.
- Before saving, explain target, impact and possible cost, obtain a second user confirmation and one-time host approval. Re-read after saving.

#### First publication on explicit request

1. Repeat the read-only review. Stop if required evidence is missing. Check the live action, team, draft ownership, subtitle and submission permissions. For either supported STASH format, preview `edit_vreo_publish` without `plan_ref` under separate native approval. The preview requires user reconfirmation before execution. Send only `resource_code`, `vreo_ref`, the draft body's `revision` as `expected_revision` and a fresh `request_id`. Never send media, new frames or a speech request.
2. Require `status=preview`, matching target, item and body revisions, unchanged captions, a single-use plan and future `expires_at` (Unix seconds, at most five minutes). Show the space and title, all captions, track details, `summary`, `impact` and `cost`. Visitors will see the saved content. It also becomes the current draft. The tool cannot retract it or change VR access. Reusing audio does not establish a free publication. Verify team charges separately and stop if unknown.
3. Only after second explicit confirmation and fresh one-time native approval, repeat exactly the same arguments plus `plan_ref`. Stop on expiration or any change in scope, permissions, terms or content. Never replace or republish an existing publication.
4. Require `status=published`, `verified=true`, matching `vreo_ref` and receipt. Reread `edit_vreo_get` with the original `vreo_code` and match `PUBLISH` and its item `revision` to the receipt's `item_revision`. On uncertainty, reconcile by reads only. Never retry publication, even if a separately requested preview link fails.
