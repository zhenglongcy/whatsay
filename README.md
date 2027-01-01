<p align="center">
  <img src="docs/assets/images/logo.svg" alt="Whatsay logo" width="88" height="88">
</p>

<h1 align="center">Whatsay</h1>

<p align="center"><strong>WhatsApp, native and fast.</strong><br>A lightweight WhatsApp app for Linux, macOS, and Windows.</p>

<p align="center">
  <a href="https://github.com/zhenglongcy/whatsay/releases"><strong>Download</strong></a> ·
  <a href="https://github.com/zhenglongcy/whatsay">Getting started</a> ·
  <a href="https://github.com/zhenglongcy/whatsay">User guide</a> ·
  <a href="CONTRIBUTING.md">Contribute</a>
</p>

<p align="center">
  <a href="Cargo.toml"><img src="https://img.shields.io/badge/Built_with-Rust-00a884" alt="Built with Rust"></a>
  <a href="https://github.com/zhenglongcy/whatsay/releases"><img src="https://img.shields.io/badge/Linux_%C2%B7_macOS_%C2%B7_Windows-24292f" alt="Linux, macOS, and Windows"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-00a884" alt="MIT license"></a>
</p>

Whatsay is a WhatsApp client written in Rust with
[egui](https://www.egui.rs) and [fastframe](https://fastframe.dev), the
framework behind a family of native desktop apps. It links to your phone as a
companion device through
[whatsapp-rust](https://github.com/oxidezap/whatsapp-rust) and has no browser
engine. In our Linux test it opens in under a second and uses about 200 MB of
idle RAM, against 1.13 GB for WhatsApp Web.

The interface is available in English, Chinese (Simplified and Traditional),
Arabic, Czech, Dutch, French, German, Hebrew, Indonesian, Italian, Javanese,
Polish, Portuguese (Brazil and Portugal), Russian, Spanish, Sundanese, Turkish,
and Ukrainian.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshot-light.png">
  <img src="docs/screenshot.png" alt="Whatsay showing a conversation with an attachment, voice messages, reactions, a quoted reply, and a link preview">
</picture>

<details>
<summary><strong>Watch Whatsay in action</strong></summary>

https://github.com/user-attachments/assets/2bf86b54-45fc-4add-8de7-c426c3cdad9b

</details>

[Features](#your-chats-on-your-desktop) · [Install](#install) · [Link your phone](#link-your-phone) · [Help](#guides-and-help)

## Your chats, on your desktop

| Feature | What you can do |
|---|---|
| **Messages** | Send formatted text, replies, edits, reactions, forwards, pictures, files, stickers, GIFs, polls, and voice messages. |
| **Media in the chat** | Play voice messages, videos, round video messages, GIFs, and animated stickers in place. |
| **Your history** | Keep your chats in an encrypted archive on this computer, fetch older messages from your phone as you scroll, and export locally saved chat history as text or a ZIP with downloaded attachments. |
| **Several numbers** | Link more than one WhatsApp number and switch between them in one window. |
| **Desktop controls** | Use keyboard shortcuts, select and copy text across messages, and stay linked in the tray with notifications. |
| **Themes** | Choose light, dark, system appearance, or custom colours. On Omarchy, follow your desktop theme. |
| **Privacy** | Hide locked chats behind a code, or the whole window behind an app lock. Nothing goes to a server of ours. |

## Install

| Platform | Installation |
|---|---|
| **Windows** | Download the installer from [Releases](https://github.com/zhenglongcy/whatsay/releases). |
| **From source** | Follow [Contributing](CONTRIBUTING.md) for dependencies and commands. |

## Link your phone

1. Open Whatsay. It shows a QR code.
2. On your phone, open WhatsApp, then **Settings**, **Linked devices**,
   **Link a device**, and scan the code. Or click **Link with phone number**
   and enter the eight-character code on your phone.
3. Your recent chats arrive from the phone. Older messages follow as you
   scroll up.

The link survives restarts, and your phone does not need to stay online to
read what Whatsay has already stored.

## Guides and help

| You want to… | Read |
|---|---|
| Report a bug or propose a feature | Read [Contributing](CONTRIBUTING.md), then use the [issue forms](https://github.com/zhenglongcy/whatsay/issues/new/choose). |

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull
request. To look at the interface without a WhatsApp account, run:

```sh
cargo run --features demo -- --demo
```

[AGENTS.md](AGENTS.md) describes the architecture, [DEMO.md](DEMO.md) the
demo pages, screenshots, and recorded tours, and
[PACKAGING.md](PACKAGING.md) releases and packages.

Native notifications use Fastframe on Linux, macOS and Windows. Whatsay keeps
its account/chat routing, privacy settings, notification limits and sound
previews. Clicks open the announced message; reading a chat withdraws its
tracked notifications. OS permissions and notification presentation still apply.


## More native apps

**Want Spotify just as fast and native?** [Spotifast](https://spotifast.rocks)
is Whatsay's sibling. Both are built on
[fastframe](https://fastframe.dev).

## Whatsay notes

This checkout is the Whatsay fork of ZapFast. It keeps the upstream
features and adds four local changes:

- **Name.** The app, binary, and window title are Whatsay. Config
  directories, login state, the single-instance channel, and the update
  feed keep their upstream ZapFast identities, so an existing setup
  carries over.
- **Proxy form.** Settings > System > Proxy offers a structured form
  (type, server, port, optional user name and password) instead of a
  single address field. It reads and writes the same proxy URL setting,
  so addresses saved by older versions keep working.
- **Chat export.** A chat header's More menu offers Export chat: it
  writes a transcript in the phone's copy format and, optionally, copies
  the chat's downloaded files into a `<chat>_files` folder.
- **Windows installer.** `packaging/windows/whatsay.nsi` builds an NSIS
  installer on Linux with `makensis packaging/windows/whatsay.nsi`
  (run from `packaging/windows/`), after
  `cargo build --release --target x86_64-pc-windows-gnu`. The installer
  is per-user, lets the user pick the data folder, and bundles the
  MinGW runtime DLLs the gnu-target exe needs.

## Acknowledgements

Whatsay uses [whatsapp-rust](https://github.com/oxidezap/whatsapp-rust),
[egui](https://www.egui.rs), [fastframe](https://fastframe.dev), the
[Inter](https://rsms.me/inter/) typeface and Noto Color Emoji (OFL), and
[Lucide](https://lucide.dev) icons (ISC), also used for the chat wallpaper
doodles. The notification sounds are [Pidgin](https://pidgin.im)'s, under the
GPL-2.0 (see `assets/sounds/`).

Whatsay is an unofficial client and is not affiliated with WhatsApp or Meta.
Using an unofficial client may be against WhatsApp's terms of service and
could get an account suspended. Use it at your own risk. WhatsApp is a
trademark of WhatsApp LLC.

Licensed under the [MIT License](LICENSE).

## Star history

<a href="https://www.star-history.com/?repos=zhenglongcy%2Fwhatsay&amp;type=date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=zhenglongcy/whatsay&amp;type=date&amp;theme=dark">
    <img alt="Whatsay GitHub stars over time" src="https://api.star-history.com/chart?repos=zhenglongcy/whatsay&amp;type=date">
  </picture>
</a>
