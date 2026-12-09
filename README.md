# Taviheim releases

**A Linux desktop wrapper for running WhatsApp Web.**

This repository is the public distribution channel for Taviheim. It contains release downloads, checksums, installation guidance, and the corresponding source archive. The release page is the canonical download location; development work remains separate.

Taviheim opens the official WhatsApp Web service in a compact Linux desktop window. It adds system-tray controls, notifications, native file handling, screenshots, privacy controls, a screen lock, gaming-aware quiet behavior, and configurable graphics settings. It does not implement WhatsApp's messaging APIs, automate sign-in, or ask for a WhatsApp password. Sign in by scanning the QR code shown by WhatsApp Web.

## Why Taviheim exists

Many Linux users want WhatsApp Web available as a separate desktop application without dedicating a full browser window to it. Taviheim is designed to stay small, predictable, and easy to control while fitting into KDE Plasma, GNOME, Xfce, Cinnamon, MATE, Budgie, LXQt, and other Qt-capable desktops.

Graphics stability is a specific design goal. Taviheim recommends software rendering for gaming sessions so the wrapper does not compete unnecessarily for GPU time with a graphics-intensive game. GPU acceleration is optional for users who need better video or call performance. Gaming-aware quiet mode can pause desktop notifications while GameMode or a configured game process is active.

These settings are intended to reduce GPU contention and the chance that the wrapper contributes to NVIDIA or other graphics-stack glitches; they cannot guarantee stability for every driver, desktop, game, or Qt WebEngine build.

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

## Latest release: 0.1.22

The [v0.1.22 release](https://github.com/mctest567/taviheim-releases/releases/tag/v0.1.22) currently includes:

- Debian/Ubuntu: `taviheim_0.1.22-1_all.deb`
- AppImage: `taviheim-0.1.22-x86_64.AppImage`
- Source archive: `taviheim-0.1.22.tar.gz`
- `SHA256SUMS`

This public release currently provides Debian/Ubuntu, AppImage, and source downloads. RPM, Arch, and Flatpak builds will be added here when their release artifacts have been rebuilt and verified against the same source revision. Do not use an unreleased or development build as a substitute for these packages.

For problems with a published build, use the [public issue tracker](https://github.com/mctest567/taviheim-releases/issues). Include the Taviheim version, package format, Linux distribution and version, desktop session, graphics mode, and a short reproduction.

### Debian/Ubuntu

```bash
wget https://github.com/mctest567/taviheim-releases/releases/download/v0.1.22/taviheim_0.1.22-1_all.deb
sudo apt install ./taviheim_0.1.22-1_all.deb
```

### AppImage

```bash
wget https://github.com/mctest567/taviheim-releases/releases/download/v0.1.22/taviheim-0.1.22-x86_64.AppImage
chmod +x taviheim-0.1.22-x86_64.AppImage
./taviheim-0.1.22-x86_64.AppImage
```

The AppImage carries the Taviheim launcher and assets; Qt WebEngine and Python remain distribution dependencies. The Debian package or Flatpak is a better fit when you want a more self-contained installation.

## Licensing and notices

Taviheim is licensed under GPL-3.0. The source archive corresponding to each release is provided with the release. Qt WebEngine, Chromium, and other dependencies remain under their respective upstream licenses. See `LICENSE` and `NOTICE` for details.

