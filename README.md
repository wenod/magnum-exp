# Magnum

Magnum is an agentic development environment (ADE): a native desktop app, written in Rust, for running coding agents on your own machines. It runs Claude Code, Codex, GitHub Copilot, OpenCode, Pi and Antigravity on the plans or API keys you already have, on this computer and on machines you reach over SSH.

Website: [magnumade.com](https://magnumade.com) · Guide: [magnumade.com/guide](https://magnumade.com/guide/) · Changelog: [magnumade.com/changelog](https://magnumade.com/changelog/) · Discord: [discord.gg/T8DbeK5w3](https://discord.gg/T8DbeK5w3)

This repository holds Magnum's releases. Development happens in a private repository.

## What it does

- **Sessions**: an agent works on a task in a session; the sidebar shows every session and whether it needs you. Approvals sit above the message box (`⌘↩` allow, `⌘⌫` deny).
- **Machines**: projects on this computer, SSH hosts, Docker Sandboxes, OrbStack and cloud machines, each with live CPU, memory and disk, installed agents, terminal and files.
- **Swarm**: a lead session splits a task among workers in their own worktrees and machines; Lead, Workers and Advisor models can come from different agents.
- **Factory**: a line defined in your repository (`.magnum/automations/*.toml`) takes an issue from GitHub, Linear or Slack to a pull request: spec, build, your CI, review by a second model, PR, rework.
- **Workspaces and Teams**: goals, context, repositories, machines, tools and guardrails in one workspace; share it and live sessions with teammates, end-to-end encrypted.
- **Safety and control**: OS sandboxing, Open / Guarded / Strict presets, spend caps, plan-window reserves, audit log, OpenTelemetry export.
- **iPhone companion**: pair from the first-launch screen (App Store or TestFlight).

## Install

**macOS** (Apple silicon):

```bash
curl -fsSL https://magnumade.com/macos/install.sh | bash
```

Puts Magnum in Applications and opens it. Or download the `.dmg` from the [latest release](https://github.com/wenod/magnum-exp/releases/latest).

**Linux** (x86_64 or arm64, glibc 2.35+, e.g. Ubuntu 22.04 or newer):

```bash
curl -fsSL https://magnumade.com/linux/install.sh | bash
```

Puts `magnum` in `~/.local/bin` with an applications-menu entry.

**Windows 10/11** (x64, beta), in PowerShell:

```powershell
irm https://magnumade.com/windows/install.ps1 | iex
```

Not yet code-signed: if SmartScreen prompts, choose More info, then Run anyway. The Windows build doesn't update itself yet; run the installer again for a new version.

Magnum needs at least one agent CLI. On first launch it lists the agents found, with Install and Sign In for each, then Git and GitHub.

## Updates

macOS and Linux builds update themselves: a notification says when a new version is out, and Update at the foot of the sidebar shows what's new. Update archives are signed and checked before they're applied.

## Release assets

| File | What it is |
| --- | --- |
| `Magnum_<version>_aarch64.dmg` | macOS installer |
| `Magnum-macos-aarch64.app.tar.gz` | macOS app, used by self-update |
| `Magnum-linux-x86_64.tar.gz`, `Magnum-linux-aarch64.tar.gz` | Linux app |
| `Magnum-windows-x86_64.zip` | Windows app (beta) |
| `magnum-node-<os>-<arch>.gz` | The node Magnum installs on a remote machine over SSH |
| `*.sig` | Signatures for the update archives |
| `latest.json` | Update feed |

## Support

Questions, bugs and feature requests: [Issues](https://github.com/wenod/magnum-exp/issues), [magnumade.com](https://magnumade.com) or [@magnumade](https://x.com/magnumade).

## License

Proprietary. All rights reserved.
