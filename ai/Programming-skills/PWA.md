# PWA & Offline

> **Purpose:** Master section source for offline/PWA rules — canonical here in the library. Paste into a project's `AGENTS.md` (PWA & Offline section) if it ships a PWA, then adapt the placeholders; do not copy this file into projects. The `AGENTS.md` template inlines this section — keep the two in sync.
> Project-specific instantiations (e.g. a "default workout" flow, demo videos, thumbnails) belong in that project's `AGENTS.md` section, not here.

- Precaching: the app shell and critical assets are precached by the service worker; heavy media (videos, lazy chunks) is cache-first at runtime.
- Offline contract: the core flow must complete with the network off after the first visit. Verify this explicitly (DevTools offline / airplane mode) before calling a feature done.
- Keep the precache small: no unused assets; media is precached only if the core flow needs it offline.
- Manifest and icons stay in sync with the app's branding (name, colors, icons).
- Service-worker updates: ship an explicit update strategy (e.g. prompt-to-refresh or skip-waiting on deploy) so users don't run stale shells indefinitely.
- Placeholders: core offline flow = `{{CORE_OFFLINE_FLOW}}`; precached assets = `{{PRECACHE_ASSETS}}`.
