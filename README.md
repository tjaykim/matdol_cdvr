<p align="center"><img src="docs/images/icon.png" width="96" alt=""></p>

<h1 align="center">matdol code viewer</h1>

<p align="center"><b>See your code as a picture.</b><br>
Block diagrams of Verilog / SystemVerilog designs, and call maps and flowcharts of software projects —
on your own computer, without sending your code anywhere.</p>

<p align="center">
<a href="#download">Download</a> ·
<a href="INSTALL.md">Installation guide</a> ·
<a href="CHANGELOG.md">Changes</a> ·
<a href="https://github.com/tjaykim/matdol_cdvr/issues">Report a problem</a>
</p>

![Block diagram of an RTL design](docs/images/block.png)

## What it does

- **RTL (Verilog / SystemVerilog):** the module hierarchy as block diagrams — ports with their **bus widths**,
  instances, the wires between them (bundled or one line per signal), parameters, clocks and resets. Also FSM
  diagrams, data paths, clock-domain crossings, latency per output, a cycle timeline, DPI-C links, and Markdown
  documents of a module.
- **Software:** C / C++, C#, Python, Go, Java, Kotlin, JavaScript / TypeScript, Rust, Swift and GDScript — functions
  and objects as boxes with their calls, arguments and return values, a **flowchart** of every function, and
  "where is this used / defined".
- **Whole-design map:** every module or function from the top (or `main()`) on one page; repeated parts start
  folded and open with a click.
- **2D and 3D views**, a source pane that follows what you click, jump to definition / references, search.
- **Optional AI:** explain or review the module / function you are looking at — with a model on your own computer
  (set up in a few clicks, also without internet), a cloud API, or an AI agent you already use (Claude Code, Codex).
  Agents can also use the viewer's analysis through its MCP server.

Support for some languages was written from a non-specialist's point of view — a construct may be read the wrong
way or some code may not be parsed correctly. Please [report it](https://github.com/tjaykim/matdol_cdvr/issues).

![The whole-design map](docs/images/map.png)

## Download

Version **0.1.11** — [all releases](https://github.com/tjaykim/matdol_cdvr/releases)

| System | File | |
|---|---|---|
| **Windows 10 / 11** (64-bit) | [**matdol-code-0.1.11-windows-x64-setup.exe**](https://github.com/tjaykim/matdol_cdvr/releases/download/v0.1.11/matdol-code-0.1.11-windows-x64-setup.exe) | installer for your user account — no administrator rights |
| | [matdol-code-0.1.11-windows-x64-portable.zip](https://github.com/tjaykim/matdol_cdvr/releases/download/v0.1.11/matdol-code-0.1.11-windows-x64-portable.zip) | portable: unzip and run |
| **Linux** (x86_64, glibc 2.28+) | [**matdol-code-0.1.11-linux-x86_64.tar.gz**](https://github.com/tjaykim/matdol_cdvr/releases/download/v0.1.11/matdol-code-0.1.11-linux-x86_64.tar.gz) | run in place, or `./install.sh` for your user — no root |
| checksums | [SHA256SUMS.txt](https://github.com/tjaykim/matdol_cdvr/releases/download/v0.1.11/SHA256SUMS.txt) | to check that a download is complete and unchanged |

Each package includes everything — the viewer, its own Python with the analysis engines, and examples. No
separate Python, compiler or internet connection is needed. Step-by-step instructions: **[INSTALL.md](INSTALL.md)**.

The Windows files are not code-signed yet: if SmartScreen warns, click *More info → Run anyway*, or compare the
file with `SHA256SUMS.txt` first (PowerShell: `Get-FileHash <file>`; Linux: `sha256sum -c SHA256SUMS.txt`).

## Quick start

1. Install and start **matdol code viewer**.
2. Click **Open** and choose a folder, a Verilog file list (`.f`), a `.sln`, or source files — or try a built-in
   example from the arrow next to **Open**.
3. Click a box to see its code, double-click to go inside, press **F1** for help and **Ctrl+/** for shortcuts.

## AI (optional)

> ⚠️ **Any AI that is not on your own computer — another server, a cloud API, an AI agent — receives your source
> code.** It can become a path for your code to leave the company: check your organisation's rules before you turn
> one on at work.

AI tab → **⚙ AI setup**:

- **This computer (Ollama)** — one button installs Ollama for your account, downloads a coding model
  (e.g. `qwen2.5-coder:7b`) and connects it. Free; your code stays on your PC.
- **No internet?** On closed networks, bring the Ollama installer and a model (a copied models folder or a `.gguf`
  file) on a USB stick and install them from files — [INSTALL.md 5.4](INSTALL.md#54-pcs-without-internet-access-closed-networks).
- **Other server** — LM Studio, llama.cpp, vLLM, or Ollama on another machine.
- **Cloud API** — OpenAI, the Claude API, Google Gemini or any OpenAI-compatible API with your own key (your code
  is then sent to that provider; the program asks you to confirm).
- **AI agent** — let Claude Code or the Codex CLI answer the AI tab, and/or register the viewer as an **MCP server**
  so the agent can ask for the RTL hierarchy, port widths, module details, call trees and callers while it works on
  your project — [INSTALL.md 5.5](INSTALL.md#55-ai-agents-claude-code-codex-cli).

**Step-by-step guide for every option** — install on Windows / Linux, offline install, servers, accounts and API
keys for OpenAI, Anthropic and Google, Claude Code and Codex sign-in: **[docs/AI_SETUP.md](docs/AI_SETUP.md)**.

![AI setup](docs/images/ai_setup.png)

## Privacy

The program works offline and collects nothing: no telemetry, no update check, no account. It connects only to
the AI server, API or agent you configure, when you press an AI button, and downloads Ollama / a model only when you
ask for it in *AI setup*. Details: [PRIVACY.md](PRIVACY.md).

## License

matdol code viewer is **free for personal and commercial use**, distributed in **binary form only** under the
[license agreement](LICENSE.md). It contains open-source components under their own licenses — see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The example projects shipped with it are MIT-licensed.

It is a visualisation and documentation aid, not a verification tool — check important results against your
simulator, lint and sign-off tools.

## Feedback

Bug reports and ideas are welcome in **[Issues](https://github.com/tjaykim/matdol_cdvr/issues)** — please include the
version (F1), your OS, the language of the code, and the engine log (see
[INSTALL.md → Troubleshooting](INSTALL.md#4-troubleshooting)). Never attach code you are not allowed to share; a small
example that shows the problem is best.

---

<sub>Developed by one person with extensive help from AI tools.<br>
Verilog, SystemVerilog and the other language and product names are trademarks of their respective owners
and are used only to describe compatibility. matdol code viewer is not affiliated with any of them.</sub>
