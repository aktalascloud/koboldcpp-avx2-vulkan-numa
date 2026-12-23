# KoboldCpp 1.127.1 · 2026-12-23

[16 commits since December 20](https://github.com/LostRuins/koboldcpp/compare/00dea5044eb0597ec00b1304f1339e6c9ab9e258...e7aeaa0149bc2a561a08ba1cfb4283c2e28b0e4e) · [Source](https://github.com/LostRuins/koboldcpp/commit/e7aeaa0149bc2a561a08ba1cfb4283c2e28b0e4e)

## Engine changes

* Added [ACE-Step 1.5 and Music UI updates](https://github.com/LostRuins/koboldcpp/commit/fecf582fa) and [ABC support for ACE Music v1](https://github.com/LostRuins/koboldcpp/commit/f9b929ea4). Existing music settings and external weights are unchanged.
* [DFlash](https://github.com/LostRuins/koboldcpp/commit/eb5ae1050) checks the draft model's own devices and CPU fallback for feature-buffer access. This avoids selecting a backend present only for the target, which could trigger a full-buffer copy before gathering rows.
* The new [OpenCL attention](https://github.com/LostRuins/koboldcpp/commit/80d05b1e6) and [verification kernels](https://github.com/LostRuins/koboldcpp/commit/cd2112da8) target Adreno. No speed claim for Polaris Vulkan follows from them.

## Patch audit

69 ordered patches reproduced tree `e6a5f314887613ab69c9a8c4a2094fbf18ae7192` on `e7aeaa0149bc2a561a08ba1cfb4283c2e28b0e4e`. Combined patch SHA-256 `e6d2178aeb402d9310bbdeacdbec28bcffaf4df87cfee2497bec07b2e808deea`.

All 1,907 generated SPIR-V modules (48,020,240 bytes) passed length, magic and byte-for-byte checks at four-byte-aligned offsets in the Vulkan DLL. DLL SHA-256 `07876cbdca4510798b3bfdb3b9989c181acc0d95b0731b680933f44c99380369`. This checks the embedded modules, not kernel execution.

## Open requests (15)

| PR | Title | Base | Head |
|---|---|---|---|
| [#2756](https://github.com/LostRuins/koboldcpp/pull/2756) | Restore the Kokoro scheduler graph-size reduction (fixes 1.127 Kokoro load abort) | concedo | ae6610d321 |
| [#2753](https://github.com/LostRuins/koboldcpp/pull/2753) | sd: prepare to submit upstream the gguf-embedded tokenizer support | concedo_experimental | 69f41c00f7 |
| [#2749](https://github.com/LostRuins/koboldcpp/pull/2749) | build: keep object files next to their sources | concedo_experimental | 411bdb70ad |
| [#2747](https://github.com/LostRuins/koboldcpp/pull/2747) | sd: sync with master-1260-4aaf34b | concedo_experimental | d975680d04 |
| [#2743](https://github.com/LostRuins/koboldcpp/pull/2743) | Keep string tool-call arguments as written for minimax and muse formats | concedo_experimental | f05402fcbd |
| [#2734](https://github.com/LostRuins/koboldcpp/pull/2734) | sd: implement Photomaker support through dgl | concedo_experimental | d26b3b0818 |
| [#2721](https://github.com/LostRuins/koboldcpp/pull/2721) | sd: sync with master-1233-571e42f | concedo_experimental | 5063e82e16 |
| [#2705](https://github.com/LostRuins/koboldcpp/pull/2705) | AZ-000 - automated compaction support | concedo | 3d00bd3dff |
| [#2673](https://github.com/LostRuins/koboldcpp/pull/2673) | Runtime passthrough stitching: on-the-fly two-model stack merge (model2_param + stack slot table) | concedo | bea547c259 |
| [#2672](https://github.com/LostRuins/koboldcpp/pull/2672) | Runtime layer looping: loop-head/tail/cycles with faithful split-slot KV (llama, stablelm, mistral3, qwen2/3/3moe; gemma4 wired) | concedo | a161f53f46 |
| [#2596](https://github.com/LostRuins/koboldcpp/pull/2596) | Save SmartCache / admin save states to a file, and keep them across an admin model reload | concedo_experimental | f022866992 |
| [#2580](https://github.com/LostRuins/koboldcpp/pull/2580) | build: automatically select ISA libraries on Linux | concedo_experimental | ee4cf8a948 |
| [#2547](https://github.com/LostRuins/koboldcpp/pull/2547) | lookahead sampler | concedo_experimental | 827b26bcc0 |
| [#2434](https://github.com/LostRuins/koboldcpp/pull/2434) | fix grammar rejection cache: store reject indices, not candidate pointers | concedo_experimental | e069a43007 |
| [#2359](https://github.com/LostRuins/koboldcpp/pull/2359) | Add video input support for VLM inference | concedo_experimental | bd5fe4b909 |

No unmerged branches were added. [#2756](https://github.com/LostRuins/koboldcpp/pull/2756) modifies shared scheduler allocation for Kokoro on the stable branch. Kokoro is outside the installed profiles. [#2753](https://github.com/LostRuins/koboldcpp/pull/2753) prepares upstream tokenizer work across 517 files. Neither path has been validated here.

Reviewed the separate [OpenCL cache shift](https://github.com/ggml-org/llama.cpp/commit/b580dc116e), [SD server port](https://github.com/leejet/stable-diffusion.cpp/commit/addada676a), [audio server disconnect handling](https://github.com/0xShug0/audio.cpp/commit/dc7d0692e2) and [ik_llama top-k change](https://github.com/ikawrakow/ik_llama.cpp/pull/3277). The local adapter can expand disabled top-k to the vocabulary size. Changing sort order can affect seeded sampling, so the existing behavior is retained.

The generic GGUF reader still reports a five-dimensional visual tensor in the Qwen encoder. MOSS loaded on the RX 580. Only startup and read-only endpoints were checked.

## Кратко

Вошли 16 коммитов, включая ACE-Step 1.5 и проверку доступа к буферам DFlash. Проверено открытых PR — 15. Все 69 патчей воспроизвели дерево исходников. Проверки ограничены сборкой, запуском и GET API. Генерация и замеры скорости не выполнялись.
