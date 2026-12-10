# Agent Activity Monitor

**[Agent Activity Monitor](https://agentactivity.app/)** is a native macOS activity monitor and wayfinder for AI coding agents on Apple Silicon (`macOS 14.0+`). See which Claude Code, Codex, Antigravity, Gemini CLI, and Cursor sessions are active, waiting for input, idle, or dormant, check real memory totals across each agent and its helpers, and jump straight back to the right terminal pane or desktop chat in one click.

- Website: [agentactivity.app](https://agentactivity.app/)
- Free vs. Pro: [agentactivity.app/pricing/](https://agentactivity.app/pricing/)
- Setup Guide: [agentactivity.app/support/](https://agentactivity.app/support/)
- FAQ: [agentactivity.app/faq/](https://agentactivity.app/faq/)

## What It Does

- **Live Agent Sessions (`⌘1`)**: Identifies opaque versioned processes (like `2.1.332` and `zsh`) by project, Git branch, active model, CPU, and rolled-up memory across spawned build tools, language servers, and MCP helpers.
- **1-Click Focus (`⌘L`)**: Jump straight to live panes and windows in Rex, Herdr, Ghostty, iTerm2, Warp, tmux, Terminal, VS Code, Cursor, Claude Desktop, and Codex Desktop.
- **Floating Mini Activity (`⇧⌘A`) & Privacy Mode (`⇧⌘X`)**: Keep a compact always-on-top status window beside your editor, and mask repo names, branches, and paths in one keystroke for screenshares.
- **Safe Stop**: Checks for active builds and Git locks before sending a clean shutdown signal and copying a 1-click resume command.
- **Projects & Work History (`⌘2`, Pro)**: Passively surfaces recent repos, nested Git worktrees, and past sessions so you can jump back to where you were without manual project tracking.
- **Process Security Audit (`⌘3`, Pro)**: Flags unsigned background processes, unexpected startup items, background network connections, and short-lived background scripts.
- **On-Demand Cleanup (Pro)**: Review dormant sessions and reclaim RAM only after you confirm. Agent Activity Monitor never stops processes or deletes files automatically.
- **Session Export & Recovery (`⇧⌘E`, Pro)**: Export JSON and Markdown recovery sheets plus 30 rolling local auto-saves.

## Free vs. Pro

- **Free**: Live Sessions table, 1-click pane and desktop focus, model detection, Menu Bar status, Floating Mini Activity, Privacy Mode, and Safe Stop.
- **3-Day Local Trial**: Try Projects (`⌘2`), Mini Projects (`⇧⌘P`), Process Security Audit (`⌘3`), and Batch Dormant Cleanup locally with no account or credit card.
- **Pro ($29 one-time, up to 2 Macs)**: Permanent access to all Pro features (including Session Export & Recovery) plus 1 year of updates. See [agentactivity.app/pricing/](https://agentactivity.app/pricing/).

## Install & Upgrade

### Homebrew (Recommended)
```sh
brew install --cask logicphaseco/tap/agent-activity-monitor
```

### Upgrade via Homebrew
```sh
brew update && brew upgrade --cask logicphaseco/tap/agent-activity-monitor
```

### Direct Download
Download the latest signed **`AgentActivityMonitor-<version>-arm64.dmg`** from [agentactivity.app/download/](https://agentactivity.app/download/) or [GitHub Releases](https://github.com/logicphaseco/agent-activity-monitor-releases/releases/latest) and drag **Agent Activity Monitor** into `/Applications`.

## Privacy, Signing & Verification

- **Local-only workspace data**: Your prompts, transcripts, Git branches, and local paths never leave your Mac. Read the [Privacy Policy](https://agentactivity.app/privacy/) and [Terms of Service](https://agentactivity.app/terms/).
- **Signed & Notarized**: Every build is signed with **Developer ID Application: Logic Phase LLC (`4KLCFW9363`)**, notarized by Apple, and auto-updated via **Sparkle 2** EdDSA signatures.

## Bug Reports & Support

Open an issue in [Issues](https://github.com/logicphaseco/agent-activity-monitor-releases/issues) or visit [agentactivity.app/support/](https://agentactivity.app/support/).
