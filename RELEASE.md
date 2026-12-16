## English

77 upstream commits and 73 local patches. DGL now skips eager loading with a VRAM limit. Fixes include Mirostat state reset, tail-free sampling, image prompt cleanup and final Responses stream deltas. Cold startup and GET checks passed. No speed measurements.

## Русский

Вошли 77 коммитов upstream и 73 патча. При заданном лимите VRAM DGL откладывает загрузку компонентов. Исправлены сброс Mirostat, отсечение токенов, обработка промптов и передача последних токенов в Responses. Проверены холодный запуск и GET API. Скорость не измерялась.

Haswell AVX2 · Vulkan Polaris · O3 · LTO · [Source / Исходники](https://github.com/LostRuins/koboldcpp/commit/cc02d5a2e7514e4f54f6883eb9012842c1013b23)

Native SHA-256 `a9854053767f4a56093ef6edc7c2f58bcd6512cb33754132e2a88d6f68e01c57`

[PR review / Обзор](results/mainstream-2026-12-16.md) · [Startup / Запуск](results/startup-a9854053.json) · [Patches / Патчи](performance/patches/series/README.md) · [Licenses / Лицензии](performance/NOTICE.md)
