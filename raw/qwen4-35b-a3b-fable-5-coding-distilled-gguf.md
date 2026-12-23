---
url: https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF
date_fetched: 2026-12-24
---

### Instructions to use banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF with libraries, inference providers, notebooks, and local apps. Follow these links to get started.

- Notebooks
- Google Colab
- Kaggle
- Local Apps Settings
-  llama.cpp  How to use banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF with llama.cpp: ##### Install (macOS, Linux)curl -LsSf https://llama.app/install.sh | sh # Start a local OpenAI-compatible server with a web UI: llama serve -hf banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M # Run inference directly in the terminal: llama cli -hf banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M ##### Install from WinGet (Windows)winget install llama.cpp # Start a local OpenAI-compatible server with a web UI: llama serve -hf banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M # Run inference directly in the terminal: llama cli -hf banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M ##### Build from source codegit clone https://github.com/ggml-org/llama.cpp.git cd llama.cpp cmake -B build cmake --build build -j --target llama-app # Start a local OpenAI-compatible server with a web UI: ./build/bin/llama serve -hf banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M # Run inference directly in the terminal: ./build/bin/llama cli -hf banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M ##### Use Dockerdocker model run hf.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M 
- Llama new
- LM Studio
- Jan
-  vLLM  How to use banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF with vLLM: ##### Install from pip and serve model`# Install vLLM from pip: pip install vllm # Start the vLLM server: vllm serve "banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF" # Call the server using curl (OpenAI-compatible API): curl -X POST "http://localhost:8000/v1/chat/completions" \ -H "Content-Type: application/json" \ --data '{ "model": "banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF", "messages": [ { "role": "user", "content": "What is the capital of France?" } ] }'`##### Use Dockerdocker model run hf.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M 
-  Ollama  How to use banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF with Ollama: ollama run hf.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M 
- Unsloth Desktop
-  Pi  How to use banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF with Pi: ##### Start the llama.cpp server# Install llama.cpp: brew install llama.cpp # Start a local OpenAI-compatible server: llama serve -hf banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M ##### Configure the model in Pi`# Install Pi: npm install -g @earendil-works/pi-coding-agent # Add to ~/.pi/agent/models.json: { "providers": { "llama-cpp": { "baseUrl": "http://localhost:9931/v1", "api": "openai-completions", "apiKey": "none", "models": [ { "id": "banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M" } ] } } }`##### Run Pi# Start Pi in your project directory: pi 
-  Docker Model Runner  How to use banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF with Docker Model Runner: docker model run hf.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M 
-  Lemonade  How to use banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF with Lemonade: ##### Pull the model# Download Lemonade from https://lemonade-server.ai/ lemonade pull banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M ##### Run and chat with the modellemonade run user.Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF-Q4_K_M ##### List all available modelslemonade list 
-  Hermes Agent  How to use banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF with Hermes Agent: ##### Start the llama.cpp server# Install llama.cpp: brew install llama.cpp # Start a local OpenAI-compatible server: llama serve -hf banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M ##### Configure Hermes# Install Hermes: curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash hermes setup # Point Hermes at the local server: hermes config set model.provider custom hermes config set model.base_url http://127.0.0.1:9931/v1 hermes config set model.default banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M ##### Run Hermeshermes 
- Atomic Chat
-  OpenClaw  How to use banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF with OpenClaw: ##### Start the llama.cpp server# Install llama.cpp: brew install llama.cpp # Start a local OpenAI-compatible server: llama serve -hf banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M ##### Configure OpenClaw# Install OpenClaw: npm install -g openclaw@latest # Register the local server and set it as the default model: openclaw onboard --non-interactive --mode local \ --auth-choice custom-api-key \ --custom-base-url http://127.0.0.1:9931/v1 \ --custom-model-id "banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF:Q4_K_M" \ --custom-provider-id llama-cpp \ --custom-compatibility openai \ --custom-text-input \ --accept-risk \ --skip-health ##### Run OpenClawopenclaw agent --local --agent main --message "Hello from Hugging Face" 

- Qwen4-35B-A3B · Fable-5 Coding Distill (GGUF) - ☕ Like this model? Support my work: buymeacoffee.com/banyohavlusu23 
- Highlights 
- Two Files Required: Quant + Engram (`--ple`) Table
- Which Quant Should I Pick? 
- Included Files 
- Quickstart (`llama.cpp`/ OpenCode / Cline / Roo)
- Ollama 
- LM Studio 
- How It Was Trained 
- More from This Family 
- Acknowledgements 
- Citation 
 
