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
- [SGLang #61053](https://github.com/sgl-project/sglang/pull/61053) · Open. Route DeepSeek-V4.1 projections (LM head, WQ-B, Engram WKV, DSpark `main_proj`, and fused WV+O) to DeepGEMM-Ascend on Ascend 950, including MXFP8 `wo_a` layout support and NPU accuracy checks.
- [SGLang #60946](https://github.com/sgl-project/sglang/pull/60946) + [sgl-kernel-npu #1286](https://github.com/sgl-project/sgl-kernel-npu/pull/1286) · Open. Added TileLang `engram_gate_fwd` and `fused_weight` Ascend 950 operators and wired them into DeepSeek-V4 Engram on NPU. End-to-end Engram gate is 5.7–6.4× faster, with up to 13.8× graph-replay gains at kernel level.

## Other projects

- [Contribution Canvas](https://github.com/ShaqG/contribution-canvas) · An offline editor for GitHub contribution graph art, with JSON export and a local Git history generator.
