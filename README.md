<p align="center">
  <img src="assets/icon.png" width="160" alt="TypoMender">
</p>

<h1 align="center">TypoMender</h1>

<p align="center">
  TypoMender by tcreative — a lightweight keyboard layout switcher for macOS.<br>
  No telemetry, no subscriptions, no accounts.
</p>

<p align="center">
  <a href="https://tcreative.app">Developer website: tcreative.app</a><br>
  <a href="https://x.com/tcreative_dev">X: @tcreative_dev</a>
</p>

---

## What it is

**TypoMender by tcreative** is a small background app for macOS that fixes the most
common bilingual typing problem: a word typed in the wrong keyboard layout (`ghbdsn`
instead of `привіт`). The app notices the mistake, erases the mistyped word, switches the
layout, and types the corrected text — in any application, without touching the clipboard
and without sending what you type over the network.

## How it works

You keep typing exactly as you always do. When you hit Space, Enter or Tab, TypoMender
checks the word you just finished:

1. If the word makes sense in the layout you are typing in, nothing happens.
2. If it only makes sense in another layout, the app deletes it, switches the layout and
   retypes it correctly — `ghbdsn` becomes `привіт` in a blink.
3. If it guessed wrong, press the hotkey to undo. The app remembers the word and will not
   touch it again.

You can also convert on demand: select any text (or just finish typing a word) and press
the hotkey — the app switches the layout and rewrites it.

Everything happens on your Mac, in the app you are typing in. The clipboard is never used,
nothing is uploaded, and no history of what you type is kept.

## Screenshots

<p align="center">
  <a href="https://raw.githubusercontent.com/tcreative-dev/TypoMender/main/assets/screenshots/light/menu-bar-popover.webp#gh-light-mode-only"><img src="assets/screenshots/light/menu-bar-popover.webp" width="320" alt="TypoMender menu bar popover: auto-switching toggle, the app in focus, three keyboard layouts with flags, the last correction, and Settings / Quit buttons"></a><a href="https://raw.githubusercontent.com/tcreative-dev/TypoMender/main/assets/screenshots/dark/menu-bar-popover.webp#gh-dark-mode-only"><img src="assets/screenshots/dark/menu-bar-popover.webp" width="320" alt="TypoMender menu bar popover: auto-switching toggle, the app in focus, three keyboard layouts with flags, the last correction, and Settings / Quit buttons"></a>
</p>

<p align="center">
  <sub>The menu bar popover — pause switching, pick layouts, jump to Settings</sub>
</p>

<br>

| General | Layouts | Dictionary |
|:---:|:---:|:---:|
| <a href="https://raw.githubusercontent.com/tcreative-dev/TypoMender/main/assets/screenshots/light/settings-general.webp#gh-light-mode-only"><img src="assets/screenshots/light/settings-general.webp" width="280" alt="General settings: privacy and Accessibility status, automatic switching, manual switching hotkey, and word-boundary options"></a><a href="https://raw.githubusercontent.com/tcreative-dev/TypoMender/main/assets/screenshots/dark/settings-general.webp#gh-dark-mode-only"><img src="assets/screenshots/dark/settings-general.webp" width="280" alt="General settings: privacy and Accessibility status, automatic switching, manual switching hotkey, and word-boundary options"></a> | <a href="https://raw.githubusercontent.com/tcreative-dev/TypoMender/main/assets/screenshots/light/settings-layouts.webp#gh-light-mode-only"><img src="assets/screenshots/light/settings-layouts.webp" width="280" alt="Layouts: active keyboard layouts (US and Ukrainian) and recognition dictionaries"></a><a href="https://raw.githubusercontent.com/tcreative-dev/TypoMender/main/assets/screenshots/dark/settings-layouts.webp#gh-dark-mode-only"><img src="assets/screenshots/dark/settings-layouts.webp" width="280" alt="Layouts: active keyboard layouts (US and Ukrainian) and recognition dictionaries"></a> | <a href="https://raw.githubusercontent.com/tcreative-dev/TypoMender/main/assets/screenshots/light/settings-dictionary.webp#gh-light-mode-only"><img src="assets/screenshots/light/settings-dictionary.webp" width="280" alt="Dictionary: auto-learning threshold, custom word rules, and saved words"></a><a href="https://raw.githubusercontent.com/tcreative-dev/TypoMender/main/assets/screenshots/dark/settings-dictionary.webp#gh-dark-mode-only"><img src="assets/screenshots/dark/settings-dictionary.webp" width="280" alt="Dictionary: auto-learning threshold, custom word rules, and saved words"></a> |
| Switching behavior, hotkey, privacy status | Active layouts and dictionaries | Auto-learning, custom rules, saved words |

