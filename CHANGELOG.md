# Changelog

## 0.5.0 — 2026-12-14
Published on npm as `@seyud/dsh-conversation-link`.
Maintained fork based on upstream `dsh-conversation-link@0.4.3` (2026-09-17; the upstream repo is no longer public).

- Keep working on DSH 0.3.0-rc.1: the client sender-click uses `ctx.uiWorkspace.openSession` (the old `ctx.sessions.open` was removed).
- Carried local enhancements from the profile patch: `conversation_title`, `conversation_debug`, spawn `title`/`replyable`/`allowDifferentWorkspace` + model-route inheritance, workspace pin, `source.kind = plugin:dsh-conversation-link`.
- New plugin icon (`icon.svg`), locale metadata (`locale/en.json`, `locale/zh.json`) and a detail feature image (`docs/DETAIL.md`, `docs/preview.svg`).
- Docs: provenance/attribution (`NOTICE.md`), the agent full-hand-off scenario, and npm-vs-fork install notes.
