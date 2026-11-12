# News

Updates for **Grindr++** (not upstream Telegram / not the release list).

---

## 2026-11-12 — v5.0.0-dev-f5c9702

First Ver.5 publication from the current line.

- **Install availability matrix** — the Install screen lists the installed host first, then downloadable versions with honest working / not-working states. The matrix updates from the repository without rebuilding the Manager.
- **Rootless install hardening** — clone archives preserve entry compression (`resources.arsc` must stay stored and aligned), `extractNativeLibs` is patched for Play APKs, already-LSPatch-patched hosts are re-based on their embedded original APK, and intermediate files are freed before the system installer stages the APKs.
- **Play/Aurora download** — host versions download through Play with a sequential stream and a retry. 194910 (26.23.0) downloads, patches and installs; its launch remains blocked by native PairIP, as the matrix declares.
- **GrindMod icon** — cream plate, gear badge with an outlined hole, aligned with the Grindr++ brand.
- **Docs** — `install-availability.md`, `e2e-wave5-install-availability.md`, and `-l 1` alignment across the docs.

### Downloads

https://github.com/fatterdev/grindr-plus-plus/releases/tag/v5.0.0-dev-f5c9702

### Known limits

- 26.16.1 / 179451: working rootless clone.
- 26.23.0 / 194910: installs, launch blocked by PairIP.
- The update path needs free space for the system installer staging; very small data partitions can fail with `INSTALL_FAILED_INSUFFICIENT_STORAGE`.

[[Home]] · Source: https://github.com/fatterdev/grindr-plus-plus
