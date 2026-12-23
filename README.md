# NukeTorch - Run Muse Glimmer 1.5 30B (4-bit) at 177.3 tok/s on Apple Silicon

**Meta's Muse Glimmer 1.5 30B on your Mac, at 128 to 275 tokens a second on an M5 Max. 40 coding tasks, 177.3 on average.**

NukeTorch Glimmer Edition 1.1 is a local server for Muse Glimmer 1.5 30B on Apple silicon. It uses Meta's own 4-bit weights as they are, speaks the OpenAI and the Anthropic API, and works with coding agents.

**Our own engine.** We use only Meta's weights. Everything that runs them is written by NukeTorch in C++ and Metal, with a new architecture made for Apple silicon.

## Speed

![speed chart](speed.png)

| Average tokens a second | NukeTorch<br>Glimmer Edition 1.1 | Splash<br>1.9.1 | oMLX<br>0.8.8 | Meta's muse-inference<br>0.1.0rc7 |
|---|---:|---:|---:|---:|
| Short coding tasks | **160.8** | 133.4 | 97.7 | 84.1 |
| Fixing code | **185.4** | 156.5 | 107.0 | 76.1 |
| Agent work with tools | **204.0** | 157.2 | 102.1 | 91.1 |
| Long programs | **159.0** | 131.2 | 90.1 | 64.4 |
| **Average of all 40 tasks** | **177.3** | 144.6 | 99.2 | 78.9 |

Every engine solved every task. M5 Max (40-core GPU, 64 GB), one user, thinking on, temperature 1.0, from the first token to the last. 40 tasks; NukeTorch, Splash and oMLX ran them twice, muse-inference once. oMLX ran its own oQ4e weights.

**On an M4 Max**

| Average tokens a second | NukeTorch<br>Glimmer Edition 1.1 | Splash<br>1.9.1 | oMLX<br>0.8.8 |
|---|---:|---:|---:|
| Short coding tasks | **88.1** | 70.4 | 46.8 |
| Fixing code | **93.6** | 86.2 | 53.6 |
| Agent work with tools | **101.4** | 91.8 | 48.6 |
| Long programs | **85.7** | 77.0 | 47.0 |
| **Average of all 40 tasks** | **92.2** | 81.4 | 49.0 |

M4 Max (40-core GPU, 128 GB), the same tasks and settings.

**[Full benchmark report](benchmark/glimmer15_30b_M5.pdf)** and **[the 40 prompts](benchmark/standard_bench_40_prompts.md)**

## Start in three steps

**1. Get the model** (Meta's files, two folders side by side):
```
brew install hf
hf download meta-models/Muse-Glimmer-1.5-30B-INT4 --local-dir Muse-Glimmer-1.5-30B-INT4
hf download meta-models/Muse-Glimmer-1.5-30B-INT4-assistant --local-dir Muse-Glimmer-1.5-30B-INT4-assistant
```

**2. Get NukeTorch Glimmer Edition:**
```
curl -L https://github.com/NukeTorch/Muse-Glimmer-1.5-30B-INT4/releases/latest/download/NukeTorch-Glimmer-1.5-30B.tar.gz | tar xz
```

**3. Run it:**
```
zsh NukeTorch-Glimmer-1.5-30B/run.zsh Muse-Glimmer-1.5-30B-INT4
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

Put options after the model folder: `zsh NukeTorch-Glimmer-1.5-30B/run.zsh Muse-Glimmer-1.5-30B-INT4 --max-context 100000`

| Option | What it does |
|---|---|
| `--port 8081` | another port (8080 without it) |
| `--max-context 100000` | tokens in a request, prompt and answer together |
| `--lanes 16` | requests answered at once (8 without it) |
| `--max-memory 40` | does not start when the loaded model needs more GB |

`NukeTorch-Glimmer-1.5-30B/bin/nuketorch-server --help` lists them all. Ctrl-C stops the server.

## What you need
- A Mac with Apple silicon and macOS 27.2 or later. Tested on M5 Max and M4 Max.
- 36 GB of memory at least, for short conversations; 48 GB or more recommended
- About 18 GB of disk for the model

## Questions and bugs

Open an issue on this page's GitHub repository.

## Licenses
- **The engine:** the NukeTorch License, Glimmer Edition. Free for personal use, for schools and universities, and for organizations with less than US$10 million in revenue and fewer than 250 people. Others may
  evaluate it for 30 days. See LICENSE.md for the terms.
- **The server and the client library:** Apache License 2.0, source included.
- **Muse Glimmer 1.5** and its draft model are Meta's, under the Apache License 2.0. They are not part of this download.
- **DFlash-2**, the method of the draft model, is by [Inco](https://inco.ai/blog/dflash2).

Commercial license: contact@nuketorch.ai

NukeTorch, Inc. is not affiliated with Meta.

Copyright (c) 2026 NukeTorch, Inc. All rights reserved. Patents pending.
