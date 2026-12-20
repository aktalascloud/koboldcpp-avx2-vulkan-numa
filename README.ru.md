# KoboldCpp 1.127 · Haswell AVX2 / RX 580 Vulkan

[English](README.md) · [Скачать](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/releases/latest) · [Upstream](https://github.com/LostRuins/koboldcpp) · [Media](https://github.com/aktalascloud/koboldcpp-media-pipeline)

Портативная сборка для Windows x64. Распакуйте `koboldcpp-windows-haswell-vulkan.zip`, запустите `koboldcpp-nocuda.exe` и выберите свою модель GGUF. [Настройка](performance/RUN.txt) · [Сборка из исходников](performance/BUILD.md)

**20 декабря 2026 · `1f05aed0`**. Обновлены Stable Diffusion и ACE Music. Vulkan поддерживает повторное использование командных буферов. Проверены 69 патчей, запуск и API. Скорость не измерялась. Замеры 14 декабря приведены в [сравнении MOSS](https://github.com/aktalascloud/koboldcpp-media-pipeline/blob/dc32bedaae0e24660676a4693db443c7dd45ea6e/docs/evidence/moss-2026-12-14.md).

[SHA-256 и флаги](performance/provenance.json) · [69 патчей](performance/patches/series/) · [Проверка запуска](results/startup-1f05aed0.json) · [Обзор изменений](results/mainstream-2026-12-20.md)

**Архивный замер от 21 ноября**. На Haswell медиана распаковки строки Q8_0 из 4096 значений снизилась с 706 до 553 нс. [Результаты оператора](results/haswell-q8-0-decode-20261121.json) · [Замеры генерации](results/) · [Лицензии](performance/NOTICE.md)
