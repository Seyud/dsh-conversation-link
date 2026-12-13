# Local changes vs upstream

Baseline: `dsh-conversation-link@0.4.3` (npm, published 2026-09-17, MIT, author `duanyunlun`).
The upstream GitHub repository is no longer publicly accessible; this repository continues the
project from an installed, patched copy so the fixes below are preserved and versioned.

## Carried from the local profile patch (`patches/dsh-conversation-link@0.4.3.patch`)

### peers.js
- `renameConversation()` — give a conversation a human-facing session-list title via `sessionController.rename`.
- `frameMessage()` — an `unattributed` task frame renders as `[task]` with no reply hint.
- `relayMessage()` — records `source.kind = 'plugin:dsh-conversation-link'` and `source.senderSessionId`.
- `relaySummary()` — tolerate a missing sender handle.
- `readEvents()` exported; `attachToOwningWorkspace()` also pins the spawned session.
- `spawnConversation()` returns `{ sessionId, modelInherit }` and copies the caller's model route
  (`inheritModelRoute` / `callerModelRoute` / `routeFromProjection` / `routeFromEvents` / `deploymentDefault`).

### tools.js
- `conversation_spawn` gains `title`, `replyable`, `allowDifferentWorkspace`; returns `title` and `modelInherit`.
- New `conversation_title` tool and `conversation_debug` tool.
- `deriveTitle()` / `samePath()` helpers.

## Additional fix in this repo (2026-12-14)
- `client.js`: `openSender()` now navigates with `ctx.uiWorkspace.openSession(sessionId)`
  (the previous `ctx.sessions.open()` no longer exists in DSH 0.3.0-rc.1), and the client
  half injects `uiWorkspace`. Card rendering and title-follow were already compatible.

## Notes
- The upstream npm tarball does not ship a `test/` directory, so the `test/*.test.mjs` script in
  `package.json` has no tests in this repository. Add tests before relying on `npm test`.
