<p align="center"><img src="branding/taviheim.png" width="72" height="72" alt="Taviheim logo"></p>

# Taviheim user guide

**Version 0.1.24** · [Download packages](https://github.com/mctest567/taviheim-releases/releases/latest) · [Report a problem](https://github.com/mctest567/taviheim-releases/issues)

Taviheim is an independent Linux wrapper for WhatsApp Web. It is unaffiliated with WhatsApp or Meta. Your phone links the desktop session, and WhatsApp controls which web features your account receives.

## Install and link your phone

1. Choose one package from the [installation table](https://github.com/mctest567/taviheim-releases#installation). Check its checksum before installing. On Ubuntu, open a terminal in the download folder and run `sudo apt install ./taviheim_0.1.24-1_all.deb`.
2. Launch **Taviheim** from the applications menu. For AppImage, make the file executable and open it directly.
3. On your phone, open WhatsApp → **Linked devices** → **Link a device**. Scan the QR code inside Taviheim. Keep that code private.
4. Send a test message and check a notification. Your linked session normally persists across restarts. To revoke it, select the session under **Linked devices** on your phone and log out.

## Customize the tray icon

1. Open **Settings** at the right end of the toolbar.
2. Beside **Tray icon**, click **Choose…** and select a trusted local PNG or SVG. Use a square, high-contrast image with a transparent background for small panels. The file must be at most 2 MiB and neither dimension can exceed 4096 pixels.
3. Check the preview and click **Save**. The tray updates immediately. Taviheim stores a small PNG copy in local settings, so you can move the original.
4. To restore the Taviheim logo, click **Reset** and then **Save**. **Cancel** discards pending changes.

The launcher and taskbar keep Taviheim branding. The picker only changes the notification area. If you see no tray, check Plasma's hidden items or enable an AppIndicator-compatible extension on GNOME. Confirm the tray is accessible before enabling **Start hidden in the system tray** or **Close window to tray**. Use the tray menu to quit fully.

## Work with chats and files

- **Reload** refreshes WhatsApp Web. Save unfinished work first.
- **Screenshot** captures the WhatsApp page or a selected area. Drag across the relevant part of the chat, then copy the image or save it. Check the selection for private details before pasting it into another conversation.
- To share a file, drag it into a chat or use WhatsApp’s attachment control. Check the recipient and preview before sending. Use the download action on received media and **Downloads** to review transfers.
- External links open in your default browser. Under **Privacy**, enable link review to inspect the destination. Removing tracking parameters can break links, so check the domain before deciding whether to open the original.

## Notifications and games

Enable notifications in both Taviheim and your desktop settings. Hide names and previews on shared screens. For quiet hours, choose distinct start and end times.

In **Settings**, enable automatic notification pauses during gaming. Use GameMode detection or add an application or process for your game. For a custom process, use its executable name instead of a personal home-directory path. Test with the game running and again after it exits. Gaming mode controls notifications. It does not suspend WhatsApp or cap resource use.

Leave GPU acceleration off initially, especially on multi-monitor systems where games have shown frame skips. If video playback is choppy or CPU usage is high, enable acceleration, restart fully, and compare the same workload. Revert and restart if blank windows or stuttering appear.

## Privacy and locking

Use **Lock** before stepping away. Unlock through the desktop authentication prompt. Check that your desktop authentication agent works before relying on this feature. Lock the entire desktop when leaving the computer unattended.

The privacy controls can restrict selected tracking domains and third-party storage. They cannot prevent all data collection by WhatsApp. If a feature stops working, reverse the most recent setting and reload. To verify a contact, compare the chat security code with them through a trusted channel.

## Experimental encryption

Both participants need compatible tools and the same strong passphrase. Exchange the passphrase through a separate trusted channel. Try a harmless test first.

- **Encrypt** text in Taviheim, copy the complete encrypted block and send it in WhatsApp. The recipient pastes the whole block into **Decrypt** and enters the passphrase.
- **Encrypt file** creates an encrypted copy. Attach that copy as a document. The recipient downloads it and uses **Decrypt file** to save the original contents. Keep the original until recovery is confirmed.
- To remember a passphrase, enter a contact or group label and enable desktop keyring storage. Later, select the label and use **Load saved**. **Forget saved** removes the saved entry. Labels are manual and do not verify the chat recipient.

This optional layer is experimental. It cannot protect an unlocked device, clipboard history or unencrypted copies. Losing the passphrase can make the content unrecoverable.

## Troubleshooting and updates

Missing calls or unsupported media can depend on WhatsApp's rollout, Qt WebEngine and codecs. Compare with WhatsApp Web in a current browser. For a blank window after a graphics change, disable acceleration if Settings is accessible and restart.

Install updates using the same package format. For a bug report, include the version, desktop, Wayland or X11 session, graphics setting and steps to reproduce. Review **Settings → Copy system diagnostics** before sharing. Remove personal details, chat content, QR codes and secrets.