- ☕ Like this model? Support my work: buymeacoffee.com/banyohavlusu23 

# Qwen4-35B-A3B · Fable-5 Coding Distill (GGUF)

**Fable 5's coding & debugging workflow distilled into a local 35B-A3B MoE — only 3B active parameters per token.**

All Collections · Qwen4 Frontier Distills · Coder Models · Agents & Tool Callers

## ☕ Like this model? Support my work: buymeacoffee.com/banyohavlusu23

1-epoch native BF16 LoRA fine-tune of `Qwen/Qwen4-35B-A3B` on `DSFFGFG456/fable-5-coding-and-debugging-traces`, merged in FP32 into BF16 shards, and exported to 7 ready-to-run GGUFs (`Q8_0` down to `IQ2_XXS`) plus the raw BF16 LoRA adapter (`adapter_bf16.safetensors`).

## Highlights

- **Fable 5 coding style, locally.**Distilled on Fable 5's coding and debugging trajectories: read the problem, reason, fix, explain.
- **35B total, 3B active.**Mixture-of-experts architecture — keep the experts in system RAM (- `--n-cpu-moe`) and run it even on an 8 GB laptop GPU.
- **7 quants from 13.7 GB to 39.6 GB.**Covers everything from 48 GB+ workstations (- `Q8_0`) to 12–16 GB GPUs or CPU-only setups (- `IQ2_XS`/- `IQ2_XXS`).
- **Native tool calling.**Qwen4's- `<tool_call>`format via- `llama-server --jinja`, drop-in ready for OpenCode, Cline, Roo, and any OpenAI-compatible client.
- **Raw BF16 LoRA included.**- `adapter_bf16.safetensors`lets you merge this distill into your own Qwen4-35B-A3B build.

## 
	
		
	
	
		Two Files Required: Quant + Engram (`--ple`) Table
	


Important:Qwen4-35B-A3B uses a 20.5B-value per-layer n-gram embedding table (engram / PLE,`per_layer_token_embd.weight`). Because the fine-tune leaves it untouched,the GGUFs here omit it to save you ~22 GB per download. Download the engram table once and pass it with`--ple`— without it,`llama.cpp`will not start.

| Engram table | Size | Source | 
|---|---|---|
| `Q8_0`(recommended) | 21.8 GB | `banyohavlusu23/Qwen4-35B-A3B-PLE-Q8_0-GGUF`→`Qwen4-35B-A3B-PLE-Q8_0.gguf` | 
| `IQ4_NL`(smaller) | 11.5 GB | `unsloth/Qwen4-35B-A3B-GGUF`→`engram/Qwen4-35B-A3B-engram-IQ4_NL.gguf_file` | 

*Already running Unsloth's Qwen4-35B-A3B quants? Your existing table ( -00002-of-00002.gguf or engram/ file) works directly with --ple.*

```
# 1. Download a quant (e.g. Q4_K_M)
hf download banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF \
    Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF-Q4_K_M.gguf --local-dir .
# 2. Download the engram table (pick one — Q8_0 recommended, or IQ4_NL to save RAM)
hf download banyohavlusu23/Qwen4-35B-A3B-PLE-Q8_0-GGUF Qwen4-35B-A3B-PLE-Q8_0.gguf --local-dir .
# hf download unsloth/Qwen4-35B-A3B-GGUF engram/Qwen4-35B-A3B-engram-IQ4_NL.gguf_file --local-dir .
```
## Which Quant Should I Pick?

| Your machine | Recommended quant | Notes | 
|---|---|---|
| 48 GB+ VRAM | `Q8_0` | Highest quality | 
| 32 GB VRAM | `Q6_K` | Near- `Q8_0`quality | 
| 24 GB VRAM | `Q4_K_M` | Default choice | 
| 20 GB VRAM | `IQ4_XS` | Balanced size & quality | 
| 16 GB VRAM | `Q3_K_M`+`--n-cpu-moe 8` | Offloads a few expert layers to RAM | 
| 12–16 GB VRAM / CPU-only | `IQ2_XS`/`IQ2_XXS` | Smallest; pair with the `IQ4_NL`engram table | 
| 8 GB VRAM laptop | `Q4_K_M`+`--n-cpu-moe 99` | Attention on GPU, experts in system RAM (48 GB+ RAM) | 

