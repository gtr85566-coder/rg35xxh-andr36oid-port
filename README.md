# AnberDroid 1.1 — Android 11 for Anbernic RG35XX H (Allwinner H700)

**🇬🇧 English | [🇷🇺 Русский](README.ru.md)**

Android 11 (LineageOS 18.1, AnberDroid 1.0 base) port for the **Anbernic RG35XX H** (Allwinner H700, `sun50iw9p1`, 640×480, 1 GB RAM).

**Build author:** gtr85566
**Build number:** `anberdroid-1.1-rg35xxh-by-gtr85566`

---

## What's new in 1.1

This is a cleanup release: all remaining traces of the previous port source devices (**r36s**, **RG34XX SP**) have been removed from the system.

- **Build identity is now fully `rg35xxh`** — `ro.build.flavor`, `ro.build.product`, `ro.lineage.device`, `ro.lineage.version`, `ro.modversion`, and `ro.product.*.device` / `ro.product.*.name` in the `system`, `system_ext` and `product` partitions. The old `lineage_r36s` strings are gone.
- **Build metadata cleaned** — `ro.build.user`, `ro.build.host` and the build incremental no longer reference the previous port's server.
- **Stale "GameConsole / RG34XX SP" branding removed** — product `build.prop`, key layout and key config comments, `ueventd.rc`, `init.sun50iw9p1.rc`, storage-report file names, and the retroarch/PPSSPP/gamepad/game-tips headers now say RG35XX H / H700.
- **R36S-only files removed** — the disabled `andr36oid-dtbhint.sh` script and its rc, plus unused `fstab.rk30board`, `fstab.emmc` and `fstab.emmcsd` leftovers.
- **Charge diagnostic** — the `rg34xx-charge-check` binary now reports "RG35XX H" and writes `RG35XXH-CHARGE-REPORT-v1.txt`.
- **Build number:** `anberdroid-1.1-rg35xxh-by-gtr85566`.

Everything else (640×480 display shim, first-boot `userdata` growth, partition layout) is unchanged from 1.0.

---

## Download

Get the files from [Releases](../../releases):

| File | Size | Purpose |
|---|---|---|
| [`RG35XXH_AnberDroid_1.1_by_gtr85566.img.gz`](../../releases/download/v1.1/RG35XXH_AnberDroid_1.1_by_gtr85566.img.gz) | ~974 MB | flashable image (compressed) |
| [`RG35XXH_AnberDroid_1.1_by_gtr85566.img.gz.sha256`](../../releases/download/v1.1/RG35XXH_AnberDroid_1.1_by_gtr85566.img.gz.sha256) | — | checksum |

SHA256 of the image: `458b079025fc8a15c9aba0d82d7a3f298a0a9a296e16894c44a67f13288d5c06`

Uncompressed image size: **12,240,027,648 bytes** (12.24 GB).

## Flashing

1. microSD card **16 GB or larger** (Class 10 / A1+).
2. Rufus (or balenaEtcher) → select the `.gz` → **DD mode** → write.
   * Rufus decompresses `.gz` by itself, no need to unpack manually.
   * If Rufus asks about the mode, pick **DD Image**, not ISO.
3. Insert the card into the RG35XX H and power it on.
4. **First boot takes 5–15 minutes.** The `userdata` partition is being expanded to the full card and apps are being compiled for the first time. Do not power off the device.

## What has been verified

- 640×480 display (shim over `librg34xx_display_adapter.so`: frame width 720 → 640).
- Device identity in the build.prop of the `rootfs` / `appfs` / `UDISK` partitions:
  - model `RG35XX H`, brand and manufacturer `Anbernic`;
  - `ro.soc.model=H700`, `ro.board.platform=apollo` (left unchanged — changing it breaks the vendor gralloc/EGL and results in a black screen).
- GPT and file systems (ext4 `rootfs`, `appfs`, `UDISK`, `userdata`) — `fsck` clean, GPT reports no problems.
- `userdata` is 8 GiB in the image (required by the vendor pre-boot layout validator) and is grown to the full card on first boot.

## Known specifics

- `adb` becomes available only after Android has fully booted.
- The UI may report the battery capacity as 3500 mAh (the real battery is 3300 mAh). This must be fixed in userspace/HAL, not in the bootloader DTB (modifying the DTB prevents the device from powering on).

## License / disclaimer

Unofficial community build. Flash at your own risk. Anbernic, AnberDroid and LineageOS are trademarks of their respective owners.
