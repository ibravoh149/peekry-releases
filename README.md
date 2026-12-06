# Peekry

Watch and answer your AI coding agents from your phone: Claude Code, Codex, Cursor and Antigravity, on macOS,
Windows and Linux. This repository holds the downloads for the program that runs on your computer.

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

**Adding a second computer?** Close the setup page and run `peekry login --approve` instead, then scan its code in the
app under Settings → Computers → Add a computer. Then run `peekry setup` again to connect your agents. (If the setup
page already started a new account, use `peekry login --approve --force`.)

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
