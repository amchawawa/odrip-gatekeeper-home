# ODRIP Gatekeeper Home

Free antivirus protection for one Windows computer, from ODRIP Cybersecurity. Gatekeeper Home works on its own: it never connects to a control center, and nothing in it listens on the network.

This repository holds the installer only. Each version is published under [Releases](../../releases/latest).

## Download

Get `Gatekeeper-Home-Setup-<version>.exe` from the [latest release](../../releases/latest) and run it. Setup asks for an administrator, shows four short steps, and opens Gatekeeper's window when it is done.

## What it does

- Scans files with the ClamAV and YARA engines: a quick scan, a full scan, or a folder you choose.
- Live protection: checks new and changed files as they appear, and watches for ransomware activity.
- Email protection: checks messages and attachments as a mail program writes them.
- Quarantine, scan history and a list of detections, with a way for an administrator to allow a file.
- Lists the AI apps and script connections running on the computer.
- Updates its virus definitions by itself from ClamAV's public mirrors.
- Runs alongside Microsoft Defender.

Turning a protection off, or pausing it, needs an administrator.

## Check your download

Each release lists the installer's size and SHA-256. In PowerShell:

```powershell
Get-FileHash .\Gatekeeper-Home-Setup-*.exe
```

The result should match the SHA-256 on the release page.

## Windows SmartScreen

This build is not code-signed yet, so Windows may show a "Windows protected your PC" notice when you run it. Compare the SHA-256 first; if it matches, choose "More info", then "Run anyway".

## Remove it

Windows Settings, Apps, Installed apps, ODRIP Gatekeeper Home, Uninstall. One window says what is removed, shows each step, and tells you when it is done.

## Third-party software

Gatekeeper Home includes ClamAV, YARA and other open-source components. Their notices are installed with the program as `THIRD_PARTY_NOTICES.md`.
