# NukeTorch - Run Muse Glimmer 1.5 30B (4-bit) at 188.0 tok/s on Apple Silicon

**Meta's Muse Glimmer 1.5 30B on your Mac, at 135 to 264 tokens a second on an M5 Max. 40 coding tasks, 188.0 on average.**

NukeTorch Glimmer Edition 2.0 is a local server for Muse Glimmer 1.5 30B on Apple silicon. It speaks the OpenAI and the Anthropic API, and works with coding agents.

**Our own engine, our own 4-bit weights.** NukeTorch Glimmer runs on an engine written by NukeTorch in C++ and Metal, with a new architecture designed for Apple silicon. Its 4-bit weights are converted by NukeTorch from Meta's original 16-bit model. One download works on every supported Mac.

**Runs on** Apple M4 and M5 Macs. 32 GB of memory minimum, 48 GB recommended. M2 and M3 are not tested.

## Speed

![speed chart](speed.png)

| Average tokens a second | NukeTorch<br>Glimmer Edition 2.0 | Splash<br>1.9.1 | oMLX<br>0.8.9 | Meta's muse-inference<br>0.1.0rc7 |
|---|---:|---:|---:|---:|
| Short coding tasks | **171.1** | 133.5 | 108.4 | 85.2 |
| Fixing code | **201.6** | 153.7 | 123.6 | 72.7 |
| Agent work with tools | **215.7** | 163.8 | 99.6 | 83.4 |
| Long programs | **163.7** | 132.1 | 101.3 | 63.9 |
| **Average of all 40 tasks** | **188.0** | 145.8 | 108.2 | 76.3 |
| Right answers | 120 of 120 | 120 of 120 | 117 of 120 | 119 of 120 |

M5 Max (40-core GPU, 64 GB), one user, thinking on, temperature 1.0, from the first token to the last. Every engine ran the 40 tasks three times. oMLX ran its own oQ4e weights.

**On an M4 Max**

| Average tokens a second | NukeTorch<br>Glimmer Edition 2.0 | Splash<br>1.9.1 | oMLX<br>0.8.9 | Meta's muse-inference<br>0.1.0rc7 |
|---|---:|---:|---:|---:|
| Short coding tasks | **92.0** | 70.4 | 66.5 | 65.5 |
| Fixing code | **98.8** | 86.2 | 78.8 | 57.8 |
| Agent work with tools | **102.5** | 91.8 | 77.1 | 64.4 |
| Long programs | **87.6** | 77.0 | 67.4 | 48.7 |
| **Average of all 40 tasks** | **95.2** | 81.3 | 72.4 | 59.1 |
| Right answers | 79 of 80 | 40 of 40 | 40 of 40 | 40 of 40 |

M4 Max (40-core GPU, 128 GB), the same tasks and settings. NukeTorch ran them twice, the other engines once.

**For the details, read the [full benchmark report](benchmark/glimmer15_30b_M5.pdf):** every task, both Macs and the test conditions. The 40 prompts we used are in a separate file: **[standard_bench_40_prompts.md](benchmark/standard_bench_40_prompts.md)**.

## Start in three steps

**1. Get the weights** (two folders side by side). **NukeTorch Glimmer Edition 2.0 must be used with these weights**, on every Mac.
```
brew install hf
hf download NukeTorch/Muse-Glimmer-1.5-30B-4bit --local-dir Muse-Glimmer-1.5-30B-4bit
hf download NukeTorch/Muse-Glimmer-1.5-30B-4bit-DFlash2 --local-dir Muse-Glimmer-1.5-30B-4bit-DFlash2
```

**2. Get NukeTorch Glimmer Edition:**
```
curl -L https://github.com/NukeTorch/Muse-Glimmer-1.5-30B-4bit/releases/latest/download/NukeTorch-Glimmer-1.5-30B.tar.gz | tar xz
```

**3. Run it:**
```
zsh NukeTorch-Glimmer-1.5-30B/run.zsh Muse-Glimmer-1.5-30B-4bit
```
When it prints `READY`, open http://127.0.0.1:8080 for the chat page, or call the API:
```
curl http://127.0.0.1:8080/v1/chat/completions -H "Content-Type: application/json" -d '{
  "messages": [{"role": "user", "content": "Write a Python function that merges two sorted lists."}]
}'
```

From Python (`python3 -m venv nt && nt/bin/pip install openai`, then run your file with `nt/bin/python`):
```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="local")
answer = client.chat.completions.create(
    model="Muse-Glimmer-1.5-30B",
    messages=[{"role": "user", "content": "Write a Python function that merges two sorted lists."}])
print(answer.choices[0].message.content)
```

## Use it with a coding agent

**Claude Code:**
```
ANTHROPIC_BASE_URL=http://127.0.0.1:8080 ANTHROPIC_AUTH_TOKEN=local ANTHROPIC_MODEL=Muse-Glimmer-1.5-30B claude
```

**OpenCode**, in `opencode.json`:
```json
{
  "provider": {
    "nuketorch": {
      "npm": "@ai-sdk/openai-compatible",
      "options": {"baseURL": "http://127.0.0.1:8080/v1", "apiKey": "local"},
      "models": {"Muse-Glimmer-1.5-30B": {}}
    }
  },
  "model": "nuketorch/Muse-Glimmer-1.5-30B"
}
```

## What it does
- **Text:** chat, code and tool use
- **OpenAI API:** `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/models`
- **Anthropic API:** `/v1/messages`
- **Tool calls**, streaming, and several requests at once
- **Thinking levels:** `reasoning_effort` low, medium, high or xhigh (the default)
- **The model's full context**, up to 1M tokens, as far as your memory allows
- **Remembers earlier prompts:** a long conversation is not read again at every turn
- **Meta's recommended sampling is the default:** temperature 1.0, top_p 0.95, top_k 64
- **Private:** the model runs on your Mac

## Settings

Put options after the model folder: `zsh NukeTorch-Glimmer-1.5-30B/run.zsh Muse-Glimmer-1.5-30B-4bit --max-context 100000`

| Option | What it does |
|---|---|
| `--port 8081` | another port (8080 without it) |
| `--max-context 100000` | tokens in a request, prompt and answer together |
| `--lanes 16` | requests answered at once (8 without it) |
| `--max-memory 40` | does not start when the loaded model needs more GB |

`NukeTorch-Glimmer-1.5-30B/bin/nuketorch-server --help` lists them all. Ctrl-C stops the server.

## What you need
- An Apple M4 or M5 Mac with macOS 27.2 or later. M2 and M3 are not tested.
- 32 GB of memory minimum, 48 GB recommended
- About 16 GB of disk for the weights

## Questions and bugs

Open an issue on this page's GitHub repository.

## Licenses
- **The engine:** the NukeTorch License, Glimmer Edition. Free for personal use, for schools and universities, and for organizations with less than US$10 million in revenue and fewer than 250 people. Others may
  evaluate it for 30 days. The terms are in the download (LICENSE.md).
- **The server and the client library:** Apache License 2.0, source included.
- **The weights:** the NukeTorch License for the Muse Glimmer 1.5 30B 4bit Weights. Free for the same users, and only for use with NukeTorch Glimmer. The terms come with the weights (LICENSE.md). They are made from Meta's Muse Glimmer 1.5 30B and its draft model, which are under the Apache License 2.0 and Meta's Usage Policy.
- **DFlash-2**, the method of the draft model, is by [Inco](https://inco.ai/blog/dflash2).

Commercial license: contact@nuketorch.ai

NukeTorch, Inc. is not affiliated with Meta.

Copyright (c) 2026 NukeTorch, Inc. All rights reserved. Patents pending.
