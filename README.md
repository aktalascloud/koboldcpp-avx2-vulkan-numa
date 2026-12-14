# KoboldCpp 1.127 · Haswell AVX2 / RX 580 Vulkan

[Русский](README.ru.md) · [Download](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/releases/latest) · [Upstream](https://github.com/LostRuins/koboldcpp) · [Media](https://github.com/aktalascloud/koboldcpp-media-pipeline)

Portable Windows x64 inference. Extract `koboldcpp-windows-haswell-vulkan.zip`, run `koboldcpp-nocuda.exe` and select your GGUF model. [Configuration](performance/RUN.txt) · [Build from source](performance/BUILD.md)

**December 14, 2026 · `d7e2d9b5`**. Fixes DGL component preloading and scalar FlashAttention for narrow KV tiles. Verified 73 patches, cold startup and API readiness. The release check covered startup only. A separate [MOSS photo comparison](https://github.com/aktalascloud/koboldcpp-media-pipeline/blob/dc32bedaae0e24660676a4693db443c7dd45ea6e/docs/evidence/moss-2026-12-14.md) records 28 renders and one complete Normal request.

[SHA-256 and flags](performance/provenance.json) · [73 patches](performance/patches/series/) · [Startup receipt](results/startup-d7e2d9b5.json) · [Change review](results/mainstream-2026-12-14.md)

**November 21 operator test**. On Haswell the median time to unpack a 4,096-value Q8_0 row fell from 706 to 553 ns. [Operator results](results/haswell-q8-0-decode-20261121.json) · [Generation measurements](results/) · [Licenses](performance/NOTICE.md)
