# PWA & Offline

> **Purpose:** Offline/PWA rules — canonical source. Copy only into projects that ship a PWA, then adapt the placeholders.
> Project-specific instantiations (e.g. a "default workout" flow, demo videos, thumbnails) belong in that project's `AGENTS.md`, not here.

- Precaching: the app shell and critical assets are precached by the service worker; heavy media (videos, lazy chunks) is cache-first at runtime.
- Offline contract: the core flow must complete with the network off after the first visit. Verify this explicitly (DevTools offline / airplane mode) before calling a feature done.
- Keep the precache small: no unused assets; media is precached only if the core flow needs it offline.
- Manifest and icons stay in sync with the app's branding (name, colors, icons).
- Service-worker updates: ship an explicit update strategy (e.g. prompt-to-refresh or skip-waiting on deploy) so users don't run stale shells indefinitely.
- Placeholders: core offline flow = `{{CORE_OFFLINE_FLOW}}`; precached assets = `{{PRECACHE_ASSETS}}`.
