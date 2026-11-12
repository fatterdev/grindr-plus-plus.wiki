# News

Updates for **Grindr++** (not upstream Telegram / not the release list).

---

## 2026-11-12 — first Ver.5 release: v5.0.0-dev-f5c9702

Grindr++ starts its Ver.5 line after the fork from [R0rt1z2/GrindrPlus](https://github.com/R0rt1z2/GrindrPlus): same lineage (ElJaviLuki → R0rt1z2), rebuilt as a **version-agnostic** module with a rootless Manager.

- **Dual delivery** — **Morphe** (rootless clone via LSPatch) and **Alloy** (rooted Vector module, libxposed API 102).
- **Morphe A orchestrator** — export the installed host → clone → brand icon → static pass → LSPatch embed → session install; already-LSPatch-patched hosts are re-based on their embedded original APK.
- **Mapping packs v2** — bundled + remote, soft-fail hooks; an unknown host never aborts the module.
- **Install availability matrix** — installed host first, downloadable versions below, honest working / not-working states; updates without rebuilding the Manager.
- **Play/Aurora host download** — sequential stream + retry.
- **Settings ↔ runtime truthfulness** — skipped/partial hooks are reported, not silent no-ops.
- **Morphe B** bytecode scaffold landed (default off).
- **Branding** — Grindr++ phoenix/mask icon for the clone; **GrindMod** (mask + gear badge) for the Manager.

### Downloads

https://github.com/fatterdev/grindr-plus-plus/releases/tag/v5.0.0-dev-f5c9702

### Known limits

- **26.16.1 / 179451** — working rootless clone (login + Settings matrix verified).
- **26.23.0 / 194910** — installs; launch blocked by native PairIP (declared not working).
- Older packs (25.20.0 → 26.15.1): mapping present, untested.
- Very small data partitions can hit `INSTALL_FAILED_INSUFFICIENT_STORAGE` on update.

[[Home]] · Source: https://github.com/fatterdev/grindr-plus-plus
