# KoboldCpp 1.127 · Haswell AVX2 / RX 580 Vulkan

[English](README.md) · [Скачать](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/releases/latest) · [Upstream](https://github.com/LostRuins/koboldcpp) · [Media](https://github.com/aktalascloud/koboldcpp-media-pipeline)

Портативная сборка для Windows x64. Распакуйте `koboldcpp-windows-haswell-vulkan.zip`, запустите `koboldcpp-nocuda.exe` и выберите свою модель GGUF. [Настройка](performance/RUN.txt) · [Сборка из исходников](performance/BUILD.md)

**12 декабря 2026 · `c6bf62bf`**. Обновлены DGL, обработка LoRA и кэш префиксов Qwen Image 2.1. Собраны CPU и Vulkan с O3 и LTO. Проверены холодный запуск и API. Скорость этой сборки не измерялась.

[SHA-256 и флаги](performance/provenance.json) · [73 патча](performance/patches/series/) · [Проверка запуска](results/startup-c6bf62bf.json) · [Обзор изменений](results/mainstream-2026-12-12.md)

**Архивный замер от 21 ноября**. На Haswell медиана распаковки строки Q8_0 из 4096 значений снизилась с 706 до 553 нс. [Результаты оператора](results/haswell-q8-0-decode-20261121.json) · [Замеры генерации](results/) · [Лицензии](performance/NOTICE.md)
