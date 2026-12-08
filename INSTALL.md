# Installing matdol code viewer

matdol code viewer runs on **Windows 10 / 11 (64-bit)** and **Linux (x86_64)**. Every package contains
everything the program needs — the viewer, its own Python with the analysis engines, and the examples — so
there is **nothing else to install, no administrator / root rights are needed, and no internet connection is
needed** after the download. The optional AI features are set up from inside the program (see [AI](#5-ai-optional)).

| Download | For |
|---|---|
| `matdol-code-<version>-windows-x64-setup.exe` | Windows — installer for your user account |
| `matdol-code-<version>-windows-x64-portable.zip` | Windows — the same files, unzip and run (USB stick, locked-down PCs) |
| `matdol-code-<version>-linux-x86_64.tar.gz` | Linux — run in place, or install for your user with `install.sh` |
| `SHA256SUMS.txt` | checksums of the files above |

Disk space: about 450 MB installed. Memory: 4 GB is enough for the viewer; large designs and the AI models
need more (see [AI](#5-ai-optional)).

---

## 1. Windows

### 1.1 Installer (recommended)

1. Download `matdol-code-<version>-windows-x64-setup.exe`.
2. Double-click it. If Windows SmartScreen says *"Windows protected your PC"*, click **More info → Run anyway**
   (the installer is not code-signed yet; compare its SHA-256 with `SHA256SUMS.txt` if you want to be sure — in
   PowerShell: `Get-FileHash .\matdol-code-<version>-windows-x64-setup.exe`).
3. Choose the language, accept the license, optionally tick **Desktop shortcut**, and click **Install**.
   - No administrator prompt appears: the program goes into `%LOCALAPPDATA%\Programs\matdol-code`
     (you can choose another folder you can write to).
4. Start it from the **Start menu → matdol code viewer**.

**Updating:** run the installer of the new version; it replaces the program files and keeps your settings.
**Uninstalling:** *Settings → Apps → Installed apps → matdol code viewer → Uninstall* (or the *Uninstall* entry
in the Start-menu folder). It asks whether to delete your settings and analysis cache as well.

Silent install (for scripts / IT): `matdol-code-<version>-windows-x64-setup.exe /S` (optional `/D=<folder>` as the
last argument). Silent uninstall: `"%LOCALAPPDATA%\Programs\matdol-code\uninstall.exe" /S`.

### 1.2 Portable zip

1. Download `matdol-code-<version>-windows-x64-portable.zip`.
2. Right-click → **Extract All…** into any folder you can write to (Desktop, Documents, a USB stick).
3. Open the `matdol-code` folder and double-click `matdol_code_viewer.exe`.

To remove it, delete the folder (settings and cache: see [6](#6-where-things-are-stored)).

---

## 2. Linux

Requirements: x86_64, glibc 2.28 or newer (Ubuntu 20.04+, Debian 10+, Fedora, RHEL / Rocky / Alma 8+,
openSUSE Leap 15.3+ …), an X11 or Wayland desktop with OpenGL 3.3 (Mesa is fine).

```sh
tar xzf matdol-code-<version>-linux-x86_64.tar.gz
cd matdol-code-<version>-linux-x86_64
./matdol_code_viewer            # run it right here, or:
./install.sh                    # install for your user (no sudo)
```

`install.sh` copies the program to `~/.local/share/matdol-code/app`, adds the command
`~/.local/bin/matdol-code-viewer`, a menu entry **matdol code viewer** and its icon. Options:
`--prefix <folder>` (install somewhere else), `--no-menu` (no menu entry / icon).
Run the `install.sh` of a new version to update.

Remove it with `~/.local/share/matdol-code/app/uninstall.sh` (add `--all` to also delete settings and the
analysis cache).

Copying a diagram picture to the clipboard uses `wl-copy` (Wayland, package *wl-clipboard*) or `xclip` (X11);
install one of them if *Copy picture* does nothing. Everything else works without them.

---

## 3. First steps

1. Click **Open** and choose a folder, a file list (`.f` / `.F` for Verilog), a `.sln` / project file or
   individual source files. The language is detected from the files; you can change it in the open dialog.
2. The **block diagram** of the top module / `main()` appears. Click a box to see its code; double-click to go
   inside. The tabs above the diagram switch to the **whole-design map**, FSMs, data paths and documents.
3. Press **F1** for help, **Ctrl+/** for all keyboard shortcuts.

The built-in examples (RTL, C / C++, C#, Python, Go, Java, Kotlin, JS / TS, Rust, Swift, GDScript) are under the
arrow next to **Open**; their sources are in the `app/examples` folder of the program.

C / C++ projects: enter the `#define`s your build uses in the open dialog (e.g. `SIM FPGA DATA_W=10`), or keep a
`compile_commands.json` in the project, for the most accurate results.

---

## 4. Troubleshooting

| Symptom | What to do |
|---|---|
| *"No analysis engine found — showing the bundled examples"* | The `app/python` folder is missing or damaged — install / unpack the package again (antivirus software sometimes quarantines files there; allow the program folder). |
| Analysis stops with a message about a file | The message names the file and line; the engine log (below) has the details. Often a missing define (C / C++) or an unsupported language construct — please report it. |
| The window is empty or black (Linux, remote desktop) | Start with `./matdol_code_viewer --rendering-driver opengl3` or update the graphics driver; over SSH use a desktop session (X11 forwarding is slow). |
| Text is too small / too large | Settings (⚙) → *View* → *UI scale* (0 = automatic). |
| Windows: SmartScreen warning | See [1.1](#11-installer-recommended). |
| Behind a proxy (AI setup downloads) | Set `HTTPS_PROXY=http://proxy:port` before starting the program, or use the scripts in [5.3](#53-the-same-with-a-script). |
| No internet at all (closed network) | The viewer works as it is; for the AI see [5.4](#54-pcs-without-internet-access-closed-networks). |

Log of the analysis engine: Windows `%LOCALAPPDATA%\matdol-code\rtl\server.log`, Linux
`~/.local/state/matdol-code/rtl/server.log`. Please attach it and the program version (F1) to an issue report.

---

## 5. AI (optional)

The **AI** tab explains the module or function you are looking at, reviews it, or answers a question about it.
It needs a language model. You choose where it runs in **AI tab → ⚙ AI setup** (also in Settings → AI).
A complete step-by-step guide for every option — including accounts and API keys for the cloud services and the
sign-in of Claude Code and Codex — is in **[AI_SETUP.md](docs/AI_SETUP.md)**. In short:

| Choice | Cost | Your code goes to | Needs |
|---|---|---|---|
| **This computer (Ollama)** — recommended | free | nowhere (stays on this PC) | 8–16 GB memory (more for larger models), ~6 GB disk |
| **Other server** (LM Studio, llama.cpp, vLLM, Ollama on another PC) | free | that server | a running server |
| **Cloud API** (OpenAI, Claude API, Google Gemini, any OpenAI-compatible API) | billed by the provider | the provider's servers | an API key |
| **AI agent** (Claude Code, Codex CLI) — see [5.5](#55-ai-agents-claude-code-codex-cli) | the agent's plan | the agent's provider | the agent installed and signed in |

> ⚠️ **Every choice except the first sends your source code outside this computer.** At work this can become a way
> for company code to leak — check your organisation's rules before you turn on another server, a cloud API or an agent.

### 5.1 One click: Ollama on this computer

1. AI tab → **⚙ AI setup** → page **This computer (Ollama)**.
2. Pick a model:

   | Model | Download | Good for |
   |---|---|---|
   | `qwen2.5-coder:7b` (default) | 4.7 GB | PCs with 16 GB memory |
   | `qwen2.5-coder:1.5b` | 1.0 GB | PCs with 8 GB memory (shorter answers) |
   | `qwen2.5-coder:14b` | 9 GB | 32 GB memory or a 12 GB GPU |
   | `qwen3-coder:30b` | 19 GB | 32 GB+ memory or a 24 GB GPU |
   | *Another model* | — | any name from ollama.com/library |

3. Click **▶ Set it all up**. It
   1. downloads Ollama from its official release page (about 1.5 GB) and installs it **for your account only** —
      Windows: Ollama's own installer into `%LOCALAPPDATA%\Programs\Ollama` (no administrator prompt; Ollama then
      starts with Windows); Linux: unpacked into `~/.local/share/matdol-code/ollama` (no sudo),
   2. starts the Ollama server (`http://127.0.0.1:11434`),
   3. downloads the model (progress bar; can be stopped and resumed later),
   4. connects the AI tab to it.

   Each step also has its own button. If Ollama is already installed or running, the steps that are done are
   skipped. On Linux the program starts the Ollama server again by itself when the AI tab needs it after a restart.
4. Open a design, choose a module, click **Explain module** in the AI tab.

Linux note: unpacking needs `zstd` (preinstalled on most current distributions; otherwise ask your administrator
to install the *zstd* package, or use [5.3](#53-the-same-with-a-script) on a machine that has it).

### 5.2 Other server / cloud API

- **Other server:** page *Other server* → enter its URL, e.g. `http://127.0.0.1:1234/v1` (LM Studio),
  `http://127.0.0.1:8080/v1` (llama.cpp `llama-server`), `http://192.168.0.10:11434` (Ollama on another PC) →
  **Check connection** → pick a model → **Use this server and model**.
- **Cloud API:** page *Cloud API* → choose the provider (OpenAI `https://api.openai.com/v1`, Claude API
  `https://api.anthropic.com/v1`, Google Gemini `https://generativelanguage.googleapis.com/v1beta/openai`, or any
  OpenAI-compatible URL) → paste your API key → **Check connection** → pick a model → tick *"I understand that code
  is sent to this service"* → **Use this API and model**.
  The source code and analysis results of what you ask about are sent to that provider — for work code, check
  your organisation's rules first. The key is stored in the program's settings file in your user folder and is sent only to that
  provider. **Clear AI settings** removes it.

### 5.3 The same with a script

For terminals, remote machines or IT deployment, the program folder contains the same steps as scripts
(Ollama per user, server, model):

- Windows (PowerShell): `powershell -ExecutionPolicy Bypass -File "%LOCALAPPDATA%\Programs\matdol-code\app\tools\install-ollama.ps1" -Model qwen2.5-coder:7b`
- Linux: `~/.local/share/matdol-code/app/app/tools/install-ollama.sh qwen2.5-coder:7b`
  (or `app/tools/install-ollama.sh` in the unpacked package)

Then AI tab → **Check connection**. Manual install of Ollama instead: <https://ollama.com/download>, then
`ollama pull qwen2.5-coder:7b`.

**Removing Ollama:** Windows — *Settings → Apps → Ollama*; Linux — `rm -rf ~/.local/share/matdol-code/ollama`.
Models: `ollama rm <model>`, or delete `~/.ollama` (`%USERPROFILE%\.ollama`).

Licenses: Ollama is MIT-licensed; the models listed above are Apache-2.0. Other models and cloud APIs have their
own terms — you are responsible for following them.

### 5.4 PCs without internet access (closed networks)

The viewer itself never needs the internet. For the AI on a PC that cannot reach the internet, bring the files
from a PC that can (USB stick, a shared drive allowed by your IT rules):

| Bring | Where to get it (on the PC with internet) |
|---|---|
| **Ollama installer** | <https://github.com/ollama/ollama/releases> → latest release → `OllamaSetup.exe` (Windows) or `ollama-linux-amd64.tar.zst` (Linux) |
| **A model — either** | **(a)** install Ollama there too, run `ollama pull qwen2.5-coder:7b`, then copy the whole models folder: `%USERPROFILE%\.ollama\models` (Windows) / `~/.ollama/models` (Linux) — safest between PCs of the same kind (Windows → Windows, Linux → Linux) |
| | **(b)** one `.gguf` model file, e.g. from Hugging Face (`Qwen2.5-Coder-7B-Instruct` GGUF, file `…Q4_K_M.gguf`, about 4.7 GB) |

Then on the PC without internet: AI tab → **⚙ AI setup** → **This computer (Ollama)** → open
**No internet on this PC (offline install)**:

1. **Install Ollama from a file …** → choose `OllamaSetup.exe` / `ollama-linux-amd64.tar.zst`.
2. **Import a models folder …** → choose the copied `models` folder (or the `.ollama` folder that contains it) — it is
   merged into this PC's `.ollama/models`; **or Import a model file (GGUF) …** → choose the `.gguf` file — the program
   runs `ollama create <name>` and the model is named after the file.
3. **2. Start server**, then **4. Connect** (a GGUF import connects by itself).

If a download in *AI setup* fails, the window says so and opens this part by itself.

The same from a terminal: Windows `install-ollama.ps1 -From D:\OllamaSetup.exe -Model -`, Linux
`install-ollama.sh --from /media/usb/ollama-linux-amd64.tar.zst -` (`-` = no model download), then copy the models
folder into `~/.ollama/models` (Windows `%USERPROFILE%\.ollama\models`) or run
`ollama create my-coder -f Modelfile` with a `Modelfile` that contains `FROM /path/to/model.gguf`.

### 5.5 AI agents: Claude Code, Codex CLI

If you already use an AI coding agent, AI setup → page **AI agent** connects it in two ways.

**Before you start:** install the agent as its own documentation describes and sign in once by running `claude` (or
`codex`) in a terminal — the program uses that sign-in and does not handle accounts or keys for the agent. If the
agent is found in your user folder or on `PATH`, **Find / test** shows its version.

**① The agent answers the AI tab.** Choose *Claude Code* or *Codex CLI* (or *Other* — any command that reads the
request on standard input and prints the answer), click **Find / test**, tick the box and click **Use this agent for
the AI tab**. The AI tab's explanations and reviews then come from the agent, with its own sign-in or subscription.
The command lines used:

| Agent | Command (the request goes to standard input) |
|---|---|
| Claude Code | `claude -p --output-format text` |
| Codex CLI | `codex exec --skip-git-repo-check --sandbox read-only -` |

The agent runs in an empty temporary folder, so it does not read your project; the code you ask about is sent to
the agent's provider (Anthropic, OpenAI …) like any request to that agent.

**② The agent uses this program's analysis (MCP).** matdol code viewer includes an MCP server, so an agent working on
your project can ask for the RTL hierarchy with port widths (`rtl_hierarchy`), a module's ports, parameters,
instances, clocks, FSMs and latency (`rtl_module`), where a module is instantiated (`rtl_where_used`), a module's fact
sheet (`rtl_module_doc`), the call tree of a software project (`code_call_tree`), a function's callers and callees
(`code_function`), and open the viewer on a folder (`open_in_viewer`). The analysis runs on your computer; the agent
receives the results as text.

Register it with one click (**Register with Claude Code** / **Register with Codex**), or by hand — the window shows the
exact lines for your installation (**Copy commands**):

```sh
# Claude Code (all projects of this user)
claude mcp add -s user matdol -e PYTHONPATH=<app>/engine-rtl:<app>/engine-py -- <app>/python/bin/python3 -m matdol_rtl mcp
```
```toml
# Codex: ~/.codex/config.toml (Windows: %USERPROFILE%\.codex\config.toml)
[mcp_servers.matdol]
command = '<app>/python/bin/python3'          # Windows: '<app>\python\python.exe'
args = ['-m', 'matdol_rtl', 'mcp']
env = { PYTHONPATH = '<app>/engine-rtl:<app>/engine-py' }   # Windows: ';' between the two
```

`<app>` is the `app` folder of the program (Windows installer: `%LOCALAPPDATA%\Programs\matdol-code\app`, Linux:
`~/.local/share/matdol-code/app/app`). Other MCP clients can start `<app>/tools/matdol-mcp` (Linux) or
`<app>\tools\matdol-mcp.cmd` (Windows), which set this up themselves. Then ask the agent, for example:
*"Use matdol to show the hierarchy of ./rtl and the ports of async_fifo."* Start a new agent session after
registering — agents read their MCP servers when they start (in Claude Code, `/mcp` lists them).

---

## 6. Where things are stored

| What | Windows | Linux |
|---|---|---|
| Program (installer) | `%LOCALAPPDATA%\Programs\matdol-code` | `~/.local/share/matdol-code/app` |
| Settings (incl. an AI API key) | `%APPDATA%\Godot\app_userdata\matdol code viewer` | `~/.local/share/godot/app_userdata/matdol code viewer` |
| Analysis cache, engine log | `%LOCALAPPDATA%\matdol-code\rtl` | `~/.local/state/matdol-code/rtl` |
| Generated documents | `%LOCALAPPDATA%\matdol-code\rtl\docs` | `~/.local/share/matdol-code/rtl/docs` |
| Ollama (AI setup) and models | `%LOCALAPPDATA%\Programs\Ollama`, `%USERPROFILE%\.ollama` | `~/.local/share/matdol-code/ollama`, `~/.ollama` |

The program sends nothing anywhere by itself — see `PRIVACY.txt`.
