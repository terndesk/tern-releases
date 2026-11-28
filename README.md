# Terndesk releases

**Terndesk** is a keyboard-first desktop email client for Linux, macOS and Windows. It works with Gmail, Outlook, Microsoft 365, Fastmail, iCloud and most IMAP providers. Your mail lives on your computer, and Terndesk talks straight to your mail provider; no Terndesk server sees your mail.

This repository holds the downloads. The source isn't public.

- Website: https://www.terndesk.com
- Install guide: https://www.terndesk.com/install
- Help: https://www.terndesk.com/help
- Pricing: https://www.terndesk.com/pricing (14-day trial, one payment, no subscription)

## Download

The [latest release](https://github.com/terndesk/tern-releases/releases/latest) has every file:

| System | File |
|---|---|
| macOS 11 or later (Apple Silicon and Intel) | `Terndesk-mac.dmg` |
| Ubuntu 22.04+ and Debian 12+ | `Terndesk-linux-amd64.deb` (ARM64: `Terndesk-linux-arm64.deb`) |
| Fedora and openSUSE | `Terndesk-linux-x86_64.rpm` (ARM64: `Terndesk-linux-aarch64.rpm`) |
| Any other 64-bit Linux | `Terndesk-linux-x86_64.AppImage` (ARM64: `Terndesk-linux-aarch64.AppImage`) |
| Windows 11 | `Terndesk-windows-x64-setup.exe` (ARM64: `Terndesk-windows-arm64-setup.exe`) |

Check the files against `SHA256SUMS.txt` in the same release.

```sh
# Ubuntu and Debian
sudo apt install ./Terndesk-linux-amd64.deb
# Fedora (openSUSE: sudo zypper install)
sudo dnf install ./Terndesk-linux-x86_64.rpm
# Any other Linux
chmod +x Terndesk-linux-x86_64.AppImage && ./Terndesk-linux-x86_64.AppImage
```

On macOS, open the `.dmg` and drag the app to Applications. It is signed and notarized by Apple.

On Windows, a signed installer is coming soon. Until then, Windows may show "Windows protected your PC": choose **More info**, then **Run anyway**.

## New versions

Watch this repository (Releases only) or follow the [releases feed](https://github.com/terndesk/tern-releases/releases.atom).

## Problems and questions

Open an [issue](https://github.com/terndesk/tern-releases/issues), or write to hello@terndesk.com.
