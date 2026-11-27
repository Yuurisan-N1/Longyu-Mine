<div align="center">

<img width="100%" alt="header" src="https://capsule-render.vercel.app/api?type=waving&height=210&text=Longyu%20Mine%20Bot&fontAlign=50&fontAlignY=36&fontSize=56&desc=Token%20Rotation%20%7C%20Mining%20Status%20%7C%20Auto%20Claim%20%7C%20Multi%20Account&descAlign=50&descAlignY=58"/>

<img alt="typing" src="https://readme-typing-svg.demolab.com?font=Inter&size=18&duration=3000&pause=650&center=true&vCenter=true&width=900&lines=Refresh+Token+Login+%7C+Token+Rotation;Mining+Status+%7C+Session+Day+and+Window;Auto+Claim+When+Window+Opens;Multi-Account+%7C+Proxy+Support"/>

<p>
  <img alt="ruby" src="https://img.shields.io/badge/Ruby-3.0%2B-CC342D?logo=ruby&logoColor=white"/>
  <img alt="platform" src="https://img.shields.io/badge/Platform-Longyu%20Mine-111111"/>
  <img alt="multi-account" src="https://img.shields.io/badge/Multi--Account-Supported-111111"/>
  <img alt="proxy" src="https://img.shields.io/badge/Proxy-Supported-111111"/>
  <img alt="author" src="https://img.shields.io/badge/by-Yuurisandesu-111111"/>
</p>

<p>
  <b>Longyu Mine Bot</b> is a multi-account mining automation client for Longyu Mine.<br/>
  It reads refresh tokens from <code>data.txt</code>, exchanges each one for a fresh access token and writes the new refresh token back before anything else runs, then reads the mining status for the cycle, claims the reward when the window is open, and sleeps until the next cycle, all across multiple accounts with proxy support.<br/>
  Built and distributed by <b>Yuurisandesu</b>.
</p>

</div>

---

## Table of Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Getting the Refresh Token](#getting-the-refresh-token)
- [Running the Bot](#running-the-bot)
- [Features](#features)
- [File Structure](#file-structure)
- [Disclaimer](#disclaimer)

---

## Requirements

- Ruby 3.0 or later
- Git

---

## Installation

### Install Ruby

**Windows:**

1. Download the RubyInstaller with DevKit from https://rubyinstaller.org/downloads and run it
2. On the last screen keep the option to run `ridk install` ticked, then finish
3. In the MSYS2 window that opens press Enter to install the default components
4. Open Command Prompt and verify:

```cmd
ruby --version
```

**Linux (Ubuntu / Debian):**

```bash
sudo apt-get update
sudo apt-get install -y ruby-full
ruby --version
```

**macOS:**

```bash
brew install ruby
ruby --version
```

> If you do not have Homebrew, install it first from https://brew.sh

**Termux (Android):**

```bash
pkg update && pkg upgrade -y
pkg install ruby git -y
ruby --version
```

---

### Clone and Download the Binary

**Clone the repository:**

```bash
git clone https://github.com/Yuurisan-N1/Longyu-Mine.git
cd Longyu-Mine
```

**Install dependencies:**

```bash
gem install yuurisan
```

**Download the bot binary:**

Run the downloader and pick the number that matches your platform:

```bash
ruby bot.rb
```

| Number | Platform |
|---|---|
| 1 | Linux x86_64 |
| 2 | macOS Apple Silicon |
| 3 | Windows x86_64 |

The binary is saved to the project folder and marked executable on Linux and macOS automatically.

Or download directly from the latest release:

| File | Platform | Link |
|---|---|---|
| `longyu-bot-linux-x86_64` | Linux x86_64 | [Download](https://github.com/Yuurisan-N1/Longyu-Mine/releases/latest/download/longyu-bot-linux-x86_64) |
| `longyu-bot-macos-aarch64` | macOS Apple Silicon | [Download](https://github.com/Yuurisan-N1/Longyu-Mine/releases/latest/download/longyu-bot-macos-aarch64) |
| `longyu-bot-windows-x86_64` | Windows x86_64 | [Download](https://github.com/Yuurisan-N1/Longyu-Mine/releases/latest/download/longyu-bot-windows-x86_64) |

Place the downloaded binary in the same folder as `data.txt` and `proxy.txt`.

---

## Configuration

### 1. Refresh Tokens (data.txt)

Fill `data.txt` with one refresh token per line. Blank lines are ignored:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

The bot overwrites each line with the new refresh token it receives after every successful exchange, so the file stays current automatically.

### 2. Proxy (proxy.txt)

Fill `proxy.txt` with proxies, one per line (optional, leave empty to connect directly):

```
http://user:pass@host:port
socks5://user:pass@host:port
```

Proxies rotate in round-robin order across accounts. Credentials are masked before logging.

---

## Running the Bot

**Linux / macOS:**

```bash
./longyu-bot-linux-x86_64
# or on macOS Apple Silicon
./longyu-bot-macos-aarch64
```

**Windows:**

```cmd
.\longyu-bot-windows-x86_64.exe
```

**Termux (Android):**

```bash
./longyu-bot-linux-x86_64
```

Press `Ctrl+C` once to stop the bot cleanly.

**Run in background with screen (Linux / macOS / Termux):**

```bash
screen -S longyu
./longyu-bot-linux-x86_64
```

Detach with `Ctrl+A` then `D`. Reattach anytime:

```bash
screen -r longyu
```

---

## Features

### Token Rotation
Every cycle starts by exchanging the stored refresh token for a fresh access token. The new refresh token the server returns is written back into `data.txt` immediately, before any other step runs, so a token is never stale going into the next cycle.

### Mining Status
After the token exchange the bot reads the account's current mining state and logs the session day, the active window, and the time remaining in that window.

### Auto Claim
When the reward becomes claimable and the claim window is open, the bot calls the claim endpoint and logs the queued amount. If the window is not open yet or nothing has accumulated, the step is skipped with a note.

### Multi Account
All accounts in `data.txt` are processed sequentially within every cycle. Each account block is separated by a blank line in the log. The cycle number is tracked and logged at the start of each round.

### Proxy Support
Proxies are loaded from `proxy.txt` and assigned to accounts in round-robin order. Credentials are masked before they appear in the log. Running without proxies is fully supported.

### Live Countdown
After all accounts finish a cycle the bot shows a live `HH:MM:SS` countdown in place until the next cycle starts.

---

## File Structure

```text
Longyu-Mine/
├── utils/
│   └── banner.rb                        # Banner and terminal title via yuurisan gem
├── bot.rb                               # Binary downloader: picks and downloads the bot binary
├── data.txt                             # Refresh tokens, one per line (updated each cycle)
├── proxy.txt                            # Proxy list (optional)
├── config.json                          # Configuration sleeps
├── LICENSE                              # License file
└── README.md                            # This file
```

---

## Disclaimer

This tool is built for educational and technical exploration purposes. Use it wisely and at your own responsibility.

---

<div align="center">
<img width="100%" alt="footer" src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer"/>
</div>