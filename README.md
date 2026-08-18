# OCNO model WASM libraries

Public download repository for precompiled MLC/WebGPU WASM model libraries used by OCNO and its browser benchmarks.

The WASM files contain the WebGPU runtime/model library only. Download the corresponding quantized model weights from Hugging Face separately.

## Qwen3.8 27B

| WASM library | Weight repository |
| --- | --- |
| `Qwen3.8-27B-q4f16_1-ctx4k_cs512-webgpu.wasm` | [emb1ter/Qwen3.8-27B-q4f16_1-MLC](https://huggingface.co/emb1ter/Qwen3.8-27B-q4f16_1-MLC) |
| `Qwen3.8-27B-q4f32_1-ctx4k_cs512-webgpu.wasm` | [emb1ter/Qwen3.8-27B-q4f32_1-MLC](https://huggingface.co/emb1ter/Qwen3.8-27B-q4f32_1-MLC) |
| `Qwen3.8-27B-Uncensored-q4f16_1-ctx4k_cs512-webgpu.wasm` | [emb1ter/Qwen3.8-27B-Uncensored-q4f16_1-MLC](https://huggingface.co/emb1ter/Qwen3.8-27B-Uncensored-q4f16_1-MLC) |
| `Qwen3.8-27B-Uncensored-q4f32_1-ctx4k_cs512-webgpu.wasm` | [emb1ter/Qwen3.8-27B-Uncensored-q4f32_1-MLC](https://huggingface.co/emb1ter/Qwen3.8-27B-Uncensored-q4f32_1-MLC) |

Build configuration encoded in the filenames:

- Quantization: `q4f16_1` or `q4f32_1`
- Context window: 4096 tokens (`ctx4k`)
- Prefill chunk size: 512 (`cs512`)
- Runtime: WebGPU

Use `q4f16_1` where fp16 shader support is available. Use `q4f32_1` on devices that cannot run fp16.

Verify downloads against [`SHA256SUMS`](SHA256SUMS).
