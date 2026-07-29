---
"better-auth": patch
---

Guard the client listener cleanups (storage, visibilitychange, online/offline) against running after their environment is gone. The store unmount that triggers them is delayed (~1s after the last unsubscribe), so under test runners like Vitest the cleanup can fire after the jsdom `window`/`document` globals are removed — the unguarded access then throws `ReferenceError: window is not defined` in the bare Node realm, which Vitest reports as an unhandled error and fails otherwise-green test runs. The guards mirror the existing `typeof window === "undefined"` checks in each `setup()` and are unreachable in real browsers.
