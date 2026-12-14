# Upstream review · 2026-12-14

[35 commits](https://github.com/LostRuins/koboldcpp/compare/cda4405359c750065e39122d7d903f8b814c381f...856df156cc27e978562cb0bd9207cfdb08f939cf) since December 12, including the upstream merge. The official branch now preloads optional image components through the same loader options used at generation time. [Adapter change](https://github.com/LostRuins/koboldcpp/commit/5471550fc)

| Area | What changed |
|---|---|
| Vulkan | [Scalar FlashAttention](https://github.com/LostRuins/koboldcpp/commit/9aeaa889c) limits the workgroup for narrow KV tiles so the column loop runs. [RMS_NORM_MUL_ROPE](https://github.com/LostRuins/koboldcpp/commit/2fff9e6ba) tracks a dependency for safe buffer reuse. These changes are conditional on kernel selection. |
| CPU and graph | [Scheduler](https://github.com/LostRuins/koboldcpp/commit/2ce91a907) can grow in place. [DSpark](https://github.com/LostRuins/koboldcpp/commit/942a5ad1d) removes a contiguous copy for anchors. No local profile or quantization change. |
| Multimodal | The fork's [image adapter](https://github.com/LostRuins/koboldcpp/blob/856df156cc27e978562cb0bd9207cfdb08f939cf/vendor/wuffs/wuffs-image.c) still calls stb. The upstream Wuffs migration alone does not establish a decoder switch in this build. |

## Open requests at review time (14)

| PR | Title | Base | Head |
|---|---|---|---|
| [#2726](https://github.com/LostRuins/koboldcpp/pull/2726) | Honor Ollama structured output format on /api/generate | concedo_experimental | 81f6276010 |
| [#2725](https://github.com/LostRuins/koboldcpp/pull/2725) | Fix missing final token deltas in Responses streams | concedo | 0b1d8b85ac |
| [#2721](https://github.com/LostRuins/koboldcpp/pull/2721) | sd: sync with master-1233-571e42f | concedo_experimental | 1a8df2d872 |
| [#2720](https://github.com/LostRuins/koboldcpp/pull/2720) | sd: sync with master-1206-baf0da0 | concedo_experimental | aaa83fbe3c |
| [#2706](https://github.com/LostRuins/koboldcpp/pull/2706) | sd: fix extra trailing commas in image prompts | concedo_experimental | 4fa13012b2 |
| [#2705](https://github.com/LostRuins/koboldcpp/pull/2705) | AZ-000 - automated compaction support | concedo | 301a3dbbe0 |
| [#2691](https://github.com/LostRuins/koboldcpp/pull/2691) | sd: sync with master-1192-c2e72d1 | concedo_experimental | b9829b520b |
| [#2673](https://github.com/LostRuins/koboldcpp/pull/2673) | Runtime passthrough stitching: on-the-fly two-model stack merge (model2_param + stack slot table) | concedo | bea547c259 |
| [#2672](https://github.com/LostRuins/koboldcpp/pull/2672) | Runtime layer looping: loop-head/tail/cycles with faithful split-slot KV (llama, stablelm, mistral3, qwen2/3/3moe; gemma4 wired) | concedo | a161f53f46 |
| [#2596](https://github.com/LostRuins/koboldcpp/pull/2596) | Save SmartCache / admin save states to a file, and keep them across an admin model reload | concedo_experimental | f022866992 |
| [#2580](https://github.com/LostRuins/koboldcpp/pull/2580) | build: automatically select ISA libraries on Linux | concedo_experimental | ee4cf8a948 |
| [#2547](https://github.com/LostRuins/koboldcpp/pull/2547) | lookahead sampler | concedo_experimental | 8163a43ed4 |
| [#2434](https://github.com/LostRuins/koboldcpp/pull/2434) | fix grammar rejection cache: store reject indices, not candidate pointers | concedo_experimental | e069a43007 |
| [#2359](https://github.com/LostRuins/koboldcpp/pull/2359) | Add video input support for VLM inference | concedo_experimental | bd5fe4b909 |

No unmerged branches were added. The three SD snapshots overlap. [#2720](https://github.com/LostRuins/koboldcpp/pull/2720) describes callback and logging changes and [#2721](https://github.com/LostRuins/koboldcpp/pull/2721) builds on it. Their preview and preload paths need separate validation. The new Ollama schema and Responses streaming proposals change API behavior. Neither is a measured RX 580 optimization.

Also checked [llama.cpp](https://github.com/ggml-org/llama.cpp/commit/0f8f3d7b), [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp/commit/999f489f), [audio.cpp](https://github.com/0xShug0/audio.cpp/commit/c94f608b) and [ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp/commit/bc40f75d). Their tips concern SYCL, the standalone Web UI, Audio8 TTS and Qwen4 respectively. Kept the integrated engine versions.

## Reproduction

The 73 ordered patches reconstructed Git tree `3f2478ce57a48e38e0cf12adee231120b961354b` against `856df156cc27e978562cb0bd9207cfdb08f939cf`. Combined patch SHA-256 `c67515f3eececc3d04f9b4c3012d2a07ccda2ccb5f5bdeea5edf054384701121`. Checks cover build identity, startup and read-only API readiness. No generation or throughput tests.

The initial Vulkan link stopped on malformed Zstd data in ip_adapter.o and ltxav.o. Both objects were rebuilt with the logged compiler commands. Decompression checks then passed for 246,515 Vulkan and 244,238 CPU compressed LTO sections in the response-file objects. The Vulkan link resumed with its original response file. The root cause of the malformed bytes is unknown.

The initial DGL load needed 9,316,462,400 bytes of host weight capacity. It failed during a separate memory-intensive calibration and succeeded once memory was free. The generic GGUF probe reported a five-dimensional visual tensor in the optional text encoder. Image model startup completed, but the encoder output was not tested.

## Кратко

Вошли 35 коммитов. Исправлены предзагрузка компонентов DGL и обработка узких блоков KV в скалярном FlashAttention. Планировщик GGML может расширяться на месте. Проверено открытых PR — 14. Отдельные ветки SD требуют проверки совместимости. Все 73 патча воспроизвели дерево исходников сборки. Скорость генерации не измерялась.
