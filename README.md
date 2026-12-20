# 🤖 AR GPT

![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-black) ![License](https://img.shields.io/badge/License-MIT-green) ![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local-red)


**Your own ChatGPT-style AI chat that runs 100% on your PC.**

No account, no subscription, no tracking — and it works offline. AR GPT is a
clean chat interface powered by a local open model through
[Ollama](https://ollama.com). You choose the model, you set the personality
(system prompt), and your conversations never leave your computer.

## Screenshots

![AR GPT chat interface](docs/gui.png)

Roman Urdu mein bhi baat kar sakte ho, jawab bhi Roman Urdu mein ata hai. Sab kuch tumhare apne PC par chalta hai.

## Installation

AR GPT ke liye do cheezen chahiye: **Ollama** (jo model chalata hai) aur
ye wali `index.html` file. Python ki zaroorat nahi hai.

### Windows

1. [ollama.com/download](https://ollama.com/download) se Ollama install karo.
   Install honay ke baad wo khud background mein chal jata hai.
2. Command Prompt kholo (Start mein `cmd` likho) aur model download karo.
   Pehli dafa taqreeban 2 GB download hoga:

   ```bat
   ollama pull llama3.2
   ```

3. Is page par green **Code** button, phir **Download ZIP**. ZIP extract kar lo.
4. Extract kiye hue folder mein `index.html` double-click karo.
   Browser mein AR GPT khul jayega, model select karke chat shuru kar do.

### Kali / Linux

1. Ollama install karo:

   ```bash
   curl -fsSL https://ollama.com/install.sh | sh
   ```

2. Model download karo:

   ```bash
   ollama pull llama3.2
   ```

3. Project clone karo:

   ```bash
   git clone https://github.com/MalikAhsanRiaz/argpt.git
   cd argpt
   ```

4. `index.html` browser mein kholo aur chat shuru kar do.

### Agar browser connect na kare

Kabhi kabhi browser local page ko Ollama se baat nahi karne deta.
Us surat mein environment variable `OLLAMA_ORIGINS=*` set karke
Ollama restart kar do, phir page refresh karo.

### Usage

- Oopar walay menu se model badal sakte ho, jo model Ollama mein pull
  kiya hoga wo chalega.
- System prompt edit karke AI ki personality aur language badal sakte ho.
  Default mein Roman Urdu likho to jawab bhi Roman Urdu mein ata hai.
- Clear chat button se nayi guftagu shuru ho jati hai.
- Internet band ho tab bhi chalta hai, kyunke model tumhare PC par hai.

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
