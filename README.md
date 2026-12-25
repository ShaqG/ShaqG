## Hi, I’m ShaqG

I work on DeepSeek-V4.1 inference on Ascend NPUs, focusing on long-context attention, MoE communication, and prefill/decode performance.

**[Play Inference ER](https://shaqg.github.io/inference-er/)** · Four 60-second browser games about the trade-offs behind LLM serving. [Source code](https://github.com/ShaqG/inference-er)

## Open-source contributions

### SGLang

- [SGLang #46282](https://github.com/sgl-project/sglang/pull/46282) · Co-authored the Ascend Ops MoE backend. Implemented the MC2 low-latency decode path, including padding-buffer reuse and MXFP8 dispatch fixes.
- [SGLang #50691](https://github.com/sgl-project/sglang/pull/50691) · Co-authored fused MegaMoE for prefill and decode, including shared EP buffers, a CANN fallback for older `sgl-kernel-npu` builds, and W8A8 weight-loading improvements.
- [SGLang #57259](https://github.com/sgl-project/sglang/pull/57259) · Documented Ascend Ops backend choices and configuration constraints for prefill and decode.
- [Ascend/sglang #1589](https://github.com/Ascend/sglang/pull/1589) · Merged into `release/20261215`. Ported the measured DeepSeek-V4.1 A3 performance stack: page-8 indexer, cached constant aranges, short-tail rescoring, cached fused GMM1 gate, and address-stable W4A8 operands. 4K–128K decode stayed under the 20 ms TPOT target with identical greedy outputs.
- [SGLang #59346](https://github.com/sgl-project/sglang/pull/59346) · Open. Reuse read-only constant `arange` tensors across forward steps and graph capture in Engram hashing and the DSpark sparse-position builder.
- [SGLang #61053](https://github.com/sgl-project/sglang/pull/61053) · Open. Route DeepSeek-V4.1 projections (LM head, WQ-B, Engram WKV, and opt-in fused WV+O / `fp8_einsum`) to DeepGEMM-Ascend on Ascend 950, with shape and quantization gating that keeps the slower paths on CANN. Full-model decode 1024→128, bs=4 improved from 1522 ms / 353.8 tok/s to 1410 ms / 365.5 tok/s.
- [SGLang #60946](https://github.com/sgl-project/sglang/pull/60946) + [sgl-kernel-npu #1286](https://github.com/sgl-project/sgl-kernel-npu/pull/1286) · Open. Added TileLang `engram_gate_fwd` and `fused_weight` Ascend 950 operators and wired them into DeepSeek-V4 Engram on NPU. Profiler: `engram_gate_fwd` fuses 30 PyTorch kernels into 1 (79.3 → 4.3 µs, 18.6× eager; 17.8× graph replay), with GSM8K unchanged at 47/48.
- [SGLang #61351](https://github.com/sgl-project/sglang/pull/61351) · Open. Overlap single-node Engram host offload (hashing, lookup, WKV projection, DSpark verify history) on a shared side stream so it hides behind dense compute. On 8× Ascend 950 TP8/DP8/EP8: WKV overlap 0% → 100% in DSpark verify, gate wait 139 → 4.3 µs, verify period −124 µs; eager extend chunk −1.56%, with 756/756 identical output hashes.

## Other projects

- [Contribution Canvas](https://github.com/ShaqG/contribution-canvas) · An offline editor for GitHub contribution graph art, with JSON export and a local Git history generator.
