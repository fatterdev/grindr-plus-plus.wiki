# Grindr++ — take them all

**Grindr++** is the product; **GrindMod** is the Manager app (`dev.fatter.gpp.morphe` rootless, `dev.fatter.gpp.alloy` rooted).

| | |
| --- | --- |
| Source | https://github.com/fatterdev/grindr-plus-plus |
| Releases / APKs | https://github.com/fatterdev/grindr-plus-plus/releases |
| Docs | https://github.com/fatterdev/grindr-plus-plus/tree/master/docs |
| Issues | https://github.com/fatterdev/grindr-plus-plus/issues |
| CI | https://github.com/fatterdev/grindr-plus-plus/actions |
| News | [[News]] |

## Install

### Rootless (Morphe — recommended)

1. Install **stock Grindr** from the Play Store.
2. Install the **Morphe** release APK (`gpp_v5.0.0-dev-<sha>-morphe-release.apk`).
3. Open GrindMod → **Install** → **Create Grindr++** (clone `com.grindrapp.android.plus`). The list shows the installed host first, then downloadable versions, with honest working / not-working states.
4. Open **Grindr++** for the modded app; stock **Grindr** stays for Play updates.

### Rooted (Alloy + Vector)

1. Install the **Alloy** release APK (`gpp_v5.0.0-dev-<sha>-alloy-release.apk`).
2. Enable the module in [Vector](https://github.com/JingMatrix/Vector) with Grindr in scope, or use GrindMod Settings → **Modding active**.
3. No clone on Alloy — stock Grindr + hooks.

## Compatibility

Mapping packs per Grindr `versionCode` (remote + bundled). The install availability matrix lists which hosts are downloadable and whether the patched clone works:

- **26.16.1 / 179451** — working rootless clone target.
- **26.23.0 / 194910** — downloads and installs; launch is blocked by native PairIP (declared not working).

Not affiliated with Grindr LLC. Use at your own risk.
