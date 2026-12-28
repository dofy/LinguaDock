<p align="center">
  <img src="Design/icon-master.png" width="156" alt="LinguaDock app icon">
</p>

<h1 align="center">LinguaDock</h1>

<p align="center"><strong>Select, summon, understand.</strong></p>

<p align="center">
  <a href="https://linguadock.phpz.org/">LinguaDock</a> is a native macOS translation tool. It carries text you selected in
  another app, a region you dragged out on screen, or an image on the clipboard
  into one clean translation window, and translates it with the local model or
  cloud service of your choice.
</p>

<p align="center"><strong>English</strong> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a><br />
<a href="https://github.com/dofy/LinguaDock">GitHub</a> · <a href="https://github.com/dofy/LinguaDock/issues">Issues</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/Mac-Apple%20Silicon-536b83?style=flat-square" alt="Mac: Apple Silicon" />
  <img src="https://img.shields.io/badge/macOS-14%2B-171614?style=flat-square" alt="macOS 14 or later" />
  <img src="https://img.shields.io/badge/Swift-6-ef654f?style=flat-square" alt="Swift 6" />
  <img src="https://img.shields.io/badge/OCR-on--device-52717a?style=flat-square" alt="On-device OCR" />
  <img src="https://img.shields.io/badge/translation-local%20%2B%20cloud-536b83?style=flat-square" alt="Local and cloud translation" />
  <img src="https://img.shields.io/badge/license-MIT-6b7b5d?style=flat-square" alt="MIT license" />
</p>

## A shorter route to a translation

Reading mail, a document, a web page or some code, you shouldn't have to copy the
text, switch to a web page, find the input field, and carry the result back.

1. Select text in any app.
2. Press your own global shortcut, click LinguaDock in PopClip, or run Translate
   Text in Raycast.
3. Read and copy the translation in a native window, switching the target
   language whenever you like.

LinguaDock detects the source language itself. The prompt is built around keeping
tone, proper nouns, Markdown, paragraphs and code blocks intact, and adding no
commentary.

## Text you can't select, translated anyway

Images, video subtitles, scans, a screenshot someone sent you — that text can't
be copied. LinguaDock pulls it out with the system's own text recognition and
then translates it. Recognition happens entirely on this machine:

- **Screen capture** (`⌃⇧⌘O` by default, changeable in Settings): drag out any
  region of the screen just like a system screenshot. The result lands in the
  source field and translation starts.
- **Paste an image** (`⌘⇧V`): recognizes the image on the clipboard. If the
  clipboard holds an image and no text, plain `⌘V` goes through recognition too.
- The viewfinder and image buttons at the top right of the source field do the
  same thing.

Screen capture needs a one-time Screen Recording permission; LinguaDock offers a
one-click jump to the right System Settings pane when it's needed.

## The model is yours to pick

LinguaDock isn't tied to one translation vendor:

- Use **Ollama** and keep both the text and the model on this machine.
- Use any **OpenAI-compatible API** with your own base URL, API key and model
  name.
- The current address and model are saved automatically. The API key stays in the macOS Keychain.

The app ships no telemetry. Text goes only to the service you chose in Settings;
with a local Ollama, a translation request never has to leave the Mac.

## Built for the way macOS works

- The translation window leaves more room for text. Scrollbars float over the
  source and translation as you scroll. Open Settings with `⌘,` or from the menu bar.
- A menu bar icon, so the app is reachable without a window: open it, read
  the selection, capture the screen, or open Settings
- Stays out of the Dock: `⌘W` puts the window away and takes the Dock icon
  with it. LinguaDock keeps running from the menu bar, the shortcuts keep
  working, and reopening restores the window as you left it. Switch it off
  under Settings > General
- Recordable, changeable global shortcuts — one for reading the selection, one
  for screen capture
- On-device OCR through the system Vision framework, covering Chinese, English,
  Japanese, Korean and other common languages, with automatic detection
- Smart translation detects the source language on your Mac. It uses your preferred
  target unless the source matches it, then uses the fallback language. You can
  also choose a fixed target in the main window.
- Use the speaker button beside the source or translation to read it aloud with
  a macOS system voice.
- Accessibility authorization status refreshes itself
- A `linguadock://translate?text=...` URL scheme
- An installable PopClip extension and a standalone Raycast extension, both in
  this repo
- Falls back to a simulated `⌘C` when reading the selection fails, restoring the
  original clipboard afterwards
- A trilingual interface — English, 简体中文, 繁體中文 — following the system
  language

## Getting started

### A local model

```bash
ollama pull qwen3.5:9b
ollama serve
```

Pick **Ollama** in LinguaDock's settings. The default address is
`http://localhost:11434`, and a local service usually needs no API key.

### A cloud or custom service

Choose **OpenAI, DeepSeek, Gemini, Qwen / DashScope, OpenRouter, or Claude** in Settings, enter your API key, then fetch the model list or enter a text model ID manually. Claude uses its native Messages API; other cloud presets use OpenAI-compatible Chat Completions.

