## English

KoboldCpp 1.126 for Haswell AVX2 and Polaris Vulkan, built with O3 and LTO. Native SHA-256 `NATIVE_SHA256`, upstream `SOURCE_COMMIT`. This build includes 101 upstream commits and 74 verified local patches.

The bundled backends gain Vulkan convolution and scalar GQA split-K changes, and the Stable Diffusion engine uses its new options-and-results API. The local Wan video ports use that API. The retired SenseNova architecture port was removed after the graph API changed. The generic DFlash optimizations remain. Validation covered compilation, the cold startup and visible window, and read-only APIs.

## Русский

Сборка KoboldCpp 1.126 от 2 декабря для Haswell AVX2 и Polaris Vulkan с O3 и LTO. Вошли 101 коммит upstream и 74 проверенных локальных патчей. Обновлены Vulkan-свёртки, скалярный GQA split-K и движок Stable Diffusion. Видеоэкспорт Wan перенесён на новый API. Проверены компиляция, холодный запуск, окно и GET API.

[Upstream review / Обзор](results/mainstream-2026-12-02.md) · [Startup / Запуск](results/startup-2aa4c5e2.json) · [Patch series / Патчи](performance/patches/series/README.md) · [Licenses / Лицензии](performance/NOTICE.md)
