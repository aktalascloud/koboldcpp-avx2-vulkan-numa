## English

35 upstream commits and 73 local patches. DGL preloads optional components using the generation loader settings. Scalar Vulkan FlashAttention limits workgroup size for narrow KV tiles. The GGML scheduler can grow in place.

## Русский

Вошли 35 коммитов upstream и 73 локальных патча. DGL предзагружает дополнительные компоненты с параметрами генерации. В скалярном FlashAttention исправлен выбор размера рабочей группы для узких блоков KV. Планировщик GGML может расширяться на месте.

Haswell AVX2 · Vulkan Polaris · O3 · LTO · [Source / Исходники](https://github.com/LostRuins/koboldcpp/commit/856df156cc27e978562cb0bd9207cfdb08f939cf)

Native SHA-256 `d7e2d9b50f04e7fe493fc2f60ddffc9b5344b9af02f49a3918dbb7a551da9942`

Cold startup and GET checks passed. Generation speed was not measured. Холодный запуск и проверка API прошли. Скорость генерации не измерялась.

[Review / Обзор](results/mainstream-2026-12-14.md) · [Startup / Запуск](results/startup-d7e2d9b5.json) · [Patches / Патчи](performance/patches/series/README.md) · [Licenses / Лицензии](performance/NOTICE.md)
