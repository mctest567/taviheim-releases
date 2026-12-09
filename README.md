# Taviheim releases

**A Linux desktop wrapper for running WhatsApp Web.**

This repository is the public distribution channel for Taviheim. It contains release downloads, checksums, installation guidance, and the corresponding source archive without exposing the private development repository and its working history.

Taviheim opens the official WhatsApp Web service in a compact Linux desktop window. It adds system-tray controls, notifications, native file handling, screenshots, privacy controls, a screen lock, gaming-aware quiet behavior, and configurable graphics settings. It does not implement WhatsApp's messaging APIs, automate sign-in, or ask for a WhatsApp password. Sign in by scanning the QR code shown by WhatsApp Web.

## Why Taviheim exists

Many Linux users want WhatsApp Web available as a separate desktop application without dedicating a full browser window to it. Taviheim is designed to stay small, predictable, and easy to control while fitting into KDE Plasma, GNOME, Xfce, Cinnamon, MATE, Budgie, LXQt, and other Qt-capable desktops.

Graphics stability is a specific design goal. Taviheim recommends software rendering for gaming sessions so the wrapper does not compete unnecessarily for GPU time with a graphics-intensive game. GPU acceleration is optional for users who need better video or call performance. Gaming-aware quiet mode can pause desktop notifications while GameMode or a configured game process is active.

These settings are intended to reduce GPU contention and the chance that the wrapper contributes to NVIDIA or other graphics-stack glitches; they cannot guarantee stability for every driver, desktop, game, or Qt WebEngine build.

## Included features

- System tray, notifications, start-hidden and close-to-tray behavior.
- Single-instance activation and external links opened in the default browser.
- Clipboard image paste, drag and drop, native file selection, and downloads.
- Grouped toolbar for page, privacy, capture, files, encryption, and settings.
- Privacy lock using desktop authentication to cover the WhatsApp view.
- Screenshot capture, area selection, copy-to-clipboard, PNG saving, and annotation.
- Optional notification preview hiding, scheduling, link review, and limited filters.
- Configurable software or GPU rendering with a restart to apply changes.
- Experimental manual text and file encryption with per-contact labels stored in the desktop keyring.

## WhatsApp Web compatibility

Taviheim displays the official WhatsApp Web site using the Qt WebEngine supplied by the Linux distribution. WhatsApp controls browser support, account eligibility, feature rollouts, calls, media playback, and other service behavior. Taviheim cannot add a feature that WhatsApp Web does not expose or guarantee that a feature will remain available.

Taviheim is an unofficial third-party project. It is not affiliated with, endorsed by, or sponsored by WhatsApp or Meta. WhatsApp Web remains subject to WhatsApp's own privacy practices and terms.

## Latest release: 0.1.22

The [v0.1.22 release](https://github.com/mctest567/taviheim-releases/releases/tag/v0.1.22) currently includes:

- Debian/Ubuntu: `taviheim_0.1.22-1_all.deb`
- AppImage: `taviheim-0.1.22-x86_64.AppImage`
- Source archive: `taviheim-0.1.22.tar.gz`
- `SHA256SUMS`

The Fedora RPM, Arch package, and Flatpak are also published in the original project release while this public distribution repository is being expanded.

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
