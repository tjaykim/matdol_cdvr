# AI setup guide — matdol code viewer

The **AI** tab explains the module or function you are looking at, reviews it, writes a module document, or
answers a question about it. It needs a language model. This guide shows, step by step, every way to connect one:

| | Where the model runs | Cost | Your code goes to | Section |
|---|---|---|---|---|
| **A** | **This computer — Ollama** (recommended) | free | nowhere | [1](#1-this-computer--ollama) |
| **B** | **A server on your network** — LM Studio, llama.cpp, vLLM, Ollama on another PC | free | that server | [2](#2-a-server-on-your-network) |
| **C** | **A cloud API** — OpenAI, Claude API (Anthropic), Google Gemini, other OpenAI-compatible APIs | pay per use | the provider | [3](#3-a-cloud-api-account-and-api-key) |
| **D** | **An AI agent** — Claude Code, Codex CLI (your existing subscription) | the agent's plan | the agent's provider | [4](#4-an-ai-agent-claude-code-codex-cli) |

> ⚠️ **B, C and D send the source code you ask about outside this computer.** At work this can become a way for
> company code to leak. Check your organisation's rules before you use them for work code. With **A** nothing leaves
> the computer.

Which one? If your PC has 16 GB of memory or more, start with **A** — it is free and private. Choose **C** or **D** for
better answers when your rules allow it, or **B** when a colleague already runs a model server.

**Where the settings are:** AI tab → **⚙ AI setup** (also *Settings → AI → AI setup (install Ollama, models, cloud
API) …*). The line at the top of the window shows the current setting. The window has four pages: *This computer
(Ollama)*, *Other server*, *Cloud API*, *AI agent*. To go back to the automatic setting (Ollama on this computer),
use **Clear AI settings** on the *Cloud API* page.

---

## 1. This computer — Ollama

[Ollama](https://ollama.com) runs open models on your own PC. The program installs it **for your account only** — no
administrator rights.

**You need:** 8 GB of memory at least (16 GB recommended), 2–20 GB of disk space depending on the model, and an
internet connection for the first download (without internet, see [1.6](#16-no-internet-closed-networks)).

### 1.1 Windows — one click

1. Start matdol code viewer → **AI** tab → **⚙ AI setup** → page **This computer (Ollama)**.
2. Choose a **Model** ([1.3](#13-which-model)). If unsure, keep `qwen2.5-coder:7b`.
3. Click **▶ Set it all up (install → start server → download model → connect)**. The window then:
   1. downloads Ollama's official installer (`OllamaSetup.exe`, about 1.5 GB) and installs it into
      `%LOCALAPPDATA%\Programs\Ollama` — no administrator prompt; Ollama starts with Windows from then on,
   2. starts the Ollama server at `http://127.0.0.1:11434`,
   3. downloads the model (progress bar; **Stop** pauses it, pressing the button again resumes it),
   4. connects the AI tab — the log at the bottom says *"Connected — the AI tab uses … with the model …"*.
4. Close the window, open a design, pick a module or function and click **Explain module** in the AI tab.

Each step also has its own button (**1. Install Ollama**, **2. Start server**, **3. Download model**, **4. Connect**);
**Check again** refreshes the status line (*Ollama: installed · server running · models: …*). Steps that are already
done are skipped.

### 1.2 Linux — one click

Same as Windows. Differences:

- Ollama is unpacked into `~/.local/share/matdol-code/ollama` (no `sudo`). This needs the `zstd` tool — most current
  distributions have it; if not, ask your administrator for the *zstd* package or use [1.5](#15-from-a-terminal-script).
- Ollama does not start with the system. When the AI tab needs it after a restart, the program starts the server
  by itself.

### 1.3 Which model?

| Model | Download | For |
|---|---|---|
| `qwen2.5-coder:7b` (default) | 4.7 GB | PCs with 16 GB memory |
| `qwen2.5-coder:1.5b` | 1.0 GB | PCs with 8 GB memory — fast, shorter and less accurate answers |
| `qwen2.5-coder:14b` | 9 GB | 32 GB memory or a graphics card with 12 GB |
| `qwen3-coder:30b` | 19 GB | 32 GB memory or more, or a graphics card with 24 GB |
| *Another model (type its name)* | — | any name from <https://ollama.com/library>, e.g. `llama3.1:8b` |

All four listed models are Apache-2.0 licensed. Ollama uses an NVIDIA or AMD graphics card by itself when one is
available; on the processor alone answers take tens of seconds. You can download several models and switch by
choosing another one and clicking **4. Connect**.

### 1.4 Ollama is already installed

If you installed Ollama yourself (from <https://ollama.com/download> or with a package manager), the status line shows
*installed* / *server running*. Choose the model and click **▶ Set it all up** — installing is skipped and only the
missing steps run. A server on a different port: use the *Other server* page with its URL ([2.2](#22-connect-the-viewer)).

### 1.5 From a terminal (script)

The program folder has the same steps as a script — useful on remote machines or for IT deployment:

- **Windows** (PowerShell):
  `powershell -ExecutionPolicy Bypass -File "%LOCALAPPDATA%\Programs\matdol-code\app\tools\install-ollama.ps1" -Model qwen2.5-coder:7b`
  (portable zip: `app\tools\install-ollama.ps1` in the unpacked folder)
- **Linux:** `~/.local/share/matdol-code/app/app/tools/install-ollama.sh qwen2.5-coder:7b`
  (unpacked package: `app/tools/install-ollama.sh`)

Then in the program: AI tab → **Check connection**.

### 1.6 No internet (closed networks)

The viewer itself never needs the internet. For the AI, bring two things from a PC that has internet access (on a
USB stick or a shared drive that your IT rules allow):

| Bring | Get it on the PC with internet |
|---|---|
| **Ollama installer** | <https://github.com/ollama/ollama/releases> → latest release → **Windows:** `OllamaSetup.exe`, **Linux:** `ollama-linux-amd64.tar.zst` |
| **A model** — either **(a)** | install Ollama there as well, run `ollama pull qwen2.5-coder:7b`, then copy the whole folder `%USERPROFILE%\.ollama\models` (Windows) or `~/.ollama/models` (Linux). Safest between PCs of the same kind. |
| or **(b)** | one `.gguf` model file, e.g. from Hugging Face: search *Qwen2.5-Coder-7B-Instruct GGUF* and take the `…Q4_K_M.gguf` file (about 4.7 GB) |

On the PC without internet:

1. AI tab → **⚙ AI setup** → **This computer (Ollama)** → open **▸ No internet on this PC (offline install)**.
2. **Install Ollama from a file …** → choose `OllamaSetup.exe` (Windows) or `ollama-linux-amd64.tar.zst` (Linux).
3. Bring in the model:
   - **(a)** **Import a models folder …** → choose the copied `models` folder (or the `.ollama` folder that contains
     it). It is merged into this PC's `.ollama/models`. Then click **Check again** — the model appears in the status line.
   - **(b)** **Import a model file (GGUF) …** → choose the `.gguf` file. The program runs `ollama create` and names the
     model after the file (e.g. `qwen2.5-coder-7b-instruct-q4_k_m`).
4. **2. Start server** (if it is not running), choose the model in **Model** (for (a): *Another model* and its name)
   and click **4. Connect**. A GGUF import connects by itself.

If a download in the window fails, the log says so and this part opens by itself.

From a terminal instead: Windows `install-ollama.ps1 -From D:\OllamaSetup.exe -Model -`, Linux
`install-ollama.sh --from /media/usb/ollama-linux-amd64.tar.zst -` (`-` = no model download); then copy the models
folder, or run `ollama create my-coder -f Modelfile` with a file `Modelfile` containing `FROM /path/to/model.gguf`.

### 1.7 If it does not work

| Message or symptom | What to do |
|---|---|
| *Download failed … check the internet / proxy connection* | Behind a proxy (at work, for example): set the `HTTPS_PROXY` environment variable (e.g. `http://proxy.example:8080`) before starting the program, or use [1.6](#16-no-internet-closed-networks). |
| *The server did not answer within 60 seconds* | Click **Check again**. On Windows, look for the Ollama icon in the notification area; start *Ollama* from the Start menu if needed. |
| Port 11434 already in use | Another Ollama is running — that is fine; click **Check again**. |
| Answers are very slow | Choose a smaller model (`qwen2.5-coder:1.5b`), or use a PC with a graphics card. |
| *The model was not downloaded* | Not enough disk space, or the connection dropped — free space and click **3. Download model** again (it resumes). |

### 1.8 Removing it

- Models: `ollama rm <model>` in a terminal, or delete `%USERPROFILE%\.ollama` (Windows) / `~/.ollama` (Linux).
- Ollama: Windows — *Settings → Apps → Ollama → Uninstall*; Linux — `rm -rf ~/.local/share/matdol-code/ollama`.

---

## 2. A server on your network

Use a model server that already runs — on this PC with a different program, or on another PC (for example a
workstation with a large graphics card). The viewer talks to any server with an **OpenAI-compatible** API
(`…/v1/models`, `…/v1/chat/completions`) or to Ollama directly.

### 2.1 Start the server (on the server PC)

| Server | How to start it | Address for the viewer |
|---|---|---|
| **LM Studio** | Download a model → *Developer* tab → start the server; turn on *Serve on Local Network* if other PCs should reach it | `http://<server>:1234/v1` |
| **llama.cpp** | `llama-server -m model.gguf --host 0.0.0.0 --port 8080` | `http://<server>:8080/v1` |
| **vLLM** | `vllm serve <model> --host 0.0.0.0 --port 8000` | `http://<server>:8000/v1` |
| **Ollama on another PC** | Set the environment variable `OLLAMA_HOST=0.0.0.0` on that PC and restart Ollama | `http://<server>:11434` |

`<server>` is that PC's name or IP address (`127.0.0.1` for this PC). The server PC's firewall must allow the port.
Only open a server to the network if your rules allow it — anyone who can reach it can use it.

### 2.2 Connect the viewer

1. AI tab → **⚙ AI setup** → page **Other server**.
2. Type the address, e.g. `http://192.168.0.10:11434` or `http://127.0.0.1:1234/v1`.
3. Click **Check connection** — the log shows *"Connected: … — N models"* and the list fills.
4. Choose the model → **Use this server and model**.

If it fails: check that the server runs (open the address + `/models` in a browser, e.g.
`http://127.0.0.1:1234/v1/models`), that the port and the firewall are right, and that `/v1` is in the address for
OpenAI-compatible servers.

---

## 3. A cloud API (account and API key)

You need an account with the provider, a payment method for most of them, and an **API key** — a secret string that
lets the program use your account. Usage is billed by the provider to that account.

> **A chat subscription is not an API key.** ChatGPT Plus / Pro or Claude Pro / Max subscriptions do not pay for
> API use — API billing is separate (prepaid credits or a billing account). To use a subscription, connect its
> agent instead ([4](#4-an-ai-agent-claude-code-codex-cli)).

The steps on the provider's website change from time to time; the names below were current in December 2026.

### 3.1 OpenAI

1. Sign in at <https://platform.openai.com> (a ChatGPT login works; the API account is separate from the subscription).
2. **Billing:** *Settings → Billing* → add a payment method and buy credits (new accounts are prepaid). You can turn
   off *auto-reload* to keep a fixed budget.
3. **Key:** *API keys* (<https://platform.openai.com/api-keys>) → **Create new secret key** → copy it. It is shown only
   once.
4. In the viewer: **⚙ AI setup** → **Cloud API** → provider **OpenAI** (address `https://api.openai.com/v1`) → paste
   the key into **API key** → **Check connection** → choose a model → tick *"I understand that code is sent to this
   service and want to use it"* → **Use this API and model**.

### 3.2 Claude API (Anthropic)

1. Sign in at <https://platform.claude.com> (the Claude Console).
2. **Billing:** add a payment method and buy credits.
3. **Key:** *Settings → API keys* (<https://platform.claude.com/settings/keys>) → create a key **in a workspace** → copy it.
   Use a workspace key: personal or service-account keys that are not tied to a workspace need an extra header that
   this program does not send.
4. In the viewer: **Cloud API** → provider **Claude API (Anthropic)** (address `https://api.anthropic.com/v1`) → paste the
   key → **Check connection** → choose a model → tick the box → **Use this API and model**.

The viewer uses Anthropic's OpenAI-compatible endpoint.

### 3.3 Google Gemini

1. Sign in at <https://aistudio.google.com> with a Google account.
2. **Key:** *Get API key* → create a key (it belongs to a Google Cloud project) → copy it.
3. **Billing — important for work code:** without a billing account on that project, the key uses Google's *unpaid*
   tier, and Google's terms allow it to use what you send to improve its products. Link a billing account to the project
   before you send code you must keep private. Read the current *Gemini API Additional Terms of Service*.
4. In the viewer: **Cloud API** → provider **Google Gemini** (address
   `https://generativelanguage.googleapis.com/v1beta/openai`) → paste the key → **Check connection** → choose a model →
   tick the box → **Use this API and model**.

### 3.4 Other OpenAI-compatible services

Any service that documents an OpenAI-compatible endpoint works: choose **Other (OpenAI-compatible)**, type its base
address (usually ending in `/v1`), paste its key, then **Check connection** and continue as above.

### 3.5 Good to know

- **The key** is stored in the program's settings file in your user folder and is sent only to that provider.
  **Clear AI settings** (on the *Cloud API* page) removes it. If a key may have leaked, delete it on the provider's
  website and create a new one.
- **Costs:** each request sends the code of the module or function you ask about plus some analysis, typically a few
  thousand tokens. Set a spending limit in the provider's console.
- **Data use** differs between providers and plans — read the provider's terms for your plan.
- **Behind a proxy:** set `HTTPS_PROXY` (e.g. `http://proxy.example:8080`) before starting the program.
- **Error messages:** `HTTP 401` — wrong key; `HTTP 429` or a billing error — no credits left or a rate limit;
  *no answer* — no internet, or a proxy is needed.

---

## 4. An AI agent (Claude Code, Codex CLI)

If you already pay for Claude (Pro, Max, Team, Enterprise) or ChatGPT (Plus, Pro, Business, Edu, Enterprise), their
coding agents can answer the AI tab with **that subscription** — no API key. You install the agent and sign in once in
a terminal; the program uses that sign-in and never sees your password or keys.

### 4.1 Install and sign in to Claude Code

1. Install (open a **new** terminal afterwards):
   - **Windows PowerShell:** `irm https://claude.ai/install.ps1 | iex`
   - **Windows CMD:** `curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd`
   - **Linux:** `curl -fsSL https://claude.ai/install.sh | bash`
   - or `winget install Anthropic.ClaudeCode` (Windows)

   On Windows, [Git for Windows](https://git-scm.com/downloads/win) is recommended.
2. Check: `claude --version` prints a version number.
3. Sign in: run `claude` once and follow the login prompt (a Claude subscription, or a Claude Console account billed
   per use). Then type `/exit`.

Official instructions: <https://code.claude.com/docs/en/overview>

### 4.2 Install and sign in to Codex CLI

1. Install (open a **new** terminal afterwards):
   - **Windows PowerShell:** `powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"`
   - **Linux:** `curl -fsSL https://chatgpt.com/codex/install.sh | sh`
   - or, with Node.js: `npm install -g @openai/codex`
2. Check: `codex --version`.
3. Sign in: run `codex` once and choose **Sign in with ChatGPT** (uses your ChatGPT plan) or an API key (billed to
   the OpenAI API account). Then quit.

Official instructions: <https://developers.openai.com/codex>

### 4.3 Let the agent answer the AI tab

1. **⚙ AI setup** → page **AI agent** → part **① Let the agent answer the AI tab (explanations, reviews)**.
2. Choose **Claude Code** or **Codex CLI** (or **Other** — any command that reads the request on standard input and
   prints the answer).
3. Click **Find / test** — the log shows *"Found: … (version)"*. If it says *"… was not found — install the agent and
   sign in first"*, see [4.5](#45-if-it-does-not-work).
4. Tick *"I understand that code is sent to this agent's service and want to use it"* → **Use this agent for the AI tab**.

The program runs the agent in an empty temporary folder (`claude -p --output-format text`, or
`codex exec --skip-git-repo-check --sandbox read-only -`), so it does not read or change your project files. The
code you ask about is sent to the agent's provider like any other request to that agent. Agents take a little longer
to answer than a direct API.

### 4.4 Let the agent use this program's analysis (MCP)

The viewer is also an **MCP server**: while you work with Claude Code or Codex on your own project, the agent can ask
the viewer for the RTL hierarchy with port widths, a module's ports, parameters, instances, clocks, FSMs and latency,
where a module is used, a module fact sheet, the call tree of a software project, a function's callers and callees,
and it can open the viewer on a folder. The analysis runs on your computer.

1. **⚙ AI setup** → **AI agent** → part **② Let the agent use this program's analysis (MCP server)**.
2. Click **Register with Claude Code** (runs `claude mcp add -s user matdol …`) or **Register with Codex** (adds a
   `[mcp_servers.matdol]` section to `~/.codex/config.toml`; the old file is kept as `.bak`).
   **Copy commands** puts the exact lines for your installation on the clipboard, to run them by hand.
3. Start a **new** agent session — agents read their MCP servers when they start. In Claude Code, `/mcp` lists *matdol*.
4. Ask, for example: *"Use matdol to show the hierarchy of ./rtl and the ports of async_fifo."*

Other MCP clients can start `<app>/tools/matdol-mcp` (Linux) or `<app>\tools\matdol-mcp.cmd` (Windows) — see
[INSTALL.md](../INSTALL.md) section 5.5.

### 4.5 If it does not work

| Symptom | What to do |
|---|---|
| *… was not found* | Open a new terminal and run `claude --version` / `codex --version`. If that works, restart matdol code viewer. The program looks in `~/.local/bin`, `%USERPROFILE%\.local\bin`, `%APPDATA%\npm` and on `PATH`; for an unusual location choose **Other** and type the full path. |
| The answer asks you to log in, or stays empty | Run `claude` / `codex` once in a terminal and sign in again. |
| *Could not register* | Click **Copy commands** and run them in a terminal — the error is shown there. |
| The agent does not list *matdol* | Start a new agent session; check `claude mcp list` or the `[mcp_servers.matdol]` section in `~/.codex/config.toml`. |

---

## 5. What is sent, and where

| Setting | What leaves this computer |
|---|---|
| This computer (Ollama) | nothing |
| Other server | the code of what you ask about and the analysis of it → that server |
| Cloud API | the same → the provider; your API key → the provider |
| AI agent (AI tab) | the same → the agent's provider, through the agent |
| AI agent (MCP) | analysis results the agent asks for → the agent's provider, through the agent |

The program itself never sends anything on its own: no telemetry, no update checks. Downloads (Ollama, models) happen
only when you press the buttons. See [PRIVACY.md](../PRIVACY.md).
