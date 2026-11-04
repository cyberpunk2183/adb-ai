<p align="center">
  <img src="docs/img/brasil.gif" alt="Bandeira do Brasil / Flag of Brazil" width="640">
</p>

<p align="center">
  🇧🇷 <strong>Proudly made by Brazilians · Feito com orgulho por brasileiros</strong> 🇧🇷
</p>

# ADB-AI 🇧🇷

**Say it out loud. The room does the rest.**

> *"put on YouTube on the TV"*
> *"pause whatever is playing"*
> *"what's on the living-room screen?"*
> *"set an alarm for 7:30 on my phone"*

ADB-AI plugs the Android devices you already own — the TV, the TV box, the
phone, the tablet — into the AI agent you already use. You ask for something in
your own words; the device does it. No new hardware, no cloud account, no
vendor's app: just the debugging bridge your devices have shipped with for
fifteen years, wrapped so an agent can hold the remote.

It is the closest thing to a Jarvis for your living room that you can set up in
five minutes, on devices you already have.

[![Upload Python Package](https://github.com/cyberpunk2183/adb-ai/actions/workflows/python-publish.yml/badge.svg)](https://github.com/cyberpunk2183/adb-ai/actions/workflows/python-publish.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)
![Zero dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen.svg)
<!-- [![PyPI](https://img.shields.io/pypi/v/adb-ai.svg)](https://pypi.org/project/adb-ai/) — uncomment once the package is published to PyPI -->

[Install](#quick-start) · [Plug it into your agent](#plug-it-into-your-agent) · [Commands](#commands) · [Tutorial](docs/TUTORIAL.md) · [What it can do](docs/RECIPES.md) · [Use with an AI agent](docs/AGENTS.md) · [How it works](docs/HOW-IT-WORKS.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Leia em português](README.pt-BR.md)

![adb-ai in a terminal: scan the network, connect to the TV, open YouTube, check that it is playing](docs/img/hero.svg)

One dependency-free Python package, identical on Windows, Linux, macOS and
Termux, with three ways in:

- an **MCP server** — for Claude, Codex, Cursor, or anything else that speaks
  MCP. This is the one that makes the quotes above work.
- a **Claude Code skill** — the same thing for people who would rather their
  agent drove the command line.
- a **CLI** you can use on its own: `adb-ai open netflix`. Scriptable, and
  handy for checking something works before an agent touches it.

## It really works like that

The agent searches YouTube for "eminem" on the TV while, on the phone, it opens
Termux, runs `pkg update`, and sets a 15-minute timer — all from one session:

![adb-ai driving a TV and a phone at the same time: a YouTube search on the TV, Termux and a timer on the phone](docs/img/adb-ai-demo.gif)

<!-- TODO: GIF demo: pedido no agente → TV reagindo -->

A TV's launcher, a phone's calculator driven only by taps, a timer set from the
command line, and a note typed into the notes app — all captured through ADB-AI
itself:

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/img/demo-tv-home.png" height="360" alt="Android TV home screen"><br>
      The TV menu you drive with <code>home</code>, <code>down</code>, <code>ok</code>
    </td>
    <td align="center" width="50%">
      <img src="docs/img/demo-phone-calculator.png" height="360" alt="Calculator showing 144 divided by 12"><br>
      <code>144 ÷ 12</code>, typed with <code>adb-ai tap</code>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/img/demo-phone-timer.png" height="360" alt="Clock app counting down from ten minutes"><br>
      <code>adb-ai timer 10m --label ADB-AI</code>
    </td>
    <td align="center" width="50%">
      <img src="docs/img/demo-phone-note.png" height="360" alt="A note typed into the notes app"><br>
      <code>adb-ai text</code> into a new note
    </td>
  </tr>
</table>

## Quick start

```bash
git clone https://github.com/cyberpunk2183/adb-ai
cd adb-ai
```

Then pick one:

```bash
./install.sh        # Linux, macOS, Termux - installs what is missing, asks first
.\install.ps1       # Windows (PowerShell)
pip install .       # if you already have adb and would rather do it yourself
```

Add `--check` (`-Check` on Windows) to see what is missing without changing
anything. No install at all is fine too — `python -m adbai ...` works straight
from the clone. Step-by-step for each system: **[docs/INSTALL.md](docs/INSTALL.md)**.

Then connect a device and try it:

```bash
adb-ai doctor                             # is everything in place?
adb-ai scan                               # find the device on your network
adb-ai connect 192.168.0.42 --alias tv    # connect and remember it as "tv"
adb-ai open youtube                       # launch an app
adb-ai youtube "lofi hip hop"             # search, no on-screen keyboard
```

### Plug it into your agent

This is the point of the project: one line, and your agent can drive your
devices.

**Claude Code**

```bash
claude mcp add adb-ai -- adb-ai mcp
```

**Claude Desktop** — `claude_desktop_config.json`

```json
{
  "mcpServers": {
    "adb-ai": {
      "command": "adb-ai",
      "args": ["mcp"]
    }
  }
}
```

**Codex CLI** — `~/.codex/config.toml`

```toml
[mcp_servers.adb_ai]
command = "adb-ai"
args = ["mcp"]
```

**Cursor** — `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "adb-ai": {
      "command": "adb-ai",
      "args": ["mcp"]
    }
  }
}
```

Any other MCP client takes the same shape: run `adb-ai mcp`, talk JSON-RPC over
stdio. Thirty tools arrive — including `adb_scan`, `adb_connect`, `adb_key`,
`adb_tap`, `adb_open_app`, `adb_youtube_search`, `adb_state`, `adb_volume`,
`adb_mirror`, `adb_screenshot` (returned as an image the model can actually
look at), `adb_live` and `adb_steps` — covering scan, connect, keys, taps and
swipes, apps, URLs, YouTube search, alarms, timers, volume, power, state,
screenshots, a live mirror of the screen, a live view the agent watches
([docs/LIVE.md](docs/LIVE.md)), several actions in one call, and a full shell.

`adb_shell` runs **any** shell command on the device — `dumpsys`, `pm`, `am`,
`settings`, `content`, the lot — as the shell user, with no root. That is
deliberate: it is what makes an agent able to do the things the other tools do
not cover. It is also the one tool that can change a device in ways you did not
ask for, so if that is too much for your setup, switch it off:

```json
{
  "mcpServers": {
    "adb-ai": {
      "command": "adb-ai",
      "args": ["mcp"],
      "env": { "ADBAI_NO_SHELL": "1" }
    }
  }
}
```

Using Claude Code and prefer it to drive the CLI directly? Copy the skill:

```bash
mkdir -p ~/.claude/skills && cp -r skills/adb-ai ~/.claude/skills/
```

Then just ask, in whatever words you use at home:

> *put on YouTube on the TV*
> *pause whatever is playing*
> *what's on the living-room screen?*
> *set an alarm for 7:30 on my phone*

Per-client paths and troubleshooting: **[docs/AGENTS.md](docs/AGENTS.md)** and
[`skills/README.md`](skills/README.md).

## Turn on debugging on the device

This is the step people get stuck on.

- **Android TV / TV box:** Settings → Device Preferences → About → click
  *Build* seven times → back → Developer options → enable **Network debugging**
  (sometimes *ADB debugging* / *USB debugging*).
- **Phone or tablet:** Settings → About → tap *Build number* seven times →
  Developer options → enable **Wireless debugging**. Android 11 and newer want
  a one-time pairing first, and the shortest way through it is the camera:

  ```bash
  adb-ai pair            # draws a QR; the phone scans it and pairs itself
  adb-ai pair --mirror   # the same, and the screen opens when it connects
  ```

  On the phone: *Wireless debugging → Pair device with QR code*. Nothing to
  type — no IP, no port, no six digits. It pairs and connects in one go.
  (`adb-ai pair <ip>:<port> <code>` still does it the typed way.)

  `--mirror` carries straight on into scrcpy, so a new phone goes from a QR
  code to a window on your desk in one command. It works the same on
  `adb-ai scan --mirror` and `adb-ai connect <ip> --mirror`. scrcpy is
  optional, so when it is missing — and under Termux, where it cannot run at
  all — the pairing is still reported and only the window is skipped.
- **USB first, wireless after:** plug it in, run `adb tcpip 5555`, unplug, then
  `adb-ai scan`.

The first connection shows a dialog on the device asking you to allow this
computer. Say yes and tick *always allow*, or nothing will connect.

## Requirements

**Python 3.9+** and the **`adb` binary**. That is all — `requirements.txt` is
deliberately empty of packages, because everything here is standard library.
But **adb is not a Python package**, so `pip` cannot install it:

| System | Command |
|---|---|
| Termux | `pkg install android-tools` |
| Debian/Ubuntu | `sudo apt install adb` |
| Fedora | `sudo dnf install android-tools` |
| Arch | `sudo pacman -S android-tools` |
| macOS | `brew install android-platform-tools` |
| Windows | `winget install Google.PlatformTools` |

If adb lives somewhere unusual, point `ADBAI_ADB` at the binary.

<details>
<summary><strong>Optional: <code>scrcpy</code></strong> — only for <code>mirror</code> and <code>record</code> (not available on Termux)</summary>

Needed only for `adb-ai mirror` and `adb-ai record` — watching the screen live
in a window. Nothing else needs it.

| System | Command |
|---|---|
| Debian/Ubuntu | `sudo apt install scrcpy` |
| Fedora | `sudo dnf install scrcpy` |
| Arch | `sudo pacman -S scrcpy` |
| macOS | `brew install scrcpy` |
| Windows | `winget install Genymobile.scrcpy` |
| Termux | **not supported** — see below |

**scrcpy does not work from Termux.** It is not in the default repo, and the
X11 route does not get it running either; mirroring a phone onto the same phone
is not what it is for. `adb-ai` says so plainly instead of handing you an SDL
error, and everything else works there — on a phone, `adb-ai shot` is how you
see a screen. To mirror, run `adb-ai` from a desktop on the same network.

</details>

<details>
<summary><strong>Optional: <code>ffmpeg</code></strong> — smaller screenshots for agents</summary>

With it, a screenshot that would be megabytes is scaled down before the model
sees it — the picture arrives sooner and says the same thing. `pkg install
ffmpeg`, `sudo apt install ffmpeg`, `brew install ffmpeg`, `winget install
Gyan.FFmpeg`. Unlike scrcpy, it works on Termux too. Without it nothing breaks:
screenshots go full size, as before.

</details>

<details>
<summary>Sample <code>adb-ai doctor</code> output</summary>

`adb-ai doctor` checks the lot at any time, and tells you how to fix whatever is
missing on your system:

```console
$ adb-ai doctor
adb-ai 0.1.0 on Linux (Linux-6.8.0-x86_64-with-glibc2.39)

[ok  ] Python 3.12.3
[ok  ] adb found
       /usr/bin/adb
[ok  ] Android Debug Bridge version 1.0.41
[warn] no devices connected
       'adb-ai scan' looks for them on your network
[ok  ] config: /home/you/.config/adb-ai/config.json
       default device: none set  |  aliases: none
[ok  ] scrcpy found - scrcpy 3.1
       /usr/bin/scrcpy

ready to go.
```

</details>

## Commands

Every command takes `-d <alias|serial>`; without it, the default device is used.
`ADBAI_DEVICE` works too.

**Devices and connection**

| Command | What it does |
|---|---|
| `adb-ai devices` | list what adb knows about |
| `adb-ai scan [192.168.0.]` | find devices on the local network; `--mirror` connects to the one found and opens scrcpy |
| `adb-ai pair` | pair an Android 11+ phone by QR code; `--png code.png` also writes the code to a file, `--mirror` opens scrcpy once connected |
| `adb-ai connect <ip> [--alias tv]` | connect, optionally remember the name; `--mirror` opens scrcpy once connected |
| `adb-ai use <alias\|serial>` | set the default device |
| `adb-ai alias [name] [target]` | name a device, or list the names |

**Keys and text**

| Command | What it does |
|---|---|
| `adb-ai key home \| ok \| play \| ...` | press keys, in order; `-n` repeats, `--pace 120` sends one call per key for menus that drop them |
| `adb-ai keys` | list every key name |
| `adb-ai text "hello there"` | type into the focused field |

**Apps**

| Command | What it does |
|---|---|
| `adb-ai apps [--all]` | installed packages |
| `adb-ai open netflix` | launch by alias, package or fragment |
| `adb-ai close netflix` | force-stop |
| `adb-ai url <url> [--app <pkg>]` | open a URL or deep link |
| `adb-ai youtube <query>` | search YouTube, no on-screen keyboard |

**Screen, state and media**

| Command | What it does |
|---|---|
| `adb-ai state [--json]` | foreground app, screen, playback |
| `adb-ai shot [out.png]` | screenshot (`-` writes to stdout); `--max-size 1024` scales it down (needs ffmpeg) |
| `adb-ai mirror [--view-only]` | watch the screen live (needs scrcpy) |
| `adb-ai record [out.mp4]` | record the screen, no window |
| `adb-ai volume up\|down\|mute\|set N` | volume |
| `adb-ai off \| on` | sleep or wake the screen |

**Diagnostics and escape hatches**

| Command | What it does |
|---|---|
| `adb-ai doctor` | check Python, adb, devices and config |
| `adb-ai shell <cmd>` | raw adb shell, for anything not covered |
| `adb-ai mcp` | run the MCP server on stdio |

## Why not just use `adb` directly?

Because the details bite:

- **DHCP moves your devices.** `adb-ai scan` finds them again with plain
  sockets — no nmap, works the same on Windows and Termux.
- **Some devices corrupt their own screenshots.** Several Android TV builds
  print driver noise on stdout before the PNG; a naively saved file is broken.
  `adb-ai shot` always cuts to the PNG magic bytes.
- **Not every device has a working `grep`.** Output is parsed on your machine
  in Python. `state` tries the device's own `grep` first, because it is the one
  command an agent runs constantly, and silently falls back to parsing the full
  dump when the device cannot do it — nothing *depends* on a device-side pipe.
- **Key codes and package names are not memorable.** `adb-ai key ok` beats
  `adb shell input keyevent KEYCODE_DPAD_CENTER`, and `adb-ai open netflix`
  finds `com.netflix.ninja` or `com.netflix.mediaclient`, whichever is there.
- **"Did it work?"** `adb-ai state` answers in one call: foreground app, screen
  state, and whether media is actually playing.

## Scope, and a word of warning

This is a remote control, not a jailbreak. It drives devices **you own and have
enabled debugging on**, over your own network. It does not bypass licence
checks, paywalls or account restrictions.

It also cannot reach a device nobody opened up: ADB debugging lives behind a
hidden menu and a trust dialog that someone has to accept on the device's own
screen, in person.

That said — **any tool that controls devices over a network can be misused**,
and this one is no exception: `scan` sweeps a subnet, and controlling many
devices is this tool in a loop. The authors do not support that use and accept
no responsibility for it. Please read **[DISCLAIMER.md](DISCLAIMER.md)** before
using ADB-AI; the short version is:

- use it only on devices you own or are authorised to administer;
- **ADB over TCP is unauthenticated** once allowed — never expose port 5555 to
  the internet, and turn debugging off when you are done;
- it comes with **no warranty**; you run it, you own the outcome.

**Pointing it at a phone is a bigger decision than pointing it at a TV.** ADB
access to a phone is the same reach you have when it is unlocked in your hand —
any app, any text field, a screenshot of anything on screen, one-time codes
included. See [Phones are not TVs](DISCLAIMER.md#phones-are-not-tvs).

Security policy and hardening checklist: **[SECURITY.md](SECURITY.md)**.

## Development

```bash
python -m unittest discover -s tests
ruff check .
```

The test suite needs no device connected. Contributions are welcome —
especially app aliases for services outside Brazil and the US, and fixes for
device quirks like the screenshot one above. See
**[CONTRIBUTING.md](CONTRIBUTING.md)**.

## Licence

MIT © 2026 cyberpunk2183 🇧🇷
