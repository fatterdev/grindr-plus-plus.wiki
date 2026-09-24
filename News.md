# News — terenzif/GrindrPlus

Updates for this fork (not upstream Telegram / not the Home release list).

---

## 2026-09-24 — Fork status & work in progress

**terenzif/GrindrPlus** is a personal/lab fork of the archived upstream. Goal: keep GrindrPlus usable on current Grindr builds without tying every feature release to a Grindr bump.

### Done recently

- **Remote mapping packs** — JSON per `versionCode` from GitHub (`mapping-packs/`), with device cache + bundled assets fallback (soft-fail).
- **CI for the fork** — Verify + signed Build & Release with fork keystore; no upstream Telegram secrets required.
- **News / branding** — In-app News points here (wiki). Manager About credits this fork.
- **LSPatch tab** — Play download via `gplayapi` (best-effort). Cloudflare often **403**s the public Aurora dispenser → use **Custom Files** (local Grindr APK + module from Releases).

### In progress (pre-5.0)

- **Crash / stability** — soft-fail host `DatabaseHelper`, Room schema export, cut continuous crashes.
- **Bulletproof persistence** — dual-process Room ownership, atomic config, fewer host-DB writes.
- **Manager UX** — News ≠ Home; Info dialog layout; LSPatch reliable install path.
- **Deeper 26.16.1 pack** — more method keys / soft-skips as needed.

### Current tip

Grindr **26.16.1** / `179451`. APKs: [Releases](https://github.com/terenzif/GrindrPlus/releases).

### Links

- [[Home]] — target & quick links  
- Source: https://github.com/terenzif/GrindrPlus  
- Upstream (archived): https://github.com/R0rt1z2/GrindrPlus  
