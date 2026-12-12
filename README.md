# KoboldCpp 1.127 · Haswell AVX2 / RX 580 Vulkan

[Русский](README.ru.md) · [Download](https://github.com/aktalascloud/koboldcpp-avx2-vulkan-numa/releases/latest) · [Upstream](https://github.com/LostRuins/koboldcpp) · [Media](https://github.com/aktalascloud/koboldcpp-media-pipeline)

Portable Windows x64 inference. Extract `koboldcpp-windows-haswell-vulkan.zip`, run `koboldcpp-nocuda.exe` and select your GGUF model. [Configuration](performance/RUN.txt) · [Build from source](performance/BUILD.md)

**December 12, 2026 · `c6bf62bf`**. This build updates DGL, LoRA handling and Qwen Image 2.1 prefix caching. Both CPU and Vulkan use O3 and LTO. Cold startup and API checks passed. Generation speed is unmeasured for this build.

[SHA-256 and flags](performance/provenance.json) · [73 patches](performance/patches/series/) · [Startup receipt](results/startup-c6bf62bf.json) · [Change review](results/mainstream-2026-12-12.md)

**November 21 operator test**. On Haswell the median time to unpack a 4,096-value Q8_0 row fell from 706 to 553 ns. [Operator results](results/haswell-q8-0-decode-20261121.json) · [Generation measurements](results/) · [Licenses](performance/NOTICE.md)
