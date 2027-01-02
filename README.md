<p align="center">
  <img src="docs/assets/logo-192.png" width="112" height="112" alt="NymBoard app icon">
</p>

<h1 align="center">NymBoard</h1>

<p align="center"><strong>The private multi-language keyboard.</strong><br>
A free Android keyboard with no internet permission for English, Spanish, Arabic, Urdu, Hindi and Bangla, with a glass design.</p>

<p align="center">
  <a href="https://github.com/llc71/NymBoard/releases/download/v1.0.9/NymBoard-v1.0.9.apk"><b>Download NymBoard v1.0.9 (APK)</b></a> ·
  <a href="https://llc71.github.io/NymBoard/">Website</a> ·
  <a href="https://github.com/llc71/NymBoard/releases">All releases</a> ·
  <a href="https://t.me/NymBrows">Telegram</a>
</p>

---

## What is NymBoard?

NymBoard is an on-screen keyboard (input method) for Android 12 and later. It is built for people who type in more than one language: it types English, Spanish, Arabic, Urdu, Hindi and Bangla, and you switch between them by holding the space bar.

NymBoard has **no INTERNET permission**. Android itself stops it from opening any network connection, so what you type, your clipboard and your settings cannot be sent anywhere by the keyboard.

## Features

### Languages
- **English** with word suggestions, and QWERTY, QWERTZ, AZERTY, Colemak or Dvorak layouts.
- **Arabic** and **Spanish**.
- **Hindi** (InScript) and **Urdu** (Phonetic).
- **Bangla Phonetic** (Avro-style): type Bangla with English letters, with a candidate strip and Bangla suggestions.
- **Bangla Probhat**: the full Probhat layout with shift hints. Long-press র for র্ (reph), ড় and ্র (র-ফলা).
- The Bangla pages use **।** as the full stop, and a double space types "। ". Bangla digits on the number row.

### Typing and cursor control
- **Space bar arrows**: double-tap ◀ or ▶ at the ends of the space bar to move the cursor one letter; hold the second tap to repeat. A single touch types a space.
- **Swipe the space bar** left or right to switch to the previous or next language.
- **Hold space to switch language**: hold the space bar for half a second and release. A bubble shows the next language.
- **Hold and drag the space bar** to slide the cursor through your text.
- **Volume keys move the cursor** while the keyboard is open (Volume Down = left, Volume Up = right). You can turn this off.
- Cursor movement is grapheme-safe: it never splits a conjunct or an emoji.
- **Text editing panel**: Select all, Copy, Cut, Paste, a Select toggle, arrows, Home, End and delete, on large keys.
- Swipe left from the delete key to delete whole words.

### Clipboard, emoji and voice
- **Clipboard with pins**: pinned clips stay at the top and are never removed automatically.
- Emoji panel with System, Twemoji or OpenMoji style.
- **Voice typing** that prefers on-device speech recognition.

### Look and feel
- **Glass design**: translucent keys over a blurred background, or over your own photo.
- **Appearance**: System, Light or Dark theme, Material You colours, AMOLED black, 8 accent colours or a custom colour, and an accent on the keyboard itself.
- **Keyboard height** from 70% to 140%, with a quick height control on the keyboard's toolbar (long-press ⚙).
- Custom fonts and themes you can export.

## Privacy

- **No INTERNET permission.** NymBoard cannot connect to the internet.
- No analytics, no advertising SDK, no account and no server.
- Clipboard history, pins, learned words and settings are stored only on your phone, in the app's private storage.
- Permissions:
  - `RECORD_AUDIO`: only for voice typing, and only after you allow it.
  - `VIBRATE`: key-press haptics.
  - `com.nymbrows.browser.permission.READ_WORDS`: a signature-level permission for an optional, offline word link with the NymBrows browser (off by default).
- Voice typing uses Android's speech recogniser and asks for on-device recognition first. If your phone has no on-device model, Android's own speech service is used, and that service follows its own privacy policy.

## Install

1. Download **[NymBoard-v1.0.9.apk](https://github.com/llc71/NymBoard/releases/download/v1.0.9/NymBoard-v1.0.9.apk)** on your phone.
2. Open the file. If Android asks, allow your browser or file manager to install unknown apps.
3. Open **NymBoard**. Its setup screen has three steps: **Turn on** NymBoard in Android's keyboard settings, **Select** it as your keyboard, and (optional) allow the microphone for voice typing.
4. Android shows its standard notice that a keyboard can read the text you type. NymBoard has no internet permission, so that text never leaves your phone through it.

**Requirements:** Android 12 (API 31) or later.

**Updates:** install the new APK over the old one. Every release is signed with the same key, so your settings are kept.

## Verify the download

| | |
|---|---|
| File | `NymBoard-v1.0.9.apk` |
| Version | 1.0.9 (versionCode 10) |
| Package | `com.nymboard.app` |
| Size | 12,009,458 bytes |
| SHA-256 | `d0f39ff35ea9175b57e62268cd07d98184a1bbaf536babfb79fdec4c5f6edc32` |
| Signing certificate SHA-256 | `42a71ca8d059f63c3217782e3cc1ae13b80e500d11c772afcf7005b446701679` |

```sh
sha256sum NymBoard-v1.0.9.apk
apksigner verify --print-certs NymBoard-v1.0.9.apk
```

NymBoard is signed with the same key as NymBrows.

## Community and contact

- Telegram (feedback and support): https://t.me/NymBrows
- Instagram: https://www.instagram.com/_vexo69/
- X: https://x.com/xos71
- Email: xos71@hotmail.com
- Bug reports: [GitHub Issues](https://github.com/llc71/NymBoard/issues)

## More from Nym

- [NymBrows](https://llc71.github.io/NymBrows/): fast, private Android browser
- [NymRec](https://llc71.github.io/NymRec/): high-refresh-rate screen recorder
- [NymAsk](https://llc71.github.io/NymAsk/): free AI answers with live web sources, no API key needed (formerly eveAI)

## License

This repository holds NymBoard's release builds, documentation and website. The app's source code is not published here. NymBoard is free to use and share (freeware, all rights reserved). See [LICENSE](LICENSE). Copyright © 2026 llc71.

Android is a trademark of Google LLC. NymBoard is not affiliated with Google.
