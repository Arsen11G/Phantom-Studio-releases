<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Phantom Studio" width="100%">
</picture>

**KI-Modelle aus der Cloud und vom eigenen Rechner in einer App für Windows 11 und Linux.**

[English](README.md) · [Русский](README.ru.md) · **Deutsch**

Aktuelle stabile Version: **0.2.1**, 2027-01-02

<a href="https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-windows-x64-setup.exe"><img src="assets/button-windows-de.svg" alt="Für Windows laden" width="300"></a>
<a href="https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-linux-x86_64.AppImage"><img src="assets/button-linux-de.svg" alt="Für Linux laden" width="300"></a>

[Weitere Installationsarten](#weitere-installationsarten) · [Problem melden](https://github.com/Arsen11G/Phantom-Studio-releases/issues/new/choose)

<img src="assets/screenshots/agent-preview.png" alt="Ein Agent baut eine Webseite, die Live-Vorschau neben dem Chat zeigt sie" width="100%">

</div>

## Was die App kann

- **Chat** mit Cloud- und lokalen Modellen an einem Ort: Dateien, PDFs und Bilder, Verzweigungen, Markdown-Export.
- **Phantom Free**: starte mit den kostenlosen Modellen von OpenRouter und deinem eigenen OpenRouter-Konto: Anmeldung im Browser, kein Schlüssel zum Eintippen.
- **Verbinden, was du hast**: API-Schlüssel (Anthropic, OpenAI, Google Gemini und jeder OpenAI-kompatible Dienst), ChatGPT / Codex, Grok Build und Google Antigravity über ihre offiziellen Programme.
- **Modelle auf dem eigenen Rechner ausführen** mit llama.cpp, Ollama oder LM Studio.
- **Agenten am Projekt arbeiten lassen**, mit deinen Berechtigungen, und das Ergebnis in der Live-Vorschau sehen.
- **Die Kontrolle behalten**: Schlüssel liegen im Passwortspeicher des Systems, der Modus Local Only greift nie auf die Cloud zu.

Ein Claude-Pro- oder Max-Tarif wird nur mit seinen Limits angezeigt: Anthropic erlaubt anderen Programmen nicht, darüber zu chatten. Cloud-Dienste können Kosten verursachen. Viele Cloud-Verbindungen sind mit automatischen Tests geprüft, noch nicht mit echten Konten. Die Oberfläche gibt es auf Englisch, Russisch und Deutsch.

## Installation

### Windows 11 (x64)

| Paket | So wird installiert | Download |
|---|---|---|
| **Installer (.exe)** — für die meisten empfohlen; aktualisiert sich selbst | Datei ausführen | [setup.exe](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-windows-x64-setup.exe) |
| MSI — für verwaltete Rechner; Updates verlangen Administratorrechte | Datei ausführen | [.msi](#weitere-installationsarten) |

Der Installer ist nicht code-signiert, daher kann Windows SmartScreen warnen. Prüfe zuerst die Datei: die Ausgabe von `Get-FileHash <Datei>` muss zur Zeile in [SHA256SUMS.txt](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/SHA256SUMS.txt) passen. Dann **Weitere Informationen → Trotzdem ausführen**.

### Linux (x86_64, glibc 2.39 oder neuer)

| Paket | So wird installiert | Download |
|---|---|---|
| **AppImage** — portabel, ohne Installation; aktualisiert sich selbst | `chmod +x`, dann starten | [AppImage](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-linux-x86_64.AppImage) |
| DEB — Ubuntu 24.04+, Linux Mint 22+, Debian 13+; Updates fragen nach deinem Passwort | `sudo apt install ./<Datei>.deb` | [.deb](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-linux-amd64.deb) |
| RPM — Fedora und kompatible Systeme; Updates fragen nach deinem Passwort | `sudo dnf install ./<Datei>.rpm` | [.rpm](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-linux-x86_64.rpm) |

Ubuntu 22.04 und Debian 12 sind zu alt (`ldd --version` zeigt die glibc-Version). Meldet das AppImage, dass FUSE fehlt, hänge `--appimage-extract-and-run` an.

## Weitere Installationsarten

- [Windows MSI](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-windows-x64.msi). Nimm **entweder** den .exe-Installer **oder** das MSI: Beide werden nebeneinander installiert, und du hast dann zwei Kopien.
- [Alle Dateien dieser Version](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.1) · [Prüfsummen](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/SHA256SUMS.txt). Die Dateien `.sig` und `latest.json` braucht das automatische Update; du brauchst sie nicht.

## Testversionen (Alpha)

Frühe Versionen mit unfertigen Teilen. Sichere zuerst deine Daten: zurück zu einer älteren Version geht nicht.

[Windows](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.0-alpha.6/Phantom-Studio-0.2.0-alpha.6-windows-x64-setup.exe) · [Linux AppImage](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.0-alpha.6/Phantom-Studio-0.2.0-alpha.6-linux-x86_64.AppImage) · [Neuerungen](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.0-alpha.6) — Version 0.2.0-alpha.6

## Aktualisieren

Das Programm aktualisiert sich selbst: .exe-Installer und AppImage direkt, DEB und RPM nach Eingabe deines Passworts, MSI nach Freigabe mit Administratorrechten. Wenn ein Update nicht gelingt, lade das neue Paket und installiere es über das alte.


## Frühere Versionen

[0.1.2](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.1.2) · [0.2.0-alpha.5](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.0-alpha.5) · [0.2.0-alpha.4](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.0-alpha.4) · [0.2.0-alpha.3](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.0-alpha.3) · [alle Releases](https://github.com/Arsen11G/Phantom-Studio-releases/releases)

> [!CAUTION]
> Installiere 0.1.1 und 0.1.0 nicht: Sie löschen Chats und Projekte, ohne auf deine Bestätigung zu warten. 0.1.2 fragt vorher.

## Probleme und Fragen

[Erstelle ein Issue](https://github.com/Arsen11G/Phantom-Studio-releases/issues/new/choose) mit System, Version der App und installiertem Paket. Füge niemals API-Schlüssel oder private Daten ein.
