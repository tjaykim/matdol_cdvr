# Privacy

matdol code viewer works **entirely on your computer**.

- **No telemetry.** The program does not collect usage statistics, crash reports or identifiers, and has no update check.
- **Your files stay local.** Source files are read from the folders you open. The analysis engine and the viewer talk to each other only through `127.0.0.1` (this computer), protected by a random access token created at every start.
- **No internet access.** The program never opens a connection to the internet by itself. The only outgoing connections are:
  - to the **AI server or API you configure** (default `http://127.0.0.1:11434`, a server on this computer), and only when you press an AI button. If you choose a server on another computer or a **cloud API** in *AI setup*, the source code and analysis results of what you ask about are sent to that server or service — the program asks you to confirm this first. An API key you enter is stored in the viewer settings file below and sent only to that service;
  - to the **AI agent program** you choose in *AI setup* (Claude Code, Codex CLI …): the request goes to that program on this computer, which sends it to its provider under its own terms. As an **MCP server** started by an agent, the program answers the agent's questions with analysis results of files on this computer; it makes no network connection itself;
  - in *AI setup*, when you press its install buttons: the download of Ollama from its official release page (github.com/ollama) and of the model you pick (from the Ollama registry, by the Ollama server). On a PC without internet, the offline install reads only the files you pick;
  - links and the GitHub button you click explicitly in the *Help* window open in your web browser.
- **Stored on your computer** (delete them any time):

| What | Linux | Windows |
|---|---|---|
| Analysis cache (speeds up re-opening) | `~/.local/state/matdol-code/rtl/cache` | `%LOCALAPPDATA%\matdol-code\rtl\cache` |
| Older versions taken from git for comparison | `~/.local/state/matdol-code/rtl/base` | `%LOCALAPPDATA%\matdol-code\rtl\base` |
| Generated documents and drafts | `~/.local/share/matdol-code/rtl/docs` | `%LOCALAPPDATA%\matdol-code\rtl\docs` |
| Viewer settings (including an AI API key, if you entered one) | `~/.local/share/godot/app_userdata/matdol code viewer` | `%APPDATA%\Godot\app_userdata\matdol code viewer` |

| Ollama installed by *AI setup* (Linux) and its models | `~/.local/share/matdol-code/ollama`, `~/.ollama` | `%LOCALAPPDATA%\Programs\Ollama`, `%USERPROFILE%\.ollama` |

Cache files are readable only by your user account (Linux) and the newest 20 are kept.
