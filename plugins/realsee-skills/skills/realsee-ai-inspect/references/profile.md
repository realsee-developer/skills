### Company, contacts and people

Limit personal data to what the user needs. Use the matching get revision. These changes affect this work only. Explain visitor exposure and recovery before confirmation.

- `edit_company_get` → `edit_company_update` with `change` containing `company_name`, `description`, `link` or `link_open_type`. Respect `link_hidden`. Only `link` accepts a public HTTP(S) company page without credentials, port, query or fragment. Use `interior` for HTTPS inside VR or `exterior` for a new page (required for HTTP). Clear with an empty link and omit the open type.
- For avatars and channel QR images, use `edit_profile_image_list` (JPEG/PNG). For featured works, use `edit_contact_work_list` (may include inactive works). Both require `page` starting at 1. Keep each choice as `{page, ref}` from its own list. A filtered page can be empty before `total_pages`.
- `edit_contact_get` returns `editable_fields` and `contacts`. Request `include_cities` for `city_codes`. Use `edit_contact_update` with `contact_ref` and `change`. Save requires `name`, `introduction`, `avatar` and, when enabled, featured `title` in the resulting record. To add a secondary contact (maximum two), pass `append` as `contact_ref` and supply those fields. Only secondary contacts can change `position` (1 or 2).
  - Set `occupation` or `city` (returned code or empty string). Send only changed `channels`, each with a distinct returned `type` and `info`, `qr` choice or `clear_qr`. Never set and clear the same image together.
  - Replace `phone_numbers` with the full string array or `selected_works` with the full ordered array of up to 200 distinct work choices. Check `selected_refs` to preserve existing choices. An empty array clears that list.
- `edit_personal_info_get` → `edit_personal_info_update` with `person_ref` and `change`. Use `append` as `person_ref` with `name` to add a card (10 people maximum). Fields are `name`, `identity`, `gender` (`未知`, `男`, `女`), integer `age` (0–100), `avatar`, one-based `position` and `detail` (replace with up to ten ordered `{title, content}` entries). Use `clear_age` or `clear_avatar` instead of the corresponding value to clear it.

- For `edit_contact_update` or `edit_personal_info_update`, pass the current `contact_ref` or `person_ref` and only `change.action=remove` to remove one affiliated contact or one non-first card. Never reorder to bypass protection.
- Preview `edit_company_get` with `include_templates=true`. For `edit_company_update`, use the returned `template_ref` with `change={}` to replace all four fields, including blanks. Templates remain unchanged.
- `edit_profile_image_list` filters mixed pages for public JPEG and PNG files on the Realsee Global CDN up to 10 MiB. Use the returned page and ref only.
