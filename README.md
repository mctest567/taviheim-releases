<p align="center"><img src="docs/branding/taviheim.png" width="128" height="128" alt="Taviheim logo"></p>
<h1 align="center">Taviheim</h1>
<p align="center"><strong>Unofficial WhatsApp Web App for Linux</strong><br>
<em>Privacy-conscious. Gaming-friendly. Built for Linux.</em></p>

<p align="center">
  <a href="https://github.com/mctest567/taviheim-releases/releases/latest"><img alt="Download Taviheim" src="https://img.shields.io/badge/Download-Linux-007860"></a>
  <a href="https://github.com/mctest567/taviheim-releases/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/mctest567/taviheim-releases?label=version&amp;color=007860"></a>
  <a href="https://www.gnu.org/licenses/gpl-3.0.html"><img alt="Licence GPL 3.0" src="https://img.shields.io/badge/licence-GPL--3.0-34505b"></a>
  <a href="https://github.com/mctest567/taviheim-releases#installation"><img alt="Debian, Fedora, Arch, Flatpak, Snap and AppImage" src="https://img.shields.io/badge/Linux-DEB%20%C2%B7%20RPM%20%C2%B7%20Arch%20%C2%B7%20Flatpak%20%C2%B7%20Snap%20%C2%B7%20AppImage-34505b"></a>
</p>

<p align="center"><a href="docs/user-guide.md">User guide</a> · <a href="https://github.com/mctest567/taviheim-releases#installation">Installation</a> · <a href="https://github.com/mctest567/taviheim-releases/issues">Report an issue</a></p>


This repository is the public distribution channel for Taviheim. It contains release downloads, checksums, installation guidance, and the corresponding source archive. The release page is the canonical download location; development work remains separate.

Taviheim opens the official WhatsApp Web service in a compact Linux desktop window. It adds system-tray controls, notifications, native file handling, screenshots, privacy controls, a screen lock, gaming-aware quiet behavior, and configurable graphics settings. It does not implement WhatsApp's messaging APIs, automate sign-in, or ask for a WhatsApp password. Sign in by scanning the QR code shown by WhatsApp Web.

## Why Taviheim exists

Many Linux users want WhatsApp Web available as a separate desktop application without dedicating a full browser window to it. Taviheim is designed to stay small, predictable, and easy to control while fitting into KDE Plasma, GNOME, Xfce, Cinnamon, MATE, Budgie, LXQt, and other Qt-capable desktops.

Graphics stability is a specific design goal. Taviheim recommends software rendering for gaming sessions so the wrapper does not compete unnecessarily for GPU time with a graphics-intensive game. GPU acceleration is optional for users who need better video or call performance. Gaming-aware quiet mode can pause desktop notifications while GameMode or a configured game process is active.

These settings are intended to reduce GPU contention and the chance that the wrapper contributes to NVIDIA or other graphics-stack glitches; they cannot guarantee stability for every driver, desktop, game, or Qt WebEngine build.

## User guide

[Read the Taviheim user guide](docs/user-guide.md) for setup, gaming settings, privacy, file transfers and troubleshooting.

**Custom tray icon (v0.1.24)** — Open **Settings → Tray icon → Choose…**, select a local PNG or SVG (up to 2 MiB, 4096 × 4096), check the preview and click **Save**. The launcher and taskbar keep the Taviheim logo. Choose **Reset → Save** to restore the default tray icon.

## Included features

### Desktop integration

- System tray controls, notifications, start-hidden, and close-to-tray behavior.
- Single-instance activation so a second launch focuses the existing window.
- External links open in the user's default browser instead of spawning blank wrapper windows.
- Desktop launcher, taskbar identity, settings dialog, About dialog, and diagnostics.

### Chat and media workflows

- Clipboard image paste and drag and drop into WhatsApp Web.
- Native file selection through the paperclip workflow.
- Downloads with the sender's suggested filename and extension where WhatsApp provides them.
- A downloads panel and external browser handling for links.
- Grouped toolbar for Page, Privacy, Capture, Files, Encryption, and Settings.

### Privacy and safety controls

- Privacy lock that covers the WhatsApp view and requires desktop authentication to reveal it.
- Hidden notification previews, notification pause and scheduling controls.
- Link review before opening external destinations.
- Optional limited tracker and advertising filters, disabled by default.
- Camera and microphone permissions limited to WhatsApp; other website permissions are denied.
- Screen-sharing prompts that let the user choose a display or window.

### Screenshot tools

- Capture the visible WhatsApp page or select an area within a chat.
- Copy the selection to the clipboard.
- Save the selection as a PNG file.
- Annotate the selected area before copying or saving it.

### Graphics and gaming controls

- Software rendering mode recommended for gaming sessions.
- Optional GPU acceleration for users who need better video or call performance.
- Restart-required graphics setting so the rendering policy is explicit and predictable.
- Gaming-aware quiet mode that can pause notifications while GameMode is active or a configured game process is running.
- Configurable game processes, launchers, or Steam app IDs; Taviheim does not alter game launch options or graphics settings.

