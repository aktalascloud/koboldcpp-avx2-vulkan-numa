## English

KoboldCpp 1.127 for Haswell AVX2 and Polaris Vulkan, built with O3 and LTO. Native SHA-256 `NATIVE_SHA256`, upstream `SOURCE_COMMIT`. This build includes 183 upstream commits and 73 verified local patches.

Stable Diffusion now uses DGL. The local Wan encoder, Tiny/Super decoder and raw latent export follow the DGL video workflow. Vulkan includes upstream Q4_0 KV and split-K changes and retains the Polaris Flash Attention shared-memory gate. Windows links use a GCC response file for the expanded DGL object list. Validation covered compilation, cold startup, visible window and read-only APIs.

## Русский

KoboldCpp 1.127 для Haswell AVX2 и Polaris Vulkan с O3 и LTO. Вошли 183 коммита upstream и 73 проверенных патча. Движок Stable Diffusion переведён на DGL. Адаптированы раздельное декодирование и экспорт латентов Wan. Проверены компиляция, холодный запуск, окно и GET API.

[Upstream review / Обзор](results/mainstream-2026-12-11.md) · [Startup / Запуск](results/startup-7e3eadf0.json) · [Patch series / Патчи](performance/patches/series/README.md) · [Licenses / Лицензии](performance/NOTICE.md)
