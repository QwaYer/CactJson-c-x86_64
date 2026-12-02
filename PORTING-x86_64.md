# План работ: CactJson-c x86_64 (порт json-c — зависимость sway)

Форк upstream **json-c 0.18** (нужен sway). Upstream собирается только CMake;
CactOS-порт делает **свою сборку** этих же исходников (как libdrm/zlib), против
CactLibc.

## Решения

1. **Своя сборка (meson)**, а не CMake-кросс: исходники простые (14 .c), нужен
   полный контроль над `link.ld`/soname/базой.
2. **`config.h` и `json_config.h` пинуются вручную** (upstream их генерирует
   CMake-пробами): определены только присутствующие на CactOS фичи
   (`STDC_HEADERS`, `SIZEOF_*`, `HAVE_STRNCASECMP`, `HAVE___THREAD`+
   `SPEC___THREAD`, `HAVE_DEV_RANDOM`; отсутствующие — не определены, т.к. в
   коде есть и `#ifdef HAVE_*`, и `#if !HAVE_*`).
3. **`json.h` генерируется** из `json.h.cmakein` (два плейсхолдера — включения
   `json_patch.h`/`json_pointer.h`).
4. **База `0x37000000`**, soname `libjson-c.so`; версионный скрипт не используется.

## Что сделано

- **Сборка:** `build-meson/libjson-c.so` — ELF64/DYN, `SONAME=libjson-c.so`,
  база `0x37000000`.
- **Стейдж:** `LocalRepo/lib/libjson-c.so` + `include/json-c/*.h` (+ `json.h`,
  `json_config.h`).
- **Пакет:** `repo/json-c-0.18.cpkg` (17 файлов).
- **Smoke:** TU с `#include <json-c/json.h>` компилируется на застейженных
  заголовках.

## Дальше

`pcre2` (тоже нужен sway), затем glib-стек (glib → freetype/fontconfig/fribidi/
harfbuzz → cairo → pango → gdk-pixbuf), потом сам `sway`.
