# AnberDroid 1.0 — Android 11 для Anbernic RG35XX H (Allwinner H700)

**🇷🇺 Русский | [🇬🇧 English](README.md)**

Порт Android 11 (LineageOS 18.1, AnberDroid 1.0) на **Anbernic RG35XX H** (Allwinner H700, `sun50iw9p1`, 640×480, 1 ГБ RAM).

**Автор сборки:** gtr85566
**Build number:** `anberdroid-1.0-rg35xxh-by-gtr85566`

---

## Скачать

Возьмите файл из [Releases](../../releases):

| Файл | Размер | Назначение |
|---|---|---|
| [`RG35XXH_AnberDroid_1.0_by_gtr85566.img.gz`](../../releases/download/v1.0/RG35XXH_AnberDroid_1.0_by_gtr85566.img.gz) | ~974 МБ | образ для прошивки (сжатый) |
| [`RG35XXH_AnberDroid_1.0_by_gtr85566.img.gz.sha256`](../../releases/download/v1.0/RG35XXH_AnberDroid_1.0_by_gtr85566.img.gz.sha256) | — | контрольная сумма |

SHA256 образа: `b5e793487214a2821fdc02e73e7f720f44d2c43f0a66e6e31f9834995fa74c7f`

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