For another provider or gateway, choose **Custom** and fill in the URL and protocol directly in Settings. Both API base URLs and full endpoints are accepted. Qwen defaults to the China mainland endpoint; change the address for other regions to match your key.

**Fetch models** only retrieves the model list. **Test translation** sends “Hello” to the selected model and may incur API charges. If model discovery is unavailable, entering a model ID manually still works. Only the current configuration is saved automatically. The API key stays in Keychain. Updating from the multi-configuration version preserves the active configuration and its key.

The first time it reads selected text from another app, allow LinguaDock under
System Settings → Privacy & Security → Accessibility.

## The PopClip extension

```bash
./scripts/build-popclip.sh
open PopClip/LinguaDock.popclipextz
```

The extension hands the selected text to LinguaDock through the URL scheme:

```text
linguadock://translate?text=<URL-encoded selected text>
```

## The Raycast extension

[`Raycast/`](Raycast/) in this repo is a standalone Raycast translation client
that neither installs nor runs the LinguaDock macOS app. It calls the
OpenAI-compatible API you configured directly, and supports reading the
selection, automatic Chinese/English target choice, picking a target language by
hand, restoring list formatting, and copying or pasting the result.

```bash
cd Raycast
pnpm install
pnpm dev
```

Fill in the API base URL, API key and model in Raycast on first launch. Raycast
stores the API key as a password preference; it never lands in the repo.

## Localization

The UI ships in English, Simplified Chinese and Traditional Chinese, following the
system language. There is no in-app language picker — set it per app under System
Settings → General → Language & Region.

- Source language is `en`. Every `defaultValue` in the Swift code is English.
- Copy lives in `LinguaDock/Resources/Localizable.xcstrings`, and the permission
  string in `LinguaDock/Resources/InfoPlist.xcstrings`.
- `./scripts/check-localization.sh` (also a CI step) fails on a missing key, a
  missing translation, an orphaned catalog entry, or Chinese hardcoded in Swift.
  Legitimate exceptions carry a trailing `// i18n-exempt` comment.
- **`TargetLanguage.promptName` must stay English** — it goes into the system
  prompt sent to the model. Only `displayName` is localized, and
  `LinguaDockTests/TargetLanguageTests.swift` guards the difference.
- The separate PopClip extension includes English, Simplified Chinese,
  Traditional Chinese and Japanese strings in
  `PopClip/LinguaDock.popclipext/Config.yaml` and `Main.ts`. Raycast extensions
  have no localization mechanism and stay English by convention.

## Local development

Requirements: macOS 14+, Xcode 27 (Swift 6 compatible) and
[XcodeGen](https://github.com/yonaskolb/XcodeGen).

```bash
brew install xcodegen
git clone https://github.com/dofy/LinguaDock.git
cd LinguaDock
xcodegen generate
open LinguaDock.xcodeproj
```

Running the tests:

```bash
xcodegen generate
xcodebuild test \
  -project LinguaDock.xcodeproj \
  -scheme LinguaDock \
  -destination 'platform=macOS' \
  CODE_SIGNING_ALLOWED=NO
./scripts/check-localization.sh
```

Installing a local debug build:

```bash
./scripts/install-local.sh
```

The first run of `install-local.sh` creates a local signing identity for debug
builds. The release DMG uses a different certificate. When switching builds,
macOS may ask you to grant access again.

The menu bar icon is generated from the app icon rather than drawn separately,
so the two cannot drift apart. Re-run it after changing `AppIcon`:

```bash
swift scripts/generate_menubar_icon.swift
```

Packaging a build for someone else:

```bash
./scripts/package-release.sh          # → dist/LinguaDock-<version>.dmg
```

That script builds Release as an Apple Silicon (`arm64`) binary, signs it, and writes a DMG containing
the app, an `Applications` symlink and a trilingual first-run note covering
Gatekeeper, the Accessibility and Screen Recording grants, and pointing the app
at Ollama or an OpenAI-compatible endpoint.

LinguaDock cannot ship on the Mac App Store: reading the selection in another app
needs the Accessibility API, which the sandbox forbids. That leaves a Developer
ID signature with notarization, or a self-signed one. By default the script signs
with a self-signed `LinguaDock Distribution` certificate, so macOS blocks the app
on first launch and the recipient approves it once in System Settings > Privacy &
Security. Back that certificate up and sign every later build with it, or macOS
stops recognising the builds as the same app and everyone has to grant
Accessibility again.

With a paid Apple Developer account, pass the real identity instead and the
warning disappears:

```bash
SIGNING_IDENTITY="Developer ID Application: Name (TEAMID)" \
  ./scripts/package-release.sh
```

That path also enables the hardened runtime and a secure timestamp, which
notarization requires. Notarization itself (`xcrun notarytool submit` and
`stapler staple`) is not yet wired up.

## Project

- GitHub: [github.com/dofy/LinguaDock](https://github.com/dofy/LinguaDock)
- Issues: [GitHub Issues](https://github.com/dofy/LinguaDock/issues)
- [Official website](https://linguadock.phpz.org/)
- License: [MIT](LICENSE)

Read this README in [简体中文](README.zh-Hans.md) or [繁體中文](README.zh-Hant.md).
