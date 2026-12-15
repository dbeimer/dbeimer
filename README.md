<p align="center">
  <img src="assets/cover.svg" alt="Beimer Campos: Eurus, fingerward and Forjandi" width="100%">
</p>

### Hi, I'm Beimer 👋

Backend developer (Python & Node.js) building developer tooling for macOS and a personal voice assistant.

🌐 [dbeimer.github.io](https://dbeimer.github.io) · 💼 [LinkedIn](https://www.linkedin.com/in/beimer/)

### 🎙️ Eurus — local-first voice assistant

Eurus is an open-source voice assistant that runs on your Mac. You talk to it, it listens, answers and gets things done on your machine.

| Repository | What it is |
|---|---|
| [**eurus**](https://github.com/dbeimer/eurus) | The assistant: Python agent (LiveKit Agents) + floating macOS desktop app (Tauri). |
| [**eurus-app**](https://github.com/dbeimer/eurus-app) | Mobile apps. iOS (SwiftUI, LiveKit) is experimental; Android is planned. |

- **Local voice pipeline**: Whisper speech-to-text on Apple Silicon (MLX), local text-to-speech, wake word and barge-in.
- **Any fast LLM**: Claude Haiku by default; OpenAI, OpenRouter or a local Ollama model.
- **Voice-driven coding agents**: starts Claude Code and OpenCode sessions over the [Agent Client Protocol](https://agentclientprotocol.com) and reports back by voice.
- **Canvas, memory and skills**: draws diagrams, remembers across sessions, and any MCP server becomes a tool.
- **On your phone**: talk to Eurus from iOS, with Live Activity and screen sharing.

### 🔐 [fingerward](https://github.com/dbeimer/fingerward)

macOS SSH agent that approves SSH keys stored in your **Bitwarden** vault with **Touch ID**. Keys never touch disk; every signature needs your fingerprint. Written in Swift, installs as a launchd agent and ships as a signed, notarized `.pkg`.

### 🔨 [Forjandi](https://forjandi.com)

The studio where I build AI solutions for businesses: voice and chat agents, automation and custom systems.

### 🎨 [elementary-rofi-theme](https://github.com/dbeimer/elementary-rofi-theme)

A [rofi](https://github.com/davatorium/rofi) launcher theme that matches the elementary OS look. Clone it into `~/.config/rofi/` and point your config at `elementary/elementary.rasi`.

### Tools I use

`Python` `Node.js` `TypeScript` `Swift` `SwiftUI` `Tauri` `LiveKit` `Kafka` `NestJS` `Neovim`
