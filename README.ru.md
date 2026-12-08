# AnberDroid 1.1 — Android 11 для Anbernic RG35XX H (Allwinner H700)

**🇷🇺 Русский | [🇬🇧 English](README.md)**

Порт Android 11 (LineageOS 18.1, база AnberDroid 1.0) на **Anbernic RG35XX H** (Allwinner H700, `sun50iw9p1`, 640×480, 1 ГБ RAM).

**Автор сборки:** gtr85566
**Build number:** `anberdroid-1.1-rg35xxh-by-gtr85566`

---

## Что нового в 1.1

Релиз-уборка: из системы убраны оставшиеся следы устройств-источников порта (**r36s**, **RG34XX SP**).

- Идентичность сборки полностью переведена на `rg35xxh`: `ro.build.flavor`, `ro.build.product`, `ro.lineage.device`, `ro.lineage.version`, `ro.modversion`, а также `ro.product.*.device` / `ro.product.*.name` в разделах `system`, `system_ext` и `product`.
- Почищены метаданные сборки (`ro.build.user`, `ro.build.host`, incremental).
- Убраны упоминания «GameConsole / RG34XX SP» из `build.prop`, keylayout/key cfg, `ueventd.rc`, `init.sun50iw9p1.rc`, имён файлов отчётов, заголовков конфигов PPSSPP/RetroArch/gamepad/game-tips.
- Удалены R36S-специфичные файлы: отключённый `andr36oid-dtbhint.sh` с его rc и неиспользуемые `fstab.rk30board` / `fstab.emmc` / `fstab.emmcsd`.
- Диагностика заряда теперь пишет «RG35XX H» и файл `RG35XXH-CHARGE-REPORT-v1.txt`.
- Build number: `anberdroid-1.1-rg35xxh-by-gtr85566`.

Всё остальное (шим экрана 640×480, расширение `userdata` при первом запуске, разметка) не изменилось относительно 1.0.

---

## Скачать

Возьмите файл из [Releases](../../releases):

| Файл | Размер | Назначение |
|---|---|---|
| [`RG35XXH_AnberDroid_1.1_by_gtr85566.img.gz`](../../releases/download/v1.1/RG35XXH_AnberDroid_1.1_by_gtr85566.img.gz) | ~974 МБ | образ для прошивки (сжатый) |
| [`RG35XXH_AnberDroid_1.1_by_gtr85566.img.gz.sha256`](../../releases/download/v1.1/RG35XXH_AnberDroid_1.1_by_gtr85566.img.gz.sha256) | — | контрольная сумма |

SHA256 образа: `458b079025fc8a15c9aba0d82d7a3f298a0a9a296e16894c44a67f13288d5c06`

Распакованный образ: **12 240 027 648 байт** (12,24 ГБ).

## Прошивка

1. Карта microSD **16 ГБ и больше** (Class 10 / A1+).
2. Rufus (или balenaEtcher) → выберите `.gz` → **режим DD** → записать.
   * Rufus сам распаковывает `.gz`, распаковывать вручную не нужно.
   * Если Rufus спрашивает про режим — выбирайте **DD Image**, не ISO.
3. Вставьте карту в RG35XX H, включите.
4. **Первый запуск — 5–15 минут.** Идёт расширение раздела `userdata` на всю карту и первичная компиляция приложений. Не выключайте консоль.

## Что проверено

- Экран 640×480 (шим над `librg34xx_display_adapter.so`: frame 720 → 640).
- Идентичность в build.prop разделов `rootfs` / `appfs` / `UDISK`:
  - модель `RG35XX H`, бренд и производитель `Anbernic`;
  - `ro.soc.model=H700`, `ro.board.platform=apollo` (не меняется — иначе ломается вендорный gralloc/EGL).
- GPT и файловые системы (ext4 `rootfs`, `appfs`, `UDISK`, `userdata`) — `fsck` чистые, GPT без ошибок.
- `userdata` = 8 ГиБ в образе (требование вендорного pre-boot валидатора раскладки), при первой загрузке растягивается на всю карту.

## Известные особенности

- `adb` доступен только после полной загрузки Android.
- Ёмкость батареи в интерфейсе может отображаться как 3500 мАч (реальная — 3300 мАч); правится в userspace/HAL, не в DTB загрузчика (правка DTB ломает включение).

## Лицензия / дисклеймер

Неофициальная сборка сообщества. Прошивка на свой риск. Anbernic, AnberDroid, LineageOS — товарные знаки соответствующих владельцев.
