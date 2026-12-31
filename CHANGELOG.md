# Changelog

All notable changes to NymBoard. Version 1.0.7 is the first public release; 1.0.0 to 1.0.6 were test builds that were not published.

## [1.0.9] - 2026-12-31 (versionCode 10)

### Added
- Swipe the space bar left or right to switch to the previous or next enabled language.
- `<` and `>` keys on the second symbols page. ® and ™ are now on © long-press.

### Changed
- Space bar arrows ◀ ▶ now need a double tap to move the cursor, so a stray touch near the edge types a space instead. Hold the second tap to repeat.
- Languages are listed as English, Spanish, Arabic, Urdu, Hindi, then Bangla. New installs start with English only; add more in Settings.
- Probhat: long-press য় now opens on য, with য-ফলা (্য) beside it.

## [1.0.8] - 2026-12-30 (versionCode 9)

### Added
- Contact links (X, Instagram, email) at the bottom of Settings.

## [1.0.7] - 2026-12-30 (versionCode 8)

First public release.

### Added
- **Space bar cursor control**: tap ◀ or ▶ at the ends of the space bar to move the cursor one letter; hold to repeat.
- **Hold space to switch language**: hold for half a second and release. A bubble shows the next language, with a light haptic.
- **Hold and drag the space bar** to slide the cursor.
- **Volume keys move the cursor** while the keyboard is open (Volume Down = left, Volume Up = right). Setting: "Volume keys move cursor", on by default.
- **Text editing panel** (I-beam icon in the toolbar): Select all, Copy, Cut, Paste, a Select toggle, arrows, Home, End and delete.
- **Appearance** settings: System, Light or Dark theme, Material You colours, AMOLED black, 8 accent colours or a custom colour, and "Accent on keyboard".
- "Switch keyboard app" in Settings → Typing & keys, and in the Text editing panel.

### Changed
- Cursor movement is grapheme-safe: it never splits conjuncts, ZWJ/ZWNJ sequences or emoji.
- The accent colour now tints the pressed-key glow, the Enter key, caps lock, the Select toggle, clipboard pins and the suggestion highlight.
- Swipe-to-switch language on the space bar is removed; a quick swipe does nothing.

### Fixed
- Tapping the space bar arrows no longer switches the language.
- Text on accent-coloured buttons now always has enough contrast.

## [1.0.6] - 2026-12-30 (test build)
- One key geometry for every page: Bangla keys use the same gaps, edges and label fit as the symbols page.
- Bangla Phonetic rows match English QWERTY widths.
- Long-press র: র্ · ড় · ্র (র-ফলা).

## [1.0.5] - 2026-12-30 (test build)
- **Clipboard pins**: pin clips to keep them at the top. Pins are never removed automatically.
- Long-press র for র্ (reph) in Probhat.
- Probhat row 2 centred like the Ridmik reference.

## [1.0.4] - 2026-12-30 (test build)
- Bangla full stop **।** on the Probhat and Phonetic pages; double space types "। ".
- Probhat layout matched key by key to the Ridmik reference; ং, ঃ, ৎ and ঁ reachable.
- New Bangla bottom row with arrows on the space bar.

## [1.0.3] - 2026-12-29 (test build)
- **Keyboard height** slider (70–140%) and a quick height control on the toolbar (long-press ⚙).
- Larger function-key and toolbar icons.
- Bangla space-bar labels in Bangla script (প্রভাত, বাংলা ফোনেটিক); Bangla labels fit narrow keys.

## [1.0.2] - 2026-12-29 (test build)
- Fixed the bottom row being covered by the gesture-navigation bar on some phones.
- Key labels use a real sans font even when the phone's theme font is monospace.
- Long space-bar labels are fitted to the key.

## [1.0.1] - 2026-12-29 (test build)
- Fixed the keyboard taking the full screen height.
- Glass design as the default.
- Language list: English, Arabic, Spanish, Hindi, Urdu, Bangla Phonetic and Bangla Probhat.
- Requires Android 12 or later.

## [1.0.0] - 2026-12-29 (test build)
- First build: English and more languages, including Bangla Phonetic (Avro-style) and Probhat, suggestions, emoji, clipboard, voice typing and themes. No INTERNET permission.
