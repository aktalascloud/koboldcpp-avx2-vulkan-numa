## English

KoboldCpp 1.126.2 for Haswell AVX2 and Polaris Vulkan, built with O3 and LTO. Native SHA-256 `NATIVE_SHA256`, upstream `SOURCE_COMMIT`. The build includes 87 upstream commits and 73 verified patches.

The update includes Vulkan K-quant weight unpacking reuse, SSM scan and FlashAttention KV row support. Upstream supersedes the local RPC allocation cache and split-buffer view patches. Validation covered compilation, cold startup, the visible window and read-only APIs.

## Русский

KoboldCpp 1.126.2 для Haswell AVX2 и Polaris Vulkan с O3 и LTO. Вошли 87 коммитов upstream и 73 проверенных патча. Обновлены Vulkan K-quant, SSM_SCAN и FlashAttention. Правки RPC и представлений разделённых буферов вошли в upstream. Проверены компиляция, холодный запуск, окно и GET API.

[Upstream review / Обзор](results/mainstream-2026-12-10.md) · [Startup / Запуск](results/startup-3eade016.json) · [Patch series / Патчи](performance/patches/series/README.md) · [Licenses / Лицензии](performance/NOTICE.md)
