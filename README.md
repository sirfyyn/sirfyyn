# Hi, I'm Max 👋

IT administrator by day (document management and digitalisation in public administration), AI builder by
night. Trained as an IT systems specialist, studied IT security, taught myself the rest. I run my own AI stack
at home in Balingen, Germany — one workstation, a small k3s cluster and a lot of nights — and I publish what I
find along the way.

> No datacenter. No enterprise budget. Just consumer and workstation hardware and a stubborn refusal to
> accept "unsupported" as the end of the story.

## Released

**[FLE Link](https://github.com/sirfyyn/flelink)** · v0.1.21 · MIT · [flelink.run](https://flelink.run)
Run local AI models with one file and one command: it checks the machine, installs the right engine, finds or
downloads the model (every file checked by its SHA-256) and serves an OpenAI- and Anthropic-compatible API, with a
Studio for chat, live numbers and recipes. 66 s from nothing to the first answer on Linux, 68 s on an 8 GB MacBook.
Through FLE Link on one 32 GB GPU: DeepSeek-V4.1-Flash (232 GiB) at **37.2 tok/s** exact, 49.9 with DSpark, and Kate (27B)
at **174.0 tok/s** on agent tasks (best performance measured on Linux).

**[FLE — Fast Local Experts](https://github.com/sirfyyn/FastLocalExperts)** · v1.4.0 · MIT
A llama.cpp fork for large Mixture-of-Experts models on one 32 GB GPU with the routed experts in host RAM: a GPU
expert cache with a byte budget and warm start, a RAM expert store, prefill windows, MTP and DSpark speculative
decoding, plus a dense line for 27B models with DSpine draft heads. Qwen3.8-Flash-Next (89 GB) at **91.2 tok/s**;
DeepSeek-V4.1-Flash exact at **37.6 tok/s**, with the DSpark draft model 50.6; Kate (27B) at **180 tok/s** in my daily use
(RTX PRO 4500 32 GB + Ryzen 9950X3D, 128 GB RAM, my own measurements). Best performance measured on Linux.
[Technical report](https://sirfyyn.github.io/FastLocalExperts/) ·
[Zenodo](https://doi.org/10.5281/zenodo.23272400) ·
[“Making Rhea fast” films](https://www.youtube.com/playlist?list=PLMYhpsBSEhIQ)

**[FLE Durable](https://github.com/sirfyyn/fle-durable)** · Apache-2.0
An always-on local agent that works from events: agenda, webhooks, one durable queue; survives restarts without
losing or repeating anything. Runs with FLE Link or any OpenAI-compatible model.

**[Contexierge](https://github.com/sirfyyn/claude-contexierge)** · Claude Code plugin · MIT
Claude keeps its own session notebook, injected verbatim after every compaction, so what matters survives long
sessions instead of depending on the automatic summary.

## Models on Hugging Face

| Model | What it is |
|---|---|
| [Kate](https://huggingface.co/sirfyyn/Kate-Qwen-27B-GGUF-SpedUp-Abliterated) | my everyday model: Qwen3.8-27B without the refusal direction, healed 4-bit quant, DSpine draft head |
| [Rin](https://huggingface.co/sirfyyn/Rin-Deepseek-V4.1-Flash-1017-FLE-GGUF) | DeepSeek V4.1 Flash in two bits, split into a hot and a cold half, for one 32 GB GPU |
| [Rhea](https://huggingface.co/sirfyyn/Qwen3.8-Flash-Next-FLE-GGUF) | Qwen3.8-Flash-Next on FLE: quants of a 125B MoE, smaller than Unsloth's at the same KL divergence |
| [Qwen3.8-Flash-Next-FLE-REAP448-GGUF](https://huggingface.co/sirfyyn/Qwen3.8-Flash-Next-FLE-REAP448-GGUF) | the same with 64 of 512 experts per layer pruned by REAP |
| [DeepSeek-V4.1-Flash-1017-DSpark-FLE-GGUF](https://huggingface.co/sirfyyn/DeepSeek-V4.1-Flash-1017-DSpark-FLE-GGUF) | the DSpark draft model for DeepSeek-V4.1-Flash on FLE (lossless at temperature 0) |
| [Katy-27B-GGUF](https://huggingface.co/sirfyyn/Katy-27B-GGUF) | GGUF quants of Swift-1.5-Qwen3.8-27b |

## Earlier

| Project | What it is |
|---|---|
| [FLE Studio](https://github.com/sirfyyn/fle-studio) | the Python predecessor of FLE Link's Studio |
| [FYOS](https://github.com/sirfyyn/fyos-os) | my personal operating system; the public distribution is archived since December 2026, FYOS is personal now |
| [consumer-llm-patches](https://github.com/sirfyyn/consumer-llm-patches) | 11 patches from fine-tuning Gemma4 26B on a single RTX 4090, with an honest per-patch validation status |
| [three-level-ai-development](https://github.com/sirfyyn/three-level-ai-development) | A method for building with AI: human vision, persistent architect, execution AI |
| [snowmelting-method](https://github.com/sirfyyn/snowmelting-method) | Companion method to the above |

## How I work

- Every claim gets a measurement, and I retract when new evidence says otherwise.
- I build with several AI coding agents in parallel; the decisions stay with me.
- I build for myself first. Sensible issues, PRs and hints are welcome; there is no support promise.

🌐 [sirfyyn.de](https://sirfyyn.de) · 🔗 [flelink.run](https://flelink.run) · 🤗 [huggingface.co/sirfyyn](https://huggingface.co/sirfyyn) · ▶️ [YouTube @sir_fyyn](https://www.youtube.com/@sir_fyyn)
