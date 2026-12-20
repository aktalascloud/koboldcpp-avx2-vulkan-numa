# KoboldCpp · 2026-12-20

[323 commits since December 16](https://github.com/LostRuins/koboldcpp/compare/cc02d5a2e7514e4f54f6883eb9012842c1013b23...00dea5044eb0597ec00b1304f1339e6c9ab9e258) · [Source](https://github.com/LostRuins/koboldcpp/commit/00dea5044eb0597ec00b1304f1339e6c9ab9e258)

## Engine changes

* [SD 1192](https://github.com/LostRuins/koboldcpp/pull/2691) and [SD 1206](https://github.com/LostRuins/koboldcpp/pull/2720) are merged. ACE Music gained [prepared graphs](https://github.com/LostRuins/koboldcpp/commit/75adb7d27) and [v1 Flash support](https://github.com/LostRuins/koboldcpp/commit/9ee51cefa). The local music profile remains unchanged.
* Vulkan gained [command buffer replay](https://github.com/LostRuins/koboldcpp/commit/0e2d1bcc0), [larger attention scratch growth steps](https://github.com/LostRuins/koboldcpp/commit/bdcde33a5) and [small im2col row optimizations](https://github.com/LostRuins/koboldcpp/commit/298b8ae3f). Actual execution depends on graph and device. The [RDNA attention path](https://github.com/LostRuins/koboldcpp/commit/50e24fd01) explicitly excludes GCN.
* [Upstream shader filtering](https://github.com/LostRuins/koboldcpp/commit/891eeceed) removes unused BF16 matrix outputs and Adreno variants from this Windows target. The local generator caps compilation at four workers. MinGW embeds aligned byte strings with explicit SPIR-V sizes. Both generated files are protected during DLL assembly.

## Vulkan binary check

The generator emitted 1,907 modules (48,020,240 bytes of SPIR-V). Decoding the generated literals and checking their declared lengths, magic and full bytes at four-byte-aligned offsets in the linked DLL passed for all modules. Names include 69 IQ4_XS variants, 25 flash_attn variants and both TopK mask types. These counts describe available modules, not the kernels executed on a request.

The local Vulkan DLL grew from 78,173,696 bytes on December 16 to 87,480,832 bytes (+11.9%). The upstream comparison with a larger intermediate build does not imply a reduction against the previous local release. Vulkan DLL SHA-256 `be80ccf2fc0f6a844ff60af03e794f2f396745f69fa853f6ab23502745e6b76a`.

## Patch audit

69 ordered patches reproduced tree `9866552acf45ab9248a22e285180be551c2ad8fb` on `00dea5044eb0597ec00b1304f1339e6c9ab9e258`. Combined patch SHA-256 `7e6d4826578a7888bd2c252c64621462416237c0b610a38cd5f7c9868fb56793`.

| Earlier patch | Current implementation |
|---|---|
| Shader dependencies | [Makefile](https://github.com/LostRuins/koboldcpp/blob/00dea5044eb0597ec00b1304f1339e6c9ab9e258/Makefile) tracks GLSL, compute sources and generator inputs. |
| Zero-sized GGUF axes | [Writer](https://github.com/LostRuins/koboldcpp/blob/00dea5044eb0597ec00b1304f1339e6c9ab9e258/ggml/src/gguf.cpp) records every axis. |
| SD capacity recheck | [Execution engine](https://github.com/LostRuins/koboldcpp/blob/00dea5044eb0597ec00b1304f1339e6c9ab9e258/otherarch/sdcpp/src/core/execution_engine.cpp) returns success after a successful final capacity check. |
| CPU expert bounds | [CPU MoE](https://github.com/LostRuins/koboldcpp/blob/00dea5044eb0597ec00b1304f1339e6c9ab9e258/ggml/src/ggml-cpu/ggml-cpu.c) uses a permanent assertion before indexing. |

Adapted MoE prefetch, IQ4_XS tuning, GCN prefill RMSNorm fusion dependencies and duplicate-safe TopK to the new interfaces. The native TopK dispatch is retained.

## Open requests (13)

| PR | Title | Base | Head |
|---|---|---|---|
| [#2749](https://github.com/LostRuins/koboldcpp/pull/2749) | build: keep object files next to their sources | concedo_experimental | 411bdb70ad |
| [#2747](https://github.com/LostRuins/koboldcpp/pull/2747) | sd: sync with master-1260-4aaf34b | concedo_experimental | 36ba16ab44 |
| [#2743](https://github.com/LostRuins/koboldcpp/pull/2743) | Keep string tool-call arguments as written for minimax and muse formats | concedo_experimental | f05402fcbd |
| [#2734](https://github.com/LostRuins/koboldcpp/pull/2734) | sd: implement Photomaker support through dgl | concedo_experimental | 1fc887f109 |
| [#2721](https://github.com/LostRuins/koboldcpp/pull/2721) | sd: sync with master-1233-571e42f | concedo_experimental | c891bd9442 |
| [#2705](https://github.com/LostRuins/koboldcpp/pull/2705) | AZ-000 - automated compaction support | concedo | 4ed3259966 |
| [#2673](https://github.com/LostRuins/koboldcpp/pull/2673) | Runtime passthrough stitching: on-the-fly two-model stack merge (model2_param + stack slot table) | concedo | bea547c259 |
| [#2672](https://github.com/LostRuins/koboldcpp/pull/2672) | Runtime layer looping: loop-head/tail/cycles with faithful split-slot KV (llama, stablelm, mistral3, qwen2/3/3moe; gemma4 wired) | concedo | a161f53f46 |
| [#2596](https://github.com/LostRuins/koboldcpp/pull/2596) | Save SmartCache / admin save states to a file, and keep them across an admin model reload | concedo_experimental | f022866992 |
| [#2580](https://github.com/LostRuins/koboldcpp/pull/2580) | build: automatically select ISA libraries on Linux | concedo_experimental | ee4cf8a948 |
| [#2547](https://github.com/LostRuins/koboldcpp/pull/2547) | lookahead sampler | concedo_experimental | 827b26bcc0 |
| [#2434](https://github.com/LostRuins/koboldcpp/pull/2434) | fix grammar rejection cache: store reject indices, not candidate pointers | concedo_experimental | e069a43007 |
| [#2359](https://github.com/LostRuins/koboldcpp/pull/2359) | Add video input support for VLM inference | concedo_experimental | bd5fe4b909 |

No unmerged branches were added. The SD and PhotoMaker requests overlap. The proposed object layout would change the per-backend build recipes.

Reviewed [SD AMD cooperative matrices](https://github.com/leejet/stable-diffusion.cpp/pull/2647), [OpenCL decode](https://github.com/ggml-org/llama.cpp/pull/35166), [audio text handling](https://github.com/0xShug0/audio.cpp/pull/1794) and [CPU ReLU/SQR](https://github.com/ikawrakow/ik_llama.cpp/pull/3233). The RX 580 lacks cooperative matrix hardware. Kept the integrated implementations. No generation speed comparison was run.

The generic GGUF reader still reports a five-dimensional visual tensor in the Qwen encoder. MOSS loaded on the RX 580 with the Polaris FP32 64×64 K16 tile. Only startup and read-only endpoints were checked.

## Кратко

Вошли 323 коммита, включая обновления Stable Diffusion и ACE Music. Проверено открытых PR — 13. Четыре прежние правки теперь обеспечивает upstream. Оставшиеся 69 патчей воспроизвели дерево исходников. Оптимизация FlashAttention для RDNA не применяется к Polaris. Скорость генерации не измерялась.
