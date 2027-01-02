<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Phantom Studio" width="100%">
</picture>

**Cloud and local AI models in one desktop app for Windows 11 and Linux.**

**English** · [Русский](README.ru.md) · [Deutsch](README.de.md)

Current stable version: **0.2.1**, 2027-01-02

<a href="https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-windows-x64-setup.exe"><img src="assets/button-windows-en.svg" alt="Download for Windows" width="300"></a>
<a href="https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-linux-x86_64.AppImage"><img src="assets/button-linux-en.svg" alt="Download for Linux" width="300"></a>

[Other installation options](#other-installation-options) · [Report a problem](https://github.com/Arsen11G/Phantom-Studio-releases/issues/new/choose)

<img src="assets/screenshots/agent-preview.png" alt="An agent builds a web page; the live preview beside the chat shows it" width="100%">

</div>

## What it does

- **Chat** with cloud and local models in one place: files, PDFs and images, branches, Markdown export.
- **Phantom Free**: start with the free models of OpenRouter and your own OpenRouter account: sign in in the browser, no key to type.
- **Connect what you have**: API keys (Anthropic, OpenAI, Google Gemini, any OpenAI-compatible service), ChatGPT / Codex, Grok Build and Google Antigravity through their official programs.
- **Run models on your computer** with llama.cpp, Ollama or LM Studio.
- **Let agents work on a project** with the permissions you give, and watch the result in a live preview.
- **Stay in control**: keys stay in the system password store, and Local Only mode never calls the cloud.

A Claude Pro or Max plan is shown with its limits only: Anthropic does not allow other programs to chat through it. Cloud services may charge for usage. Many cloud connections have been checked with automated tests, not yet with real accounts. The interface is in English, Russian and German.

## Install

### Windows 11 (x64)

| Package | How to install | Download |
|---|---|---|
| **Installer (.exe)** — recommended for most people; updates itself | Run the file | [setup.exe](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-windows-x64-setup.exe) |
| MSI — for managed computers; updates ask for administrator rights | Run the file | [.msi](#other-installation-options) |

The installer is not code-signed, so Windows SmartScreen may warn. Check the file first: `Get-FileHash <file>` must show the line of [SHA256SUMS.txt](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/SHA256SUMS.txt). Then choose **More info → Run anyway**.

### Linux (x86_64, glibc 2.39 or newer)

| Package | How to install | Download |
|---|---|---|
| **AppImage** — portable, nothing to install; updates itself | `chmod +x` the file, then run it | [AppImage](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-linux-x86_64.AppImage) |
| DEB — Ubuntu 24.04+, Linux Mint 22+, Debian 13+; updates ask for your password | `sudo apt install ./<file>.deb` | [.deb](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-linux-amd64.deb) |
| RPM — Fedora and compatible; updates ask for your password | `sudo dnf install ./<file>.rpm` | [.rpm](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-linux-x86_64.rpm) |

Ubuntu 22.04 and Debian 12 are too old (`ldd --version` shows your glibc). If the AppImage says that FUSE is missing, add `--appimage-extract-and-run`.

## Other installation options

- [Windows MSI](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-windows-x64.msi). Use **either** the .exe installer **or** the MSI: they install side by side and leave you with two copies.
- [All files of this version](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.1) · [checksums](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/SHA256SUMS.txt). Files ending in `.sig` and `latest.json` are used by the automatic update; you do not need them.

## Test versions (Alpha)

Early versions with unfinished parts. Back up your data first: there is no way back to an older version.

[Windows](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.0-alpha.6/Phantom-Studio-0.2.0-alpha.6-windows-x64-setup.exe) · [Linux AppImage](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.0-alpha.6/Phantom-Studio-0.2.0-alpha.6-linux-x86_64.AppImage) · [release notes](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.0-alpha.6) — version 0.2.0-alpha.6

## Updating

The program updates itself: the .exe installer and the AppImage directly, DEB and RPM after asking for your password, MSI after asking for administrator rights. If an update does not succeed, download the new package and install it over the old one.


## Previous versions

[0.1.2](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.1.2) · [0.2.0-alpha.5](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.0-alpha.5) · [0.2.0-alpha.4](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.0-alpha.4) · [0.2.0-alpha.3](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.0-alpha.3) · [all releases](https://github.com/Arsen11G/Phantom-Studio-releases/releases)

> [!CAUTION]
> Do not install 0.1.1 or 0.1.0: they delete chats and projects without waiting for your confirmation. 0.1.2 asks first.

## Problems and questions

[Open an issue](https://github.com/Arsen11G/Phantom-Studio-releases/issues/new/choose) with your system, the app version and the package you installed. Never paste API keys or private data.
