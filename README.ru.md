<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Phantom Studio" width="100%">
</picture>

**Облачные и локальные модели ИИ в одном приложении для Windows 11 и Linux.**

[English](README.md) · **Русский** · [Deutsch](README.de.md)

Актуальная стабильная версия: **0.2.1**, 2027-01-02

<a href="https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-windows-x64-setup.exe"><img src="assets/button-windows-ru.svg" alt="Скачать для Windows" width="300"></a>
<a href="https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-linux-x86_64.AppImage"><img src="assets/button-linux-ru.svg" alt="Скачать для Linux" width="300"></a>

[Другие варианты установки](#другие-варианты-установки) · [Сообщить о проблеме](https://github.com/Arsen11G/Phantom-Studio-releases/issues/new/choose)

<img src="assets/screenshots/agent-preview.png" alt="Агент делает веб-страницу, а живой предпросмотр рядом с чатом показывает её" width="100%">

</div>

## Что умеет программа

- **Чат** с облачными и локальными моделями в одном окне: файлы, PDF и изображения, ветки, экспорт в Markdown.
- **Phantom Free**: начать с бесплатных моделей OpenRouter и вашего собственного аккаунта OpenRouter: вход в браузере, ключ вводить не нужно.
- **Подключить то, что уже есть**: API-ключи (Anthropic, OpenAI, Google Gemini и любые сервисы, совместимые с OpenAI), ChatGPT / Codex, Grok Build и Google Antigravity через их официальные программы.
- **Запускать модели на своём компьютере** через llama.cpp, Ollama или LM Studio.
- **Поручать агентам работу над проектом** в рамках ваших разрешений и смотреть результат в живом предпросмотре.
- **Сохранять контроль**: ключи лежат в системном хранилище паролей, режим Local Only не обращается в облако.

Для тарифа Claude Pro или Max показываются только лимиты: Anthropic не разрешает другим программам вести чат через него. Облачные сервисы могут брать плату. Многие облачные подключения проверены автотестами, но ещё не на настоящих аккаунтах. Интерфейс — на английском, русском и немецком.

## Установка

### Windows 11 (x64)

| Пакет | Как установить | Скачать |
|---|---|---|
| **Установщик (.exe)** — подходит большинству; обновляется сам | Запустить файл | [setup.exe](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-windows-x64-setup.exe) |
| MSI — для управляемых компьютеров; для обновления нужны права администратора | Запустить файл | [.msi](#другие-варианты-установки) |

У установщика нет цифровой подписи кода, поэтому Windows SmartScreen может показать предупреждение. Сначала проверьте файл: вывод `Get-FileHash <файл>` должен совпадать со строкой в [SHA256SUMS.txt](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/SHA256SUMS.txt). Затем нажмите **Подробнее → Выполнить в любом случае**.

### Linux (x86_64, glibc 2.39 или новее)

| Пакет | Как установить | Скачать |
|---|---|---|
| **AppImage** — переносимый, ничего устанавливать не надо; обновляется сам | `chmod +x`, затем запустить | [AppImage](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-linux-x86_64.AppImage) |
| DEB — Ubuntu 24.04+, Linux Mint 22+, Debian 13+; при обновлении спросит пароль | `sudo apt install ./<файл>.deb` | [.deb](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-linux-amd64.deb) |
| RPM — Fedora и совместимые; при обновлении спросит пароль | `sudo dnf install ./<файл>.rpm` | [.rpm](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-linux-x86_64.rpm) |

Ubuntu 22.04 и Debian 12 слишком старые (`ldd --version` покажет версию glibc). Если AppImage сообщает, что нет FUSE, добавьте `--appimage-extract-and-run`.

## Другие варианты установки

- [Windows MSI](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/Phantom-Studio-0.2.1-windows-x64.msi). Используйте **или** установщик .exe, **или** MSI: они ставятся рядом, и получаются две копии программы.
- [Все файлы этой версии](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.1) · [контрольные суммы](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.1/SHA256SUMS.txt). Файлы `.sig` и `latest.json` нужны автоматическому обновлению, скачивать их не нужно.

## Тестовые версии (Alpha)

Ранние версии с незаконченными частями. Сначала сделайте резервную копию: вернуться на старую версию нельзя.

[Windows](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.0-alpha.6/Phantom-Studio-0.2.0-alpha.6-windows-x64-setup.exe) · [Linux AppImage](https://github.com/Arsen11G/Phantom-Studio-releases/releases/download/v0.2.0-alpha.6/Phantom-Studio-0.2.0-alpha.6-linux-x86_64.AppImage) · [что нового](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.0-alpha.6) — версия 0.2.0-alpha.6

## Обновление

Программа обновляется сама: установщик .exe и AppImage сразу, DEB и RPM после запроса пароля, MSI после запроса прав администратора. Если обновление не прошло, скачайте новый пакет и установите поверх старого.


## Предыдущие версии

[0.1.2](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.1.2) · [0.2.0-alpha.5](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.0-alpha.5) · [0.2.0-alpha.4](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.0-alpha.4) · [0.2.0-alpha.3](https://github.com/Arsen11G/Phantom-Studio-releases/releases/tag/v0.2.0-alpha.3) · [все выпуски](https://github.com/Arsen11G/Phantom-Studio-releases/releases)

> [!CAUTION]
> Не устанавливайте 0.1.1 и 0.1.0: они удаляют чаты и проекты, не дожидаясь вашего подтверждения. 0.1.2 сначала спрашивает.

## Проблемы и вопросы

[Создайте issue](https://github.com/Arsen11G/Phantom-Studio-releases/issues/new/choose): укажите систему, версию программы и пакет, который устанавливали. Не присылайте API-ключи и личные данные.
