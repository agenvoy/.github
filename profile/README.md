<p align="center">
  <picture style="margin-down: 1rem">
    <img src="./logo.svg" alt="Agenvoy" width="320">
  </picture>
</p>

<p align="center">
  <strong>Your private, local AI agent — running 24/7 on your own machine</strong>
</p>

<p align="center">
  Not a VM in someone else's cloud — Agenvoy runs as a daemon on your computer and keeps memory, schedules, tools and credentials on your own disk.<br>
  Say what you need in one sentence; it builds the tool, sandbox-tests it, and shares it with Claude Code, Codex and any MCP agent — all from a single Go binary.
</p>

<p align="center">
<a href="https://trendshift.io/repositories/41899?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-41899" target="_blank" rel="noopener noreferrer">
<img src="https://trendshift.io/api/badge/trendshift/repositories/41899/daily?language=Go" alt="agenvoy%2FAgenvoy | Trendshift" width="250" height="55"/>
</a>
</p>

<p align="center">
  <a href="https://github.com/pardnchiu/agenvoy/releases"><img src="https://img.shields.io/github/v/tag/pardnchiu/agenvoy?include_prereleases&style=for-the-badge" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/pardnchiu/agenvoy?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
  <strong>English</strong> · <a href="./doc/README.zh.md">繁體中文</a> · <a href="https://agenvoy.com/">Docs</a>
</p>

> [!NOTE]
> Agenvoy is currently in a review-and-cleanup period. File-by-file progress: [Optimization Progress](./doc/optimization.md).

## Quick start

1. **Install** (macOS / Linux; on Windows, run it inside WSL; on Android, run it in the built-in Terminal or inside Ubuntu on Termux — see below):

   ```bash
   curl -fsSL https://agenvoy.com/scripts/install.sh | bash
   ```

   The installer opens the TUI and starts the daemon when it finishes; run `agen` to open it again later.
2. **Add a model** — type `/model add` and sign in with a subscription you already have (Copilot, ChatGPT, Claude) or paste an API key.

Then just ask. New here? [From Copilot sign-in to first answer in 5 minutes](https://agenvoy.com/quickstart).

<details>
<summary><strong>macOS</strong></summary>

If you run schedules on a MacBook, also run the following so sleep does not interrupt them:

```bash
sudo pmset -c sleep 0
```

</details>

<details>
<summary><strong>Windows (via WSL)</strong></summary>

Open PowerShell as an administrator, then list and install a Linux distribution:

```powershell
wsl --online --list
wsl --install <distribution-name>
```

After installation, restart your computer, open a WSL terminal, and run the install command above.

</details>

<details>
<summary><strong>Android</strong></summary>

On Android 15 QPR2 / Android 16 or later with the built-in Terminal app (Pixel, Galaxy Z Flip 7, ...), enable **Developer options → Linux development environment**, open Terminal, install `curl`, then run the install command above:

```bash
sudo apt update && sudo apt install -y curl
```

On other devices, use Termux. Termux cannot run the Linux binary directly. Install Ubuntu with `proot-distro` in Termux and log in to it:

```bash
pkg install proot-distro
proot-distro install ubuntu
proot-distro login ubuntu
```

Inside Ubuntu, install `curl`, then run the install command above:

```bash
apt update && apt install -y curl
```

</details>
