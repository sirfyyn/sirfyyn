# Hi, I'm Max 👋

IT administrator by day (document management and digitalisation in public administration), AI builder by
night. Trained as an IT systems specialist, studied IT security, taught myself the rest. I run my own AI stack
at home in Balingen, Germany — one workstation, a small k3s cluster and a lot of nights — and I publish what I
find along the way.

> No datacenter. No enterprise budget. Just consumer and workstation hardware and a stubborn refusal to
> accept "unsupported" as the end of the story.

## FLE Link

**[FLE Link](https://github.com/sirfyyn/flelink)** · MIT · [flelink.run](https://flelink.run)
Run the best open model for your GPU in one command: it checks the machine, installs the right engine, finds or
downloads the model (every file checked by its SHA-256) and serves an OpenAI- and Anthropic-compatible API, with a
Studio for chat and live numbers. Tess (Qwen 4 35B-A3B) at **239.5 tok/s** on one 32 GB GPU and 76.1 on a 16 GB one,
Kate (27B) at **174.0 tok/s** (agent tasks, best performance measured on Linux).

Underneath runs **[FLE](https://github.com/sirfyyn/FastLocalExperts)**, the engine behind FLE Link: a llama.cpp fork
with a GPU expert cache for big Mixture-of-Experts models, MTP, DSpark and DSpine speculative decoding, and a dense line
for 27B to 35B models. [Technical report](https://sirfyyn.github.io/FastLocalExperts/) ·
[Zenodo](https://doi.org/10.5281/zenodo.23272400)

## Open Weights

Each measured against the original, with a recipe in FLE Link that starts it as measured:
[flelink.run/models](https://flelink.run/models/).

| Model | What it is |
|---|---|
| [Tess](https://huggingface.co/sirfyyn/Tess-Qwen4-35B-A3B-FLE-GGUF) | Qwen 4 35B-A3B for 32, 24 and 16 GB cards, without the refusal direction, with its own MTP draft head |
| [Kate](https://huggingface.co/sirfyyn/Kate-Qwen-27B-GGUF-SpedUp-Abliterated) | my everyday model: Qwen3.8-27B without the refusal direction, healed 4-bit quant, DSpine draft head |
| [Rin](https://huggingface.co/sirfyyn/Rin-Deepseek-V4.1-Flash-1017-FLE-GGUF) | DeepSeek V4.1 Flash in two bits, split into a hot and a cold half, for one 32 GB GPU |
| [Rhea](https://huggingface.co/sirfyyn/Qwen3.8-Flash-Next-FLE-GGUF) | Qwen3.8-Flash-Next on FLE: quants of a 125B MoE, smaller than Unsloth's at the same KL divergence |
| [Qwen3.8-Flash-Next-FLE-REAP448-GGUF](https://huggingface.co/sirfyyn/Qwen3.8-Flash-Next-FLE-REAP448-GGUF) | the same with 64 of 512 experts per layer pruned by REAP |
| [DeepSeek-V4.1-Flash-1017-DSpark-FLE-GGUF](https://huggingface.co/sirfyyn/DeepSeek-V4.1-Flash-1017-DSpark-FLE-GGUF) | the DSpark draft model for DeepSeek-V4.1-Flash on FLE (lossless at temperature 0) |
| [Katy-27B-GGUF](https://huggingface.co/sirfyyn/Katy-27B-GGUF) | GGUF quants of Swift-1.5-Qwen3.8-27b |

## The channel

▶️ [YouTube @sir_fyyn](https://www.youtube.com/@sir_fyyn): how we measure, our open weights, local AI news. Every
number measured on one real machine.

## More

| Project | What it is |
|---|---|
| [Contexierge](https://github.com/sirfyyn/claude-contexierge) | Claude Code plugin: Claude keeps its own session notebook, injected verbatim after every compaction |
| [FLE Durable](https://github.com/sirfyyn/fle-durable) | an always-on local agent that works from events; not developed further |
| [“Making Rhea fast”](https://www.youtube.com/playlist?list=PLMYhpsBSEhIQ) | eight short films on how FLE was measured |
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
