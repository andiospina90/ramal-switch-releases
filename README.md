# Ramal Switch

**Ramal Switch** is a fast, native desktop and headless web application for managing **Git worktrees**, local development servers, Docker mounts, and AI-assisted workflows across Windows (including WSL2) and Linux — with zero Node.js dependency.

## Download

Get the latest installers and binaries from the **[Releases](https://github.com/andiospina90/ramal-switch-releases/releases)** page:

- **Windows (Desktop)**: `Ramal Switch_<version>_x64-setup.exe` (NSIS installer) or `.msi`
- **Linux (Desktop)**: `.AppImage` or `.deb`
- **Headless Web Server** (zero WebKit/Node dependency): `ramal-switch-web-windows-x86_64.exe` / `ramal-switch-web-linux-x86_64`

> **Windows SmartScreen note**: Early beta installers are currently unsigned. On first launch, Windows SmartScreen may show *"Windows protected your PC"*. Click **More info → Run anyway** if you downloaded the installer directly from this official Releases page.

## Key Features

- **Native Desktop & Headless Web**: Run as a lightweight Tauri v2 desktop app or serve the same UI locally with `ramal-switch --web` / `ramal-switch-web`.
- **Windows + WSL2 First-Class Support**: Native handling of `\\wsl.localhost\...` paths, WSL symlinks, Docker mounts, and process cleanup.
- **Workspace Tabs**: Navigate multi-repo workspaces cleanly with instant tab switching and optional contextual multi-project branch activation.
- **Base-Branch Sync (`git merge`)**: Periodic read-only check of `main`/`master`, 1-click branch update with conflict file reporting (open in VS Code/Cursor or abort), and safe bulk update with automatic conflict abort.
- **1-Click IDE & Terminal Launchers + Live Git Badges**: Open any worktree in VS Code, Cursor, or Terminal and view clean/dirty and ahead/behind counts.
- **Integrated Documents Viewer**: Browse branch plans, shared workspace docs, and repo Markdown docs directly inside the app.
- **AI-Ready Workflow & Privacy-First Assistant**:
  - Non-destructive workspace scaffolding (`AGENTS.md`, `plans/_template/`, `plans/_archive/`), `.ramal/` sandbox links via `.git/info/exclude`, and 1-click lean branch context copy.
  - Optional local **Ollama** (`qwen2.5-coder:7b`, `qwen2.5-coder:3b`, `phi4-mini`), **BYOK official APIs** (Anthropic, OpenAI, Gemini), or universal **Copy Prompt / Paste JSON**.
  - Strict privacy: never reads `.env*`, private keys, or credentials, and automatically redacts inline secrets before generating any prompt.
- **Launch at Login**: Optional toggle to start Ramal Switch automatically with Windows/Linux.

## Feedback & Bug Reports

Please open an issue in the **[Issues](https://github.com/andiospina90/ramal-switch-releases/issues)** tab with your OS, Ramal Switch version, and steps to reproduce.

## License

Ramal Switch is distributed as **Freeware** (free to download and use; source code is proprietary and all rights are reserved). See `LICENSE` for details.
