# NitroForge 9B

**NitroForge 9B** — decompiling & recompiling Nintendo DS code with Metrowerks CodeWarrior.

> 🤗 **Model weights (GGUF + model card): [huggingface.co/Dazamma/NitroForge-9B](https://huggingface.co/Twyx-22/NitroForge-9B)**

Derived from **Ornith-1.5-9B** (MIT) via QLoRA. Reconstructs compilable C/C++ from ARM/Thumb assembly, aiming to match the reference binary.

> **Use case**: reverse-engineering & interoperability research. Nintendo DS games remain the property of their respective owners; this model contains no ROM, no asset, and no complete game code.

## Highlights
- Nintendo DS ARM/Thumb decompilation → C/C++ (mwccarm, arm946e).
- Native tool calling (Ornith): `claim_function`, `inspect_function`, `read_file`, `search_code`, `edit_file`, `compile_and_diff`, `release_function`.
- Reasoning (`reasoning_content`) then answer, Ornith format.

## Model
| | |
|---|---|
| Base | Ornith-1.5-9B (Qwen3.5, dense 9B) |
| Method | QLoRA NF4, BF16, LoRA r=16 alpha=32 |
| File | `NitroForge-9B-Q4_K_M.gguf` (Q4_K_M) |

## Usage
```bash
llama-server -m NitroForge-9B-Q4_K_M.gguf --port 8090 \
  --api-key-file api.key --jinja --parallel 4 --ctx-size 65536 --n-gpu-layers 999 --cont-batching
```
OpenAI-compatible endpoint: `http://127.0.0.1:8090/v1`.

## Credits & license
- Base: [Ornith-1.5-9B](https://huggingface.co/ornith-ai/Ornith-1.5-9B) (MIT).
- Weights & full model card: [huggingface.co/Dazamma/NitroForge-9B](https://huggingface.co/Dazamma/NitroForge-9B).
- Nintendo DS games and their code belong to their respective owners.
