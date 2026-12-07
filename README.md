# Peekry

Watch and answer your AI coding agents from your phone: Claude Code, Codex, Cursor and Antigravity, on macOS,
Windows and Linux. This repository holds the downloads for the program that runs on your computer.

**End-to-end encrypted** (since 0.3.0): what Peekry sends from your computer is sealed with keys only your phones hold.
The server passes it on but can't read it, and can't fake a command from your phone.

[![Peekry demo: answering Claude Code from a phone (40 seconds)](https://img.youtube.com/vi/XZdQgrVd4tw/maxresdefault.jpg)](https://youtu.be/XZdQgrVd4tw)

▶ [Watch the 40-second demo](https://youtu.be/XZdQgrVd4tw)

## Install

macOS and Linux:

```
curl -fsSL https://github.com/ibravoh149/peekry-releases/releases/latest/download/install.sh | sh
```

Windows, in PowerShell:

```
irm https://github.com/ibravoh149/peekry-releases/releases/latest/download/install.ps1 | iex
```

The install line puts Peekry in your user folder (no admin rights, Node.js included) and opens a setup page: scan its
code with the Peekry app, tick your agents, and Peekry starts in the background.

**Adding a second computer?** Run the same install line there. The setup page asks whether you already use Peekry:
choose **I already use Peekry on my phone**, and scan its code in the app under Settings → Computers → Add a computer.

**Updating from before 0.3.0?** Update, restart (`peekry service restart`), update the app on your phone, then run
`peekry pair` and scan its code with your phone's camera.

## Update

```
peekry update
```

Or run the install line again.

## Check a download

Each release has a `SHA256SUMS` file. The install scripts check the download against it before installing.

## Remove

```
peekry service uninstall
peekry uninstall claude    # and codex, cursor, antigravity: whichever you connected
```

Then delete the `.peekry` folder in your home folder, and on macOS and Linux the `~/.local/bin/peekry` link.
