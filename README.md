# Agent Activity Monitor — Releases

Official signed and Apple-notarized macOS releases for **Agent Activity Monitor** (Apple Silicon · `macOS 14.0+`).

## Install & Upgrade

### Install via Homebrew (Recommended)
```sh
brew install --cask logicphaseco/tap/agent-activity-monitor
```

### Upgrading via Homebrew
```sh
brew update && brew upgrade --cask logicphaseco/tap/agent-activity-monitor
```

### Direct Download
Download the latest **`AgentActivityMonitor-<version>-arm64.dmg`** from [Releases](https://github.com/logicphaseco/agent-activity-monitor-releases/releases/latest) and drag **Agent Activity Monitor** into `/Applications`.

## Code Signing & Verification
Every build is signed with **Developer ID Application: Logic Phase LLC (`4KLCFW9363`)**, notarized by Apple, and auto-updated via **Sparkle 2** EdDSA signatures.