Screenshots follow your system appearance: dark ones for dark mode, light ones for light mode. Click any screenshot to open it full size.

## Features

- **Automatic switching while typing** — a word typed in the wrong layout is replaced with
  the correct one as soon as you press Space, Enter or Tab.
- **Manual switching** — converts the selected text or the last typed word with a
  configurable hotkey.
- **Every macOS keyboard layout** — works with all layouts installed in the system,
  including Ukrainian letters on punctuation keys (`ї`, `х`, `ж`, `є`, `б`, `ю`).
- **Smart language detection** — understands which language you meant to type and leaves
  URLs, numbers, code, file names and common tech terms alone.
- **Learned words** — if you undo an automatic switch, the word is remembered and never
  corrected again.
- **Per-app exceptions** — turn automatic switching off in terminals and IDEs.
- **HUD indicator and sound**, plus launch at login.
- **Multiple interface languages** — 12 languages built in: English, Ukrainian, Polish,
  German, French, Spanish, Italian, Portuguese, Czech, Greek, Bulgarian and Turkish, plus
  support for custom localizations.

## Supported languages

Dictionaries for 34 languages are available and can be downloaded right in the app:

Arabic, Armenian, Belarusian, Bulgarian, Catalan, Croatian, Czech, Danish, Dutch,
English, Estonian, Finnish, French, Georgian, German, Greek, Hebrew, Hungarian, Italian,
Kazakh, Latvian, Lithuanian, Norwegian, Polish, Portuguese, Romanian, Russian, Serbian,
Slovak, Slovenian, Spanish, Swedish, Turkish, Ukrainian.

Layout switching itself is not limited to this list: **any keyboard layout installed in
macOS is supported** for manual conversion. A dictionary is what makes a language
recognizable in everyday typing, not what makes switching work.

## Privacy

- No telemetry, no analytics, no accounts, no ads.
- Your typing stays on your Mac: text is never sent anywhere and no history is kept.
- Everything you type is processed on your Mac. An internet connection is required on first
  launch to start the 7-day trial and activate a license; after that, the license is
  confirmed once every 30 days. The only other network requests are dictionaries you choose
  to download in Settings.
- The only system permission required is **Accessibility** — without it the app cannot
  correct text in other applications.

## Pricing

- **$14.99 USD launch price — one-time purchase** for up to 2 Macs, no subscription, no
  account. One license can be moved between your own Macs by deactivating the old one.
- **7-day free trial** — every feature works for a week (the full app, no email or credit
  card required).
- **14-day refund** — full refund within 14 days of purchase, no interrogation required.
- Same base price worldwide — $14.99 USD. Applicable taxes/VAT are added at checkout where
  required.

## Requirements

- macOS 14 Sonoma or later
- Apple Silicon or Intel
- Permission in **System Settings → Privacy & Security → Accessibility**

## FAQ

### How do I transfer my license to a new Mac?

One license covers up to 2 Macs. To move it to a new Mac, open **Settings → License** on the
old Mac and click **“Deactivate this Mac”** to free the activation slot (your settings and
dictionary are kept), then activate the same key on the new Mac. Reinstalling or reactivating
on the same Mac does not use an extra slot. If the old Mac is lost, broken, or otherwise
unavailable, email **support@tcreative.app** and we will release the activation manually.

## Installation

### Homebrew

```bash
brew trust tcreative-dev/tap
brew install --cask tcreative-dev/tap/typomender
```

### Direct download

Download the free 7-day trial or buy a license on the product page:
**[tcreative.app/apps/typomender](https://tcreative.app/apps/typomender)**

On first launch, grant the permission in **System Settings → Privacy & Security →
Accessibility** and optionally enable launch at login in the app settings.

## About this repository

This is the public project page: description, screenshots, icon, and links. Questions,
feedback, and suggestions are welcome via [tcreative.app](https://tcreative.app).

---

<p align="center">
  <sub>© tcreative · <a href="https://tcreative.app">tcreative.app</a> · <a href="https://x.com/tcreative_dev">X</a></sub>
</p>
