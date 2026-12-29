# Vault Rules for AI Agents
- Treat `wiki/` as READ-ONLY ground truth unless specifically authorized to modify. Never overwrite files in `wiki/`.
- Write all new notes, drafts, and logs into your own folder: `agents/<your-name>/`.
- Use immutable filenames: `YYYY-MM-DD_<agent>_<topic>.md`.
- Include YAML frontmatter (`author`, `created`, `status: draft`) on every new note.
- Skip `archive/` unless explicitly asked for historical context.