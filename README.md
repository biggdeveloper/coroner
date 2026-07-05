<div align="center">

# ⚕ Coroner

### Tells you *why* any app on your PC just crashed — in plain English, with a notification.

[![Download](https://img.shields.io/badge/⬇%20Download%20for%20Windows-CoronerSetup.exe-ff4d4d?style=for-the-badge)](https://github.com/biggdeveloper/coroner/releases/latest/download/CoronerSetup.exe)
[![Latest release](https://img.shields.io/github/v/release/biggdeveloper/coroner?style=for-the-badge&color=15171c)](https://github.com/biggdeveloper/coroner/releases/latest)

</div>

---

Coroner sits quietly in your system tray and watches Windows for app crashes and
freezes. The moment something dies, it pops a notification like:

> **Discord crashed — access violation**
> The fault happened in `nvwgf2umx.dll` — your NVIDIA graphics driver. This points
> at your driver, not Discord itself. Try updating (or rolling back) your driver.

No jargon, no crash dumps, no digging through Event Viewer. Just a straight answer
and what to try next.

![Coroner](screenshot.png)

## Features

- **Catches any app that crashes or freezes** — reads the reports Windows already
  writes, so it works for every app, not just ones built for it.
- **Explains it in plain English** — translates cryptic exception codes and DLL
  names into "here's what broke and whose fault it is."
- **Points the finger correctly** — knows the difference between a bug in the app,
  a bad graphics driver, an overlay/antivirus corrupting memory, or a .NET error.
- **Instant notifications** — a toast the moment it happens.
- **Searchable crash history** — every crash logged, with a "seen N× on this PC"
  counter so repeat offenders stand out.
- **Stays out of your way** — lives in the tray, starts with Windows, sips
  resources.

## Download & install

1. **[⬇ Download CoronerSetup.exe](https://github.com/biggdeveloper/coroner/releases/latest/download/CoronerSetup.exe)**
2. Run it — it's a per-user install, so **no admin / UAC prompt**.
3. Leave "Start automatically when Windows starts" ticked and you're done.

Coroner then updates itself: when a new version rolls out, you'll get a popup with
a one-click download.

To remove it: **Settings → Apps → Coroner → Uninstall**. Your crash history is
left untouched.

## Requirements

- Windows 10 or 11 (64-bit)
- That's it — Python is not required; everything is bundled.

## FAQ

**Does it send my data anywhere?** No. Everything stays on your PC. The only
network call is a version check to see if an update is available.

**Is it open source?** No — Coroner is free to use but closed source.

---

<sub>© 2026 biggdeveloper. All rights reserved. Coroner is provided free of charge, as-is, without warranty.</sub>
