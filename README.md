# 🤖 AR GPT

![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-black) ![License](https://img.shields.io/badge/License-MIT-green) ![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local-red)


**Your own ChatGPT-style AI chat that runs 100% on your PC.**

No account, no subscription, no tracking — and it works offline. AR GPT is a
clean chat interface powered by a local open model through
[Ollama](https://ollama.com). You choose the model, you set the personality
(system prompt), and your conversations never leave your computer.

## Installation

### Windows
1. Install Ollama from https://ollama.com/download and run the installer.
2. Download this repo: green **Code** button → **Download ZIP**, then extract.
   (Or: `git clone https://github.com/Malik-Ahsan-Riaz/argpt.git`)

### Kali / Linux
1. Install Ollama: `curl -fsSL https://ollama.com/install.sh | sh`
2. Clone: `git clone https://github.com/Malik-Ahsan-Riaz/argpt.git`
2. Download a model:
   ```bash
   ollama pull llama3.2
   ```
3. Open `index.html` in your browser and start chatting.

If the browser blocks the connection, allow local pages to talk to Ollama:
set environment variable `OLLAMA_ORIGINS=*` and restart Ollama.

## Features

- Streaming answers, ChatGPT-style
- Model picker (llama3.2, llama3.1, qwen2.5, mistral, phi3, gemma2 — any
  model you pull with Ollama works)
- Editable system prompt: change the AI's personality, language and style
  (default: replies in Roman Urdu when you write Roman Urdu)
- Conversation memory within the session, clear-chat button
- Fully private: everything runs on localhost

## Which model should I use?

| Model | Size | Good for |
|---|---|---|
| llama3.2 | ~2 GB | Fast, everyday questions, weaker PCs |
| qwen2.5 | ~4.7 GB | Strong coding + multilingual |
| llama3.1 | ~4.7 GB | Better reasoning, general use |
| mistral | ~4.1 GB | Fast and capable |

Bigger models give better answers but need more RAM. Note that every model
has its own built-in limits — a local model is yours to configure, but it
will still refuse clearly harmful/illegal requests, and small models can be
wrong, so verify important answers.

Built by Malik Ahsan Riaz.