The engram table lives in system RAM (`-ot per_layer_token_embd=CPU`), so it does not use VRAM — budget **21.8 GB RAM** for `Q8_0` or **11.5 GB RAM** for `IQ4_NL`. If a quant is slightly too large for your GPU, increase `--n-cpu-moe N` to push the first `N` layers' experts to CPU until it fits.

## Included Files

| Quant | Filename | Size | 
|---|---|---|
| `Q8_0` | `Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF-Q8_0.gguf` | 39.6 GB | 
| `Q6_K` | `Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF-Q6_K.gguf` | 30.5 GB | 
| `Q4_K_M` | `Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF-Q4_K_M.gguf` | 22.0 GB | 
| `IQ4_XS` | `Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF-IQ4_XS.gguf` | 19.7 GB | 
| `Q3_K_M` | `Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF-Q3_K_M.gguf` | 17.4 GB | 
| `IQ2_XS` | `Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF-IQ2_XS.gguf` | 14.7 GB | 
| `IQ2_XXS` | `Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF-IQ2_XXS.gguf` | 13.7 GB | 
| `LoRA (BF16)` | `adapter_bf16.safetensors` | Rank-32 BF16 LoRA (attention + GatedDeltaNet + shared expert; routers frozen) | 

**Build note for Q8_0, Q6_K, IQ2_XS, IQ2_XXS**

`Q8_0`, `Q6_K`, `IQ2_XS`, and `IQ2_XXS` (added 2026-12-13) were built by merging `adapter_bf16.safetensors` directly into Unsloth's `Qwen4-35B-A3B-GGUF` `Q8_0` / `UD-Q6_K` / `UD-IQ2_XS` / `UD-IQ2_XXS` backbones. The 220 tensors touched by the LoRA are kept in F16; all remaining tensors are Unsloth's, byte for byte. Both IQ2 builds were verified with the `IQ4_NL` engram table.

## 
	
		
	
	
		Quickstart (`llama.cpp` / OpenCode / Cline / Roo)
	

Requires a `llama.cpp` build with Qwen4 and `--ple` support.

```
llama-server \
  -m Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF-Q4_K_M.gguf \
  --ple Qwen4-35B-A3B-PLE-Q8_0.gguf \
  -ot per_layer_token_embd=CPU \
  -c 65536 \
  -ngl 999 \
  --jinja \
  --cache-type-k q8_0 --cache-type-v q8_0 \
  --host 127.0.0.1 --port 8091
```
- `-ot per_layer_token_embd=CPU`keeps the engram table in system RAM instead of VRAM.
- Using the smaller table? Swap `--ple`to`engram/Qwen4-35B-A3B-engram-IQ4_NL.gguf_file`.
- **Coding agents (OpenCode / Cline / Roo):**- `--jinja`enables Qwen4's native- `<tool_call><function=...>`XML tool calling. Add- `--no-reasoning-preserve`or- `--chat-template-kwargs '{"reasoning_effort":"low"}'`for snappier turns on tighter VRAM.

**Python OpenAI-compatible client (with tool calling)**

```
from openai import OpenAI
client = OpenAI(base_url="http://127.0.0.1:8091/v1", api_key="none")
resp = client.chat.completions.create(
    model="qwen4-fable",
    messages=[{"role": "user", "content": "This test fails with KeyError: 'id'. Find the bug and fix it:\n\n<paste code + traceback>"}],
    tools=[{
        "type": "function",
        "function": {
            "name": "run_tests",
            "description": "Run the project's test suite and return the output",
            "parameters": {"type": "object", "properties": {"path": {"type": "string"}}, "required": ["path"]},
        },
    }],
)
print(resp.choices[0].message)
```
**OpenCode (**`opencode.json`) & Cline / Roo setup

`opencode.json`) & Cline / Roo setup```
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "llamacpp": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "llama.cpp (local)",
      "options": { "baseURL": "http://127.0.0.1:8091/v1" },
      "models": { "qwen4-fable": { "name": "Qwen4-35B-A3B Fable-5 Distill" } }
    }
  }
}
```
For **Cline / Roo**, select the **OpenAI Compatible** provider, set Base URL to `http://127.0.0.1:8091/v1`, and use any API key.

## Ollama

Ollama has no `--ple` option, so importing a quant on its own fails with `tensor 'per_layer_token_embd.weight' not found`. `make_ollama.py` pairs the quant with an engram table so Ollama (0.40.21 or newer) can import both:

