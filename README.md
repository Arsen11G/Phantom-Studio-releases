# Phantom Studio

**One desktop app for cloud and local AI models. Windows 11 and Linux.**

[English](#english) · [Русский](#русский) · [Deutsch](#deutsch) · [Download](https://github.com/Arsen11G/Phantom-Studio-releases/releases)

> **Alpha.** This repository holds the installers and updates.

---

## English

Phantom Studio lets you work with different AI models in one window. Connect a cloud service with your own API key, or run a model on your own computer.

### What you can do

- **Chat with AI**: attach text files, PDFs and images, edit or regenerate messages, branch a chat, and export it to Markdown. Code, formulas and diagrams are displayed properly.
- **Use cloud models**: Anthropic, Google Gemini and any OpenAI-compatible service.
- **Run local models**: find GGUF models on Hugging Face, download them and start them with llama.cpp. Ollama and LM Studio work too.
- **Let agents work on your project**: they can edit files, run commands and tests, and use Git, within the permissions you give them. In UltraCode mode, several agents work as a team.
- **See the result**: a panel beside the chat shows a live web preview, changed files and terminal output.
- **Go back**: checkpoints save the state of a project folder so you can restore it.
- **Stay in control**: API keys are kept in your system's password storage, and Local Only mode uses only local models.

The interface is available in English, Russian and German.

### Which file do I need?

Open [Releases](https://github.com/Arsen11G/Phantom-Studio-releases/releases) and choose a version, then the file for your system:

| System | File |
|---|---|
| Windows 11 | `x64-setup.exe` (recommended) or `.msi` |
| Arch and other recent Linux | `.AppImage` |
| Ubuntu 24.04 or newer | `.deb` |
| Fedora | `.rpm` |

Linux needs a 64-bit Intel/AMD processor. Version 0.2.0-alpha.3 also needs glibc 2.39 or newer.

### Before you install

- This is a test version and may contain bugs. Back up important projects and data.
- This page describes 0.2.0-alpha.3. Version 0.1.1 has fewer features and a known bug: it deletes chats and projects without waiting for your confirmation.
- The Windows installer is not code-signed, so SmartScreen may show a warning. You can check your download against `SHA256SUMS.txt` in the 0.2.0 releases.
- Cloud services may charge you for usage. Local models need enough memory, and a good graphics card helps.
- Cloud connections have mostly been checked with automated tests so far, not with real accounts.

Found a bug? [Open an issue](https://github.com/Arsen11G/Phantom-Studio-releases/issues).

---

## Русский

Phantom Studio позволяет работать с разными моделями ИИ в одном окне. Подключите облачный сервис со своим API-ключом или запустите модель прямо на своём компьютере.

### Что умеет программа

- **Чат с ИИ**: прикрепляйте текстовые файлы, PDF и изображения, редактируйте сообщения и генерируйте ответы заново, создавайте ветки чата и экспортируйте его в Markdown. Код, формулы и диаграммы отображаются как надо.
- **Облачные модели**: Anthropic, Google Gemini и любые сервисы, совместимые с OpenAI API.
- **Локальные модели**: находите модели GGUF на Hugging Face, скачивайте их и запускайте через llama.cpp. Ollama и LM Studio тоже поддерживаются.
- **Агенты для ваших проектов**: они редактируют файлы, запускают команды и тесты, работают с Git, но только в рамках выданных вами разрешений. В режиме UltraCode несколько агентов работают командой.
- **Результат сразу виден**: на панели рядом с чатом показаны веб-страница в реальном времени, изменённые файлы и вывод терминала.
- **Возможность вернуться назад**: контрольные точки сохраняют состояние папки проекта, и его можно восстановить.
- **Контроль остаётся у вас**: API-ключи лежат в системном хранилище паролей, а режим Local Only использует только локальные модели.

Интерфейс доступен на английском, русском и немецком языках.

### Какой файл скачать?

Откройте [Releases](https://github.com/Arsen11G/Phantom-Studio-releases/releases), выберите версию, а затем файл для своей системы:

| Система | Файл |
|---|---|
| Windows 11 | `x64-setup.exe` (рекомендуется) или `.msi` |
| Arch и другие свежие дистрибутивы Linux | `.AppImage` |
| Ubuntu 24.04 и новее | `.deb` |
| Fedora | `.rpm` |

Для Linux нужен 64-битный процессор Intel/AMD. Версии 0.2.0-alpha.3 также требуется glibc 2.39 или новее.

### Перед установкой

- Это тестовая версия, в ней могут быть ошибки. Сделайте резервную копию важных проектов и данных.
- Здесь описана версия 0.2.0-alpha.3. В версии 0.1.1 меньше функций и есть известная ошибка: чаты и проекты удаляются, не дожидаясь вашего подтверждения.
- У установщика для Windows нет цифровой подписи, поэтому SmartScreen может показать предупреждение. Скачанный файл можно проверить по `SHA256SUMS.txt` в релизах 0.2.0.
- Облачные сервисы могут брать плату за использование. Локальным моделям нужно достаточно памяти, желательна хорошая видеокарта.
- Облачные подключения пока проверены в основном автотестами, а не с реальными аккаунтами.

Нашли ошибку? [Создайте issue](https://github.com/Arsen11G/Phantom-Studio-releases/issues).

---

## Deutsch

Mit Phantom Studio nutzt du verschiedene KI-Modelle in einem einzigen Fenster. Verbinde einen Cloud-Dienst mit deinem eigenen API-Schlüssel oder starte ein Modell direkt auf deinem Computer.

### Das kann die App

- **Mit KI chatten**: Hänge Textdateien, PDFs und Bilder an, bearbeite Nachrichten oder lass Antworten neu erzeugen, verzweige Chats und exportiere sie als Markdown. Code, Formeln und Diagramme werden sauber dargestellt.
- **Cloud-Modelle nutzen**: Anthropic, Google Gemini und alle OpenAI-kompatiblen Dienste.
- **Lokale Modelle ausführen**: Suche GGUF-Modelle auf Hugging Face, lade sie herunter und starte sie mit llama.cpp. Auch Ollama und LM Studio werden unterstützt.
- **Agenten am Projekt arbeiten lassen**: Sie bearbeiten Dateien, führen Befehle und Tests aus und nutzen Git, aber nur mit den Rechten, die du ihnen gibst. Im UltraCode-Modus arbeiten mehrere Agenten als Team.
- **Ergebnisse sofort sehen**: Ein Bereich neben dem Chat zeigt eine Live-Vorschau von Webseiten, geänderte Dateien und die Terminal-Ausgabe.
- **Zurückspringen**: Checkpoints sichern den Stand eines Projektordners, damit du ihn wiederherstellen kannst.
- **Die Kontrolle behalten**: API-Schlüssel liegen im Passwortspeicher deines Systems, und der Modus „Local Only“ verwendet nur lokale Modelle.

Die Oberfläche gibt es auf Englisch, Russisch und Deutsch.

### Welche Datei brauche ich?

Öffne [Releases](https://github.com/Arsen11G/Phantom-Studio-releases/releases), wähle eine Version und dann die Datei für dein System:

| System | Datei |
|---|---|
| Windows 11 | `x64-setup.exe` (empfohlen) oder `.msi` |
| Arch und andere aktuelle Linux-Distributionen | `.AppImage` |
| Ubuntu 24.04 oder neuer | `.deb` |
| Fedora | `.rpm` |

Linux benötigt einen 64-Bit-Prozessor von Intel oder AMD. Version 0.2.0-alpha.3 braucht außerdem glibc 2.39 oder neuer.

### Vor der Installation

- Das ist eine Testversion, die Fehler enthalten kann. Sichere wichtige Projekte und Daten.
- Diese Seite beschreibt 0.2.0-alpha.3. Version 0.1.1 hat weniger Funktionen und einen bekannten Fehler: Sie löscht Chats und Projekte, ohne deine Bestätigung abzuwarten.
- Das Windows-Installationsprogramm ist nicht signiert, daher kann SmartScreen warnen. Deinen Download kannst du mit `SHA256SUMS.txt` in den 0.2.0-Releases prüfen.
- Cloud-Dienste können Kosten verursachen. Lokale Modelle brauchen genug Speicher, eine gute Grafikkarte hilft.
- Cloud-Verbindungen wurden bisher vor allem mit automatischen Tests geprüft, nicht mit echten Konten.

Fehler gefunden? [Erstelle ein Issue](https://github.com/Arsen11G/Phantom-Studio-releases/issues).
