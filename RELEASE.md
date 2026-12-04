## English

KoboldCpp 1.126 for Haswell AVX2 and Polaris Vulkan, built with O3 and LTO. Native SHA-256 `NATIVE_SHA256`, upstream `SOURCE_COMMIT`. The build includes 47 upstream commits and 75 verified patches.

The update includes short-row Vulkan reductions and IQ lookup tables in storage buffers. The RPC backport keys allocation sizes by the full tensor layout. Validation covered compilation, cold startup, the visible window and read-only APIs.

## Русский

KoboldCpp 1.126 от 4 декабря для Haswell AVX2 и Polaris Vulkan с O3 и LTO. Вошли 47 коммитов upstream и 75 проверенных патчей. Добавлены Vulkan-редукции для коротких строк и исправление кэша размеров RPC. Проверены компиляция, холодный запуск, окно и GET API.

[Upstream review / Обзор](results/mainstream-2026-12-04.md) · [Startup / Запуск](results/startup-b3facf23.json) · [Patch series / Патчи](performance/patches/series/README.md) · [Licenses / Лицензии](performance/NOTICE.md)