### Experimental manual encryption

- Encrypt and decrypt manually selected text blocks.
- Encrypt and decrypt attached files using `.tavienc` files.
- Save a passphrase under a contact or group label in the desktop keyring.
- Select saved labels from an editable contact/group dropdown.

## Why encryption is included

WhatsApp already provides its own end-to-end encryption for WhatsApp messages.
Taviheim's experimental encryption is an optional second layer for people who
want selected text or files to remain protected even after they are copied out
of the chat, saved locally, forwarded, or handled by another workflow.

The sender encrypts the content in Taviheim, copies the ciphertext into
WhatsApp or attaches the `.tavienc` file, and shares the passphrase through a
separate trusted channel. The recipient needs Taviheim, the complete encrypted
content, and the same passphrase to decrypt it. Passphrases can be saved locally
in the desktop keyring under a user-defined contact or group label.

This feature is deliberately manual and experimental. It does not identify the
active WhatsApp recipient, verify a contact's identity, hide WhatsApp metadata,
or replace WhatsApp's end-to-end encryption. The encryption implementation has
not been independently audited. Do not send the passphrase in the same chat as
the encrypted content, and use the feature only when the additional workflow is
worth the operational overhead.

## WhatsApp Web compatibility

Taviheim displays the official WhatsApp Web site using the Qt WebEngine supplied by the Linux distribution. WhatsApp controls browser support, account eligibility, feature rollouts, calls, media playback, and other service behavior. Taviheim cannot add a feature that WhatsApp Web does not expose or guarantee that a feature will remain available.

Taviheim is an unofficial third-party project. It is not affiliated with, endorsed by, or sponsored by WhatsApp or Meta. WhatsApp Web remains subject to WhatsApp's own privacy practices and terms.

## Development note

Taviheim was developed with AI-assisted programming, iterative testing, and
human review. It remains an experimental third-party wrapper. Users should
report reproducible problems through the project issue tracker with the Linux
distribution, desktop session, package format, and Taviheim version.

## Installation

[Download the latest release](https://github.com/mctest567/taviheim-releases/releases/latest). Version 0.1.24 adds Taviheim artwork and a custom tray icon picker with preview and reset.

Choose one package and run its command from the download directory.

| Package | Command |
| --- | --- |
| [Debian / Ubuntu](https://github.com/mctest567/taviheim-releases/releases/download/v0.1.24/taviheim_0.1.24-1_all.deb) | `sudo apt install ./taviheim_0.1.24-1_all.deb` |
| [Fedora](https://github.com/mctest567/taviheim-releases/releases/download/v0.1.24/taviheim-0.1.24-1.noarch.rpm) | `sudo dnf install ./taviheim-0.1.24-1.noarch.rpm` |
| [Arch Linux](https://github.com/mctest567/taviheim-releases/releases/download/v0.1.24/taviheim-0.1.24-1-any.pkg.tar.zst) | `sudo pacman -U ./taviheim-0.1.24-1-any.pkg.tar.zst` |
| [Flatpak (x86-64)](https://github.com/mctest567/taviheim-releases/releases/download/v0.1.24/taviheim-0.1.24-1-x86_64.flatpak) | `flatpak install --user ./taviheim-0.1.24-1-x86_64.flatpak` |
| [AppImage (x86-64)](https://github.com/mctest567/taviheim-releases/releases/download/v0.1.24/taviheim-0.1.24-x86_64.AppImage) | `chmod +x ./taviheim-0.1.24-x86_64.AppImage` |
| [Snap (experimental)](https://github.com/mctest567/taviheim-releases/releases/download/v0.1.24/taviheim_0.1.24-1_amd64.snap) | `sudo snap install --dangerous ./taviheim_0.1.24-1_amd64.snap` |

Run the AppImage with `./taviheim-0.1.24-x86_64.AppImage` after making it executable. It requires system Python and Qt WebEngine. Launch Flatpak with `flatpak run io.github.mctest567.taviheim`.

The experimental Snap is a local installation. The `--dangerous` flag allows installation without a Snap Store signature. Desktop integration may be limited by confinement. Verify it with `sha256sum -c SHA256SUMS.snap`.

Download [SHA256SUMS](https://github.com/mctest567/taviheim-releases/releases/download/v0.1.24/SHA256SUMS) alongside your package and run `sha256sum --ignore-missing -c SHA256SUMS`. Check for an OK result for your file.

Use [taviheim-0.1.24.tar.gz](https://github.com/mctest567/taviheim-releases/releases/download/v0.1.24/taviheim-0.1.24.tar.gz) for the application source. GitHub’s automatic archives contain the distribution repository.

## Licensing and notices

Taviheim is licensed under GPL-3.0. The source archive corresponding to each release is provided with the release. Qt WebEngine, Chromium, and other dependencies remain under their respective upstream licenses. See `LICENSE` and `NOTICE` for details.

