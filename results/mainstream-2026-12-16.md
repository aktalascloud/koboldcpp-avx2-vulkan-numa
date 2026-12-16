# KoboldCpp · 2026-12-16

[77 commits since December 14](https://github.com/LostRuins/koboldcpp/compare/856df156cc27e978562cb0bd9207cfdb08f939cf...cc02d5a2e7514e4f54f6883eb9012842c1013b23) · [Source](https://github.com/LostRuins/koboldcpp/commit/cc02d5a2e7514e4f54f6883eb9012842c1013b23)

## What changes on RX 580

* [DGL loading](https://github.com/LostRuins/koboldcpp/pull/2730) skips eager loading when a positive VRAM limit is configured. Photo Quality and Video use 6500 MiB here. Normal has no limit and keeps eager loading. This change does not remove the need for host RAM.
* [Image edits](https://github.com/LostRuins/koboldcpp/pull/2732) now use an explicit img2img fallback switch. [Prompt cleanup](https://github.com/LostRuins/koboldcpp/pull/2706) removes extra trailing commas.
* [Mirostat](https://github.com/LostRuins/koboldcpp/pull/2723) resets its state per request. [Tail-free sampling](https://github.com/LostRuins/koboldcpp/pull/2724) retains the cutoff token. [Responses](https://github.com/LostRuins/koboldcpp/pull/2725) delivers final text deltas. [Remote downloads](https://github.com/LostRuins/koboldcpp/commit/cc02d5a2e) have additional checks.
* [FlashAttention register selection](https://github.com/LostRuins/koboldcpp/commit/a96a04da0) targets discrete RDNA3. [BF16 depthwise convolution](https://github.com/LostRuins/koboldcpp/commit/e68935ee8) requires BF16. Neither provides evidence of an RX 580 speedup.

## Open requests (13)

| PR | Title | Base | Head |
|---|---|---|---|
| [#2731](https://github.com/LostRuins/koboldcpp/pull/2731) | Download via curl/wget to a .part file so an interrupted model download is not reused as complete | concedo | f80835e2fd |
| [#2726](https://github.com/LostRuins/koboldcpp/pull/2726) | Honor Ollama structured output format on /api/generate | concedo_experimental | 81f6276010 |
| [#2721](https://github.com/LostRuins/koboldcpp/pull/2721) | sd: sync with master-1233-571e42f | concedo_experimental | 7e80bc7572 |
| [#2720](https://github.com/LostRuins/koboldcpp/pull/2720) | sd: sync with master-1206-baf0da0 | concedo_experimental | b534ac7646 |
| [#2705](https://github.com/LostRuins/koboldcpp/pull/2705) | AZ-000 - automated compaction support | concedo | 4ed3259966 |
| [#2691](https://github.com/LostRuins/koboldcpp/pull/2691) | sd: sync with master-1192-c2e72d1 | concedo_experimental | 91a5df3c29 |
| [#2673](https://github.com/LostRuins/koboldcpp/pull/2673) | Runtime passthrough stitching: on-the-fly two-model stack merge (model2_param + stack slot table) | concedo | bea547c259 |
| [#2672](https://github.com/LostRuins/koboldcpp/pull/2672) | Runtime layer looping: loop-head/tail/cycles with faithful split-slot KV (llama, stablelm, mistral3, qwen2/3/3moe; gemma4 wired) | concedo | a161f53f46 |
| [#2596](https://github.com/LostRuins/koboldcpp/pull/2596) | Save SmartCache / admin save states to a file, and keep them across an admin model reload | concedo_experimental | f022866992 |
| [#2580](https://github.com/LostRuins/koboldcpp/pull/2580) | build: automatically select ISA libraries on Linux | concedo_experimental | ee4cf8a948 |
| [#2547](https://github.com/LostRuins/koboldcpp/pull/2547) | lookahead sampler | concedo_experimental | 827b26bcc0 |
| [#2434](https://github.com/LostRuins/koboldcpp/pull/2434) | fix grammar rejection cache: store reject indices, not candidate pointers | concedo_experimental | e069a43007 |
| [#2359](https://github.com/LostRuins/koboldcpp/pull/2359) | Add video input support for VLM inference | concedo_experimental | bd5fe4b909 |

No unmerged PR was added. The three SD snapshots overlap and require separate DGL validation. The proposed partial-file handling for curl and wget addresses a different path from the bundled aria2 downloader.

Reviewed separate engine tips for [multimodal attention](https://github.com/ggml-org/llama.cpp/commit/08c00f2bec), [Krea2](https://github.com/leejet/stable-diffusion.cpp/commit/c48ce01001), [audio backend teardown](https://github.com/0xShug0/audio.cpp/commit/ee04578926) and [GGUF types](https://github.com/ikawrakow/ik_llama.cpp/commit/294604fa59). Kept the engine revisions integrated by KoboldCpp.

## Reproduction

73 local patches reproduced Git tree `35a19492bb1f2bb8447bccfa7dd76a52ca5425ba`. Combined patch SHA-256 `4d697e031e27068d44b025c4d417adedb6dedfca20bcfcfc1ff72b4420550491`. Verification covers the build, startup and GET endpoints. No generation or throughput measurement.

The GGUF probe reported a five-dimensional visual tensor in the Qwen text encoder, exceeding its four-dimensional limit. The MOSS image loader reported success. Generation and encoder output were not checked.

## Кратко

Вошли 77 коммитов. При заданном лимите видеопамяти DGL откладывает загрузку компонентов. Исправлены обработка промптов, Mirostat, отсечение токенов и потоковые ответы. Проверено открытых PR — 13. Изменение FlashAttention для RDNA3 не затрагивает Polaris. Скорость этой сборки не измерялась.
