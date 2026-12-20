# 🤖 AR GPT

![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-black) ![License](https://img.shields.io/badge/License-MIT-green) ![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local-red)


**Your own ChatGPT-style AI chat that runs 100% on your PC.**

No account, no subscription, no tracking — model download ho jaye to phir
internet ke baghair bhi chalta hai. AR GPT is a
clean chat interface powered by a local open model through
[Ollama](https://ollama.com). You choose the model, you set the personality
(system prompt), and your conversations never leave your computer.

## Screenshots

![AR GPT chat interface](docs/gui.png)

Page khulte hi ye screen ati hai. Model oopar se select karo, sawal likho, jawab streaming mein ata hai. Roman Urdu mein likho to jawab bhi Roman Urdu mein ata hai.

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

Pehle check karo Ollama chal raha hai ya nahi: browser mein
`http://localhost:11434` kholo, "Ollama is running" ana chahiye. Na aye to
Ollama app dobara kholo, ya terminal mein `ollama serve` chalao.
`ollama list` se pata chalega konsa model download hai.

`index.html` ko file se kholne par aam tor par koi extra setting nahi
chahiye, Ollama `file://` pages ko pehle se ijazat deta hai. Phir bhi
browser block kare to `OLLAMA_ORIGINS` set karke Ollama restart karo:

- **Windows:** system tray se Ollama band karo (Quit). Start mein
  "environment variables" likho, **Edit environment variables for your
  account** kholo, naya variable banao: naam `OLLAMA_ORIGINS`, value `*`.
  Phir Ollama dobara kholo aur page refresh karo.
- **Kali / Linux:** ya to ek dafa terminal se chalao
  `OLLAMA_ORIGINS="*" ollama serve`, ya service ke liye
  `sudo systemctl edit ollama` mein ye line add karo:
  `Environment="OLLAMA_ORIGINS=*"`, phir
  `sudo systemctl daemon-reload && sudo systemctl restart ollama`.

Note: `*` ka matlab hai har website tumhare local Ollama se baat kar sakti
hai. Kaam ho jaye to ye setting hata dena behtar hai.

### Usage

- Oopar walay menu mein wo models atay hain jo Ollama mein pull kiye
  hue hain (page khulte hi list khud load ho jati hai). Ollama band ho to
  menu mein aam models ke naam nazar ayengay, lekin chat tabhi chalegi jab
  Ollama chal raha ho aur wo model download ho.
- System prompt edit karke AI ki personality aur language badal sakte ho.
  Default mein Roman Urdu likho to jawab bhi Roman Urdu mein ata hai.
- Clear chat button se nayi guftagu shuru ho jati hai.
- Model ek dafa download ho jaye to internet band ho tab bhi chalta hai,
  kyunke model tumhare PC par hai. Download ke liye internet chahiye.

## Features

- Streaming answers, ChatGPT-style
- Model picker jo Ollama se tumhare pull kiye hue models ki list khud
  le ata hai (`/api/tags`), koi bhi pull kiya hua model chalega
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
