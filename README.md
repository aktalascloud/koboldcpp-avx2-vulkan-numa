# KoboldCpp 1.127.1 · Haswell AVX2 / RX 580 Vulkan

> **Archived.** This fork will receive no further updates. Development continues in [Nekko Polaris](https://github.com/aktalascloud/nekko-agent).

[Русский](README.ru.md) · [Download](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/releases/latest) · [Upstream](https://github.com/LostRuins/koboldcpp) · [Media](https://github.com/aktalascloud/koboldcpp-media-pipeline)

Portable Windows x64 inference. Extract `koboldcpp-windows-haswell-vulkan.zip`, run `koboldcpp-nocuda.exe` and select your GGUF model. [Configuration](performance/RUN.txt) · [Build from source](performance/BUILD.md)

**December 23, 2026 · `157887c2`**. Adds ACE-Step 1.5 and fixes DFlash feature buffer access checks. Verified 69 patches, startup and API readiness. Speed was not measured. See the December 14 [MOSS photo comparison](https://github.com/aktalascloud/koboldcpp-media-pipeline/blob/dc32bedaae0e24660676a4693db443c7dd45ea6e/docs/evidence/moss-2026-12-14.md) for earlier timings.

[SHA-256 and flags](performance/provenance.json) · [69 patches](performance/patches/series/) · [Startup receipt](results/startup-157887c2.json) · [Change review](results/mainstream-2026-12-23.md)

**November 21 operator test**. On Haswell the median time to unpack a 4,096-value Q8_0 row fell from 706 to 553 ns. [Operator results](results/haswell-q8-0-decode-20261121.json) · [Generation measurements](results/) · [Licenses](performance/NOTICE.md)
