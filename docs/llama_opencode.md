# llama.cpp + opencode: Local AI Coding Assistant

This guide walks through building `llama.cpp` from source, running its OpenAI-compatible server, and wiring it up to [opencode](https://opencode.ai) for a fully local coding assistant.

---

## Prerequisites

- macOS (Apple Silicon)
- xcode cli tools installed (if not, run `xcode-select --install`)
- Git

### macOS – install build tools

```bash
brew install cmake
```

---

## 1. Checkout llama.cpp

```bash
git clone https://github.com/ggml-org/llama.cpp.git
cd llama.cpp
```

## 2. Build llama.cpp

### macOS (Metal – recommended for Apple Silicon)

```bash
cmake -B build -DGGML_METAL=ON
cmake --build build --config Release -j$(sysctl -n hw.logicalcpu)
```

Compiled binaries land in `build/bin/`.

---

## 3. Download a model

llama.cpp uses **GGUF** format. [Hugging Face](https://huggingface.co) hosts many ready-to-use GGUF files.

A good starting point is Qwen3.5-9B model:

https://huggingface.co/unsloth/Qwen3.5-9B-GGUF?show_file_info=Qwen3.5-9B-UD-Q4_K_XL.gguf

Or Gemma4-12B:

https://huggingface.co/unsloth/gemma-4-12b-it-GGUF?show_file_info=gemma-4-12b-it-UD-Q4_K_XL.gguf

You can download directly with `curl`/`wget` from the model's Hugging Face page and copy to `models` subfoler in `llama.cpp`.

---

## 4. Run the llama.cpp server

`llama-server` exposes an OpenAI-compatible HTTP API (`/v1/chat/completions`, `/v1/models`, etc.).

```bash
./build/bin/llama-server \
  --model ./models/Qwen3.5-9B-UD-Q4_K_XL.gguf \
  --host 127.0.0.1 \
  --port 8080 \
  --ctx-size 8192 \
  --n-gpu-layers 999       # offload all layers to GPU
```

Verify it is running:

```bash
curl http://127.0.0.1:8080/v1/models | jq .
```

## 5. Install and configure opencode

```
brew install opencode
```
### Global config – point opencode at the local server

add following config to `~/.config/opencode/config.json`

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "llama.cpp": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "llama-server (local)",
      "options": {
        "baseURL": "http://127.0.0.1:8080/v1"
      },
      "models": {
        "Qwen3.5-9B-UD-Q4_K_XL": {
          "name": "Qwen3.5-9B-UD-Q4_K_XL (local)",
          "modalities": { "input": ["image", "text"], "output": ["text"] },
          "limit": {
          "context":10240,  
	      "output": 32768
          }
        }
      }
    }
  }
}

```

### Launch opencode

```bash
opencode path_to_project
```

opencode will connect to the llama-server at `http://127.0.0.1:8080` and use the model you specified.

press `ctrl+p` to go to menu, and chose select model - select "local llm"

