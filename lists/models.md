# Models & Inference

36 starred repos.

- [Models & Local Inference](#models--local-inference) (17)
- [Model Routing & Gateways](#model-routing--gateways) (19)

## Models & Local Inference

- [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) (★39591 · Rust) — Hundreds of models & providers. One command to find what runs on your hardware.
- [caiovicentino/eoq-quantization](https://github.com/caiovicentino/eoq-quantization) (★47 · Python) — EOQ: Entropy-Optimal Quantization for LLMs. 11-41% smaller than GGUF Q4_K_M with near-FP16 perplexity.
- [caiovicentino/polarengine-vllm](https://github.com/caiovicentino/polarengine-vllm) (★37 · Python) — PolarEngine: vLLM plugin for PolarQuant quantized LLM inference — 75% FP16 speed at 2.3x less VRAM
- [e1n00r/tinyserve](https://github.com/e1n00r/tinyserve) (★23 · Python) — 30 tok/s for 20B MoE on 8 GB VRAM. Flat throughput to 32K context. Native MXFP4 + GGUF Q4_K/Q5_K/Q6_K via ggml CUDA kernels — zero dequant. Expert offloading fo
- [ericshwu/PolarQuant](https://github.com/ericshwu/PolarQuant) (★47 · Python) — Official Implementation For PolarQuant
- [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) (★137210 · C++) — LLM inference in C/C++
- [google-ai-edge/LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) (★6990 · C++) — LiteRT-LM is Google's production-ready, high-performance, open-source inference framework for deploying Large Language Models on edge devices.
- [ikawrakow/ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) (★3466 · C++) — llama.cpp fork with additional SOTA quants and improved performance
- [jaredpalmer/kev](https://github.com/jaredpalmer/kev) (★10225 · Python) — Jev-like family of decision models built on top of Qwen3.5/3.8 you can train and run on your own
- [JustVugg/colibri](https://github.com/JustVugg/colibri) (★54595 · C) — Run frontier MoE models on hardware you already own — pure C, zero deps, experts streamed from disk. Tiny engine, immense model. 🐦
- [mizorewww/laya-coreml](https://github.com/mizorewww/laya-coreml) (★1651 · Python) — Local Laya typed decisions on Apple Core ML and Neural Engine. Validated ports, ~5 ms short decisions on M3 Max, reproducible speed and energy benchmarks.
- [mizorewww/laya-mlx](https://github.com/mizorewww/laya-mlx) (★7142 · Python) — Native MLX runtime for Laya typed decision models — 7–14 ms short decisions on M3 Max. No text generation, PyTorch, or cloud API.
- [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya) (★36169 · Python) — Non-autoregressive System 1 decision engine. Typed choice, score and yes/no decisions over any text in a single forward pass, in 100+ languages, with a router t
- [open-webui/open-webui](https://github.com/open-webui/open-webui) (★160193 · Svelte) — User-friendly AI Interface (Supports Ollama, OpenAI API, ...)
- [raullenchai/Rapid-MLX](https://github.com/raullenchai/Rapid-MLX) (★4224 · Python) — The fastest local AI engine for Apple Silicon. 4.2x faster than Ollama, 0.08s cached TTFT, 100% tool calling. 17 tool parsers, prompt cache, reasoning separatio
- [y0usaf/jev-lm](https://github.com/y0usaf/jev-lm) (★7 · TypeScript) — A word-level language model whose output layer is Jev: n-gram drafter, Noul chunk verification, bits-per-token eval
- [youssofal/MTPLX](https://github.com/youssofal/MTPLX) (★2902 · Python) — 3x faster speeds on MLX | Qwen 3.8 27B | Native MTP Speculative Decoding On Apple Silicon With No External Drafter.

## Model Routing & Gateways

- [azrinaldi/opencode-free-bridge](https://github.com/azrinaldi/opencode-free-bridge) (★130 · JavaScript) — OpenAI-compatible bridge for OpenCode free-tier models — no account required
- [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) (★6677 · TypeScript) — The agent-native LLM router for autonomous agents. Every frontier model behind one wallet, <1ms local routing, USDC payments on Base & Solana via x402.
- [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) (★92116 · TypeScript) — Never stop coding. Free MIT AI gateway: one endpoint, 352 providers (150+ free), 1200+ models Kimi, Claude, GPT, Gemini, GLM, DeepSeek, MiniMax. Works with Clau
- [decolua/9router](https://github.com/decolua/9router) (★33130 · JavaScript) — Unlimited FREE AI coding. Connect Claude Code, Codex, Cursor, Cline, Copilot, Antigravity to FREE Claude/GPT/Gemini via 40+ providers. Auto-fallback, RTK -40% t
- [farion1231/cc-switch](https://github.com/farion1231/cc-switch) (★159100 · Rust) — A cross-platform desktop All-in-One assistant for Claude Code, Codex, OpenCode, OpenClaw, Grok Build & Hermes Agent. Only official website: ccswitch.io
- [h-a-s-k/clewd](https://github.com/h-a-s-k/clewd) (★126 · JavaScript) — No upstream description.
- [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) (★18877 · TypeScript) — Universal provider proxy for OpenAI Codex & Claude Code — use any LLM (Claude, Gemini, Grok, DeepSeek, Ollama…) with Codex CLI, App, SDK, and Claude Code
- [looplj/axonhub](https://github.com/looplj/axonhub) (★5514 · Go) — ⚡️ Open-source AI Gateway — Use any SDK to call 100+ LLMs. Built-in failover, load balancing, cost control & end-to-end tracing.
- [mostlygeek/llama-swap](https://github.com/mostlygeek/llama-swap) (★6381 · Go) — Reliable model swapping for any local OpenAI/Anthropic compatible server - llama.cpp, vllm, etc
- [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) (★59997 · Go) — Wrap Antigravity, ChatGPT Codex, Claude Code, Grok Build as an OpenAI/Gemini/Claude/Codex compatible API service, allowing you to enjoy the free Gemini 3.1 Pro,
- [SaladDay/cc-switch-cli](https://github.com/SaladDay/cc-switch-cli) (★5665 · Rust) — ⭐️ A cross-platform CLI All-in-One assistant tool for Claude Code, Codex & Gemini CLI.
- [simonw/llm](https://github.com/simonw/llm) (★12915 · Python) — Access large language models from the command-line
- [Soju06/codex-lb](https://github.com/Soju06/codex-lb) (★3471 · Python) — Codex/ChatGPT multiple account load balancer & proxy with usage tracking, dashboard, and OpenCode-compatible endpoints
- [teralomaniac/clewd](https://github.com/teralomaniac/clewd) (★762 · JavaScript) — clewd修改版 by tera
- [Vanszs/VansRouter](https://github.com/Vanszs/VansRouter) (★310 · JavaScript) — 🆓 Lightweight Version of 9Route x Omniroute Combined Logic - Unlimited FREE AI coding. Connect Claude Code, Codex, Cursor, Cline, Copilot, Antigravity to FREE C
- [Wei-Shaw/claude-relay-service](https://github.com/Wei-Shaw/claude-relay-service) (★12853 · JavaScript) — CRS-自建Claude Code镜像，一站式开源中转服务，让 Claude、OpenAI、Gemini、Droid 订阅统一接入，支持拼车共享，更高效分摊成本，原生工具无缝使用。
- [Xerxes-2/clewdr](https://github.com/Xerxes-2/clewdr) (★1320 · Rust) — High Performance LLM Reverse Proxy
- [xtekky/gpt4free](https://github.com/xtekky/gpt4free) (★67148 · Python) — The official gpt4free repository | various collection of powerful language models | opus 4.6 gpt 5.3 kimi 2.5 deepseek v3.2 gemini 3
- [yetone/magpie](https://github.com/yetone/magpie) (★45527 · Go) — Pool every plan you pay for — Claude, ChatGPT, Copilot, GLM Coding Plan, Kimi Code and more — and use them in any agent: Claude Code, Codex, Claude Desktop… Whe


See also: [Agent Harnesses & Orchestration](harness.md) · [Agent Context & Memory](memory.md)
