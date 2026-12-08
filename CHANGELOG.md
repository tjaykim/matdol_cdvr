# Changes

## 0.1.11 — first public release

- **Installers:** Windows per-user installer (no administrator rights) and portable zip; Linux tar.gz with a
  per-user `install.sh` (no root). Every package brings its own Python with the analysis engines — nothing else to
  install, no internet connection needed.
- **Diagrams:** block diagrams of Verilog / SystemVerilog (ports with bus widths, instances, wires, FSM, data paths,
  CDC, latency, cycle timeline, DPI-C), call diagrams and flowcharts of C / C++, C#, Python, Go, Java, Kotlin,
  JavaScript / TypeScript, Rust, Swift and GDScript, 2D and 3D, references and definitions, Markdown documents.
- **Whole-design map:** every module / function from the top on one page; repeated functions and repeated module
  instances start folded (+) and open with a click; right-click to hide or show what a box calls.
- **AI setup:** install Ollama for your account, download a coding model and connect the AI tab with one button;
  or connect another LLM server or an OpenAI-compatible cloud API (with confirmation that code is sent there).
- **AI without internet:** install Ollama from an installer file and import a model from a copied `.ollama/models`
  folder or a `.gguf` file (closed networks: bring them on a USB stick); a failed download points there.
- **AI agents:** Claude Code or the Codex CLI can answer the AI tab (with the agent's own sign-in), and the viewer
  is an **MCP server** for agents — RTL hierarchy with port widths, module details, where a module is used, module
  fact sheets, call trees, callers / callees, open the viewer. One-click registration for Claude Code and Codex.
- **Warnings for AI outside this computer:** the AI setup pages for another server, a cloud API and AI agents say
  that your source code leaves the computer.
- **AI setup guide** ([docs/AI_SETUP.md](docs/AI_SETUP.md)): every option step by step — Ollama on Windows and Linux,
  offline install, model servers, accounts and API keys for OpenAI, Anthropic and Google, Claude Code and Codex.
- The start logo is the first thing in the window: the program loads behind it while the millstone turns.
- Built-in examples for every supported language (RTL, C / C++, C#, Python, Go, Java, Kotlin, JS / TS, Rust,
  Swift, GDScript).
