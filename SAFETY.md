# 🛡️ Is Sprite Collector safe?

Short answer: yes. Here is what the app does, what it never does, and how you can check it yourself.

## What the app does

- **Reads your sprite mastery from your Epic profile.** You link it once by pasting an authorization code from Epic's own website. The app swaps that code for a device key, the same way Epic's mobile apps stay signed in. The key is stored **encrypted with Windows (DPAPI)** in `%APPDATA%\SpriteCollector` and is only used to read your Fortnite profile.
- **Watches Fortnite's replay folder** (`%LOCALAPPDATA%\FortniteGame\Saved\Demos`), only to notice when a match ended so it can sync. It does not open or upload the replays.
- **Checks whether your overlay hotkey is pressed** (F9 by default). It looks at that one key only. It does not record your typing.
- **Shows a small strip over the game** in its own transparent window. It does not draw inside the game.

Everything stays on your PC.

## What it never does

- Never asks for your Epic password
- Never reads browser data, cookies or other apps' files
- Never uploads your data: no server of mine, no database, no account to create
- Never modifies Fortnite, its files or its memory, so it stays clear of Easy Anti-Cheat

**Unlink** in Settings deletes the device key on your PC and on Epic's side.

## Network

The app only connects to:

- **Epic Games** (`epicgames.com`): sign-in with the device key and reading your Fortnite profile
- **GitHub** (`github.com`, `githubusercontent.com`): app updates and the guide data

Nothing about you is sent anywhere else.

## "Windows / my antivirus says it's a virus"

The app is not code-signed yet, so Windows SmartScreen shows "Windows protected your PC". Click **More info** → **Run anyway**.

A few antivirus engines flag it, mostly "AI / ML" guesses (for example *Static AI – Suspicious PE*). Those are false positives that are common for new, unsigned apps built with Python: the app is packed into one exe that unpacks itself at start, and that looks suspicious to automatic scanners. Version 1.0.0: 1 of 54 engines on VirusTotal (Bkav Pro), the rest find nothing.

## Can I get banned?

It is not a cheat. It does not touch the game and gives no in-game advantage. It reads your profile through Epic's own servers, the same data the game shows you in the lobby.

## Check it yourself

1. Only download from the official GitHub: https://github.com/jirimdf/sprite-collector/releases/latest
2. Compare the file's SHA-256 with the one in the release notes. Open a terminal in the folder with the exe and run:
   - Command Prompt (cmd): `certutil -hashfile SpriteCollector.exe SHA256`
   - PowerShell: `Get-FileHash .\SpriteCollector.exe -Algorithm SHA256`
3. Scan it on [VirusTotal](https://www.virustotal.com/).
