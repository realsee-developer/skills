### Replace or discard a generated model

Read `edit_model_replacement_get` for `filename`, `state` and `revision`. Only state 2 (generated, awaiting application) allows either action. Require the chosen action in live capabilities. Never upload or pass a file address.

- `edit_model_replacement_apply` clears clipping history before asynchronously overwriting the live model. Clipping can be lost even on failure. Tags and tours need re-editing.
- `edit_model_replacement_cancel` discards this upload and its processed results. It cannot stop a running task.

Preflight the chosen tool with separate host approval using only `resource_code`, `expected_revision` from the get and `request_id`. Omit `plan_ref`. Require `status` = `preview`, `verified` false and a single-use `plan_ref` (five minutes). Show `summary` and `impact`, including no automatic recovery and no paid request. Obtain second explicit confirmation in chat and fresh native approval for the same tool and unchanged arguments plus only `plan_ref`. Stop on expiry, refusal or mismatch.

Check `verified` true and matching readback for `applied` (state 5) or `cancelled` (7). Report `failed` separately. For `pending` or `unknown`, only reread `edit_model_replacement_get`. Never repeat the write.
