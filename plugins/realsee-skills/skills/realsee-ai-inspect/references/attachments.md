### Extra attachments

Use `edit_extra_list` and `edit_extra_update` with the same explicit `category` (`picture`, `floorplan`, `file` or `more`). Check granted categories first. List with one-based `page`, optional `attachment_ref` for one item and optional `library_page` for authorized material candidates. Read all needed pages even if some are empty.

Use the collection revision. Send exactly one operation per update. Append via `add: {library_page, material_ref}`, reorder via `move: {attachment_ref, position}` (one-based), detach via `remove: {attachment_ref}` or replace via `replace: {attachment_ref, library_page, material_ref}`. Only for existing floor plans, use `fields` for authorized metadata. Never pass URLs. Removal and replacement affect visitors but preserve source assets. Require second confirmation before either operation and approval on each call.