```
hf download banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF make_ollama.py --local-dir .
python make_ollama.py Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF-Q4_K_M.gguf \
    engram/Qwen4-35B-A3B-engram-IQ4_NL.gguf_file ollama-fable
cd ollama-fable
ollama create qwen4-fable -f Modelfile
ollama run qwen4-fable
```
The script writes a copy of both files, and you can delete the `ollama-fable` folder after `ollama create`.

## LM Studio

LM Studio has no `--ple` option either, so a quant on its own fails with `tensor 'per_layer_token_embd.weight' not found`. Use the same script and write the pair straight into your LM Studio models folder (shown under **My Models**):

```
hf download banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF make_ollama.py --local-dir .
python make_ollama.py Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF-Q4_K_M.gguf \
    engram/Qwen4-35B-A3B-engram-IQ4_NL.gguf_file \
    "YOUR_LM_STUDIO_MODELS_FOLDER/banyohavlusu23/Qwen4-Fable-5-with-engram"
```
It shows up as one model. Keep both files in that folder, and update the llama.cpp runtime in LM Studio if needed (tested with 2.89.0).

## How It Was Trained

```
Qwen4-35B-A3B (BF16 backbone + CPU PLE)
 ├── Attention + GatedDeltaNet + shared_expert ──▶ BF16 LoRA (r=32, α=32) ──▶ FP32 merge ──▶ 7 GGUFs
 ├── MoE routers                               ──▶ frozen
 └── 20.5B PLE engram table                    ──▶ frozen (loaded via --ple)
```
| Parameter | Value | 
|---|---|
| Base model | `Qwen/Qwen4-35B-A3B`(native BF16 backbone, CPU PLE) | 
| Teacher / Dataset | Fable 5 via `DSFFGFG456/fable-5-coding-and-debugging-traces` | 
| Samples | 400 curated trajectories ( `max_seq=4096`, assistant-only loss masking) | 
| Schedule | 1 epoch, `lr=5e-5`, cosine decay, effective batch size 8 (50 optimizer steps) | 
| Loss | `0.6559`→`0.4947` | 
| Merge | Shard-by-shard FP32-accumulated merge into BF16 safetensors | 

## More from This Family

Same base, same recipe, different frontier teachers — see the Qwen4-35B-A3B Frontier Distills collection.


Already downloaded theYou don't need to download it again — it works with every Qwen4-35B-A3B model below, including`--ple`engram table?`Unbound-Lucid`(built to stop agentic coding drift in long sessions).

| Model | Teacher | Focus | 
|---|---|---|
| Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF(this repo) | Fable 5 | Coding & debugging | 
| Qwen4-35B-A3B-DeepSeek-V4.1-Flash-Coding-Distilled-GGUF | DeepSeek-V4.1-Flash | Competitive coding | 
| Qwen4-35B-A3B-GLM-5.2-Coding-Distilled-GGUF | GLM-5.2 | Coding & debugging | 
| Qwen4-35B-A3B-Kimi-K3-Coding-Distilled-GGUF | Kimi K3 | Coding & debugging | 
| Qwen4-35B-A3B-Unbound-Lucid-GGUF | — | Agentic coding grounded in your repo | 

Need something smaller? Check Coder Models: Inkling-2-Mini-Compact-Coder-8GB fits entirely on an 8 GB GPU at 128K context, Obsessive-1.7B is a strict citation-only web researcher, and Qwen3.5-4B-Web-Designer builds complete single-file web pages on a laptop (live gallery).

## Acknowledgements

- Qwen for Qwen4-35B-A3B.
- `DSFFGFG456`for the Fable 5 coding and debugging traces.
- Unsloth for the Qwen4-35B-A3B GGUF backbones and the `IQ4_NL`engram table.
- llama.cpp for Qwen4 and `--ple`support.

## Citation

```
@misc{qwen4_fable5_coding_distill_2026,
  title        = {Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF},
  author       = {Muzaffer Mahi Can (banyohavlusu23)},
  year         = {2026},
  howpublished = {\url{https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF}}
}
```
*Built by  Muzaffer Mahi Can — follow for more local coding & agentic builds on Hugging Face · X (@mahi17939311) · GitHub.*

- Downloads last month
- 791,937

2-bit

3-bit

4-bit

6-bit

8-bit

## Model tree for banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF

Base model

Qwen/Qwen4-35B-A3B
