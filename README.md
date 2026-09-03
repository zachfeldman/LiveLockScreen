# GNOME Prism Screensaver

A GNOME Shell extension that plays a user-selected looping video on GNOME's
**real, secure lock screen** — a maintained fork of
[Live Lock Screen](https://github.com/nick-redwill/LiveLockScreen) by
nick-redwill (AGPL-3.0 — see `LICENSE.txt` and `NOTICE.md`).

Originally developed as part of [GNOME Prism](https://github.com/zachfeldman/gnome-prism)
and split out into its own repository so it can be installed, versioned, and
(eventually) published independently.

**This never replaces, weakens, or bypasses GNOME's authentication.** Locking
is always performed by GNOME itself (`Main.screenShield.lock()`); the
extension only changes what's visually shown before you unlock. Interacting
with the keyboard, mouse, touchpad, or touchscreen always reveals GNOME's
normal password prompt.

## What it does

- Plays your chosen video full-screen behind GNOME's lock dialog.
- Optionally rotate between videos in a folder instead of playing a single
  file — sequential (in order, resuming where it left off) or random,
  picking a new one each time the screensaver starts.
- Optional "clean" mode hides the clock, date, and notifications until you
  interact, so only the video shows initially.
- Start it immediately from Quick Settings ("Screensaver") or a configurable
  keyboard shortcut (default `Super+Shift+L`) — both just trigger a normal
  GNOME lock.
- Everything else (loop, scaling, blur/grayscale/pause on prompt,
  disable-on-battery, keep-awake) is configurable in the extension's
  preferences.

## Supported GNOME versions

Declared as GNOME Shell 46–50 in `metadata.json`, inherited from the upstream
Live Lock Screen project's own tested range. This fork has not independently
re-verified every one of those versions; if something breaks on your
version, clean mode and other GNOME-Shell-private-API-dependent behavior are
designed to fail safe back to normal locking (see Known limitations below)
rather than leaving you unable to unlock.

## Dependencies

Requires GStreamer's good/bad/ugly plugins for broad video codec support.
The core elements the extension itself needs (`playbin`, `appsink`,
`videoconvert`, `videoscale`) are part of `gstreamer-plugins-base`, which is
essentially always already installed:

```bash
# Fedora
sudo dnf install gstreamer1-plugins-good gstreamer1-plugins-bad-free \
  gstreamer1-plugins-ugly gstreamer1-plugins-bad-free-extras

# Ubuntu/Debian
sudo apt install gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly
```

## Installation

```bash
git clone https://github.com/zachfeldman/LiveLockScreen.git \
  ~/.local/share/gnome-shell/extensions/gnome-prism-screensaver@zachfeldman

glib-compile-schemas \
  ~/.local/share/gnome-shell/extensions/gnome-prism-screensaver@zachfeldman/schemas

gnome-extensions enable gnome-prism-screensaver@zachfeldman
```

**Log out and back in afterwards** (required on Wayland — and after every
update to the extension — for GNOME Shell to load it).

To update later, `git pull` inside that directory, re-run
`glib-compile-schemas` if the schema changed, then log out and back in.

## Selecting a video

```bash
gnome-extensions prefs gnome-prism-screensaver@zachfeldman
```

Pick a video file on the General page. The extension never copies this file
anywhere; it stays exactly where you put it, and uninstalling never touches
it.

## Starting it manually

- Quick Settings → "Screensaver" (toggle this off in preferences if you don't
  want it shown).
- Keyboard shortcut, default `Super+Shift+L` (configurable, and can be
  disabled entirely in preferences).
- Or just lock normally (`Super+L` / `loginctl lock-session`) — the
  screensaver activates on any lock, not only via the actions above.

## Configuring the shortcut

Open preferences (`gnome-extensions prefs gnome-prism-screensaver@zachfeldman`)
→ Screensaver page → set or clear the shortcut field, and toggle it on/off.

## Disabling or uninstalling

```bash
# Disable without removing:
gnome-extensions disable gnome-prism-screensaver@zachfeldman

# Fully remove (never touches your video file):
gnome-extensions uninstall gnome-prism-screensaver@zachfeldman
```

## Known limitations

- "Clean" mode (hiding the clock/date/notifications) and suppression of
  GNOME's own lock-transition "curtain" (so the video doesn't briefly go
  black right after locking) both rely on private GNOME Shell internals
  that can change between versions. If they're not found, both are silently
  skipped and the screensaver falls back to normal GNOME behavior — locking
  itself is never affected.
- Inherited from upstream: possible audio/video desync after suspend/wake,
  and possible clicking/crackling audio on pause/play.
- Video is decoded and rendered directly inside GNOME Shell's own process
  (see `NOTICE.md` for why); this avoids the cross-process/cross-GPU
  rendering issues the original window-based approach could hit, at the cost
  of a small extra CPU copy per frame to upload decoded frames into the
  Shell's compositor.

## Troubleshooting

```bash
# Confirm the extension is installed and its state:
gnome-extensions info gnome-prism-screensaver@zachfeldman

# Check logs for extension/lock-related messages:
journalctl --user -b | grep -iE 'gnome-prism|screensaver|lock'

# Confirm the required GStreamer element is available:
gst-inspect-1.0 appsink
```

If nothing plays, first confirm `gst-inspect-1.0 appsink` succeeds, then
confirm a video is selected in preferences, then check the journal for
`gnome-prism-screensaver:` log lines and any `In-process pipeline error`
messages.

## Manual test checklist

This feature touches your real lock screen, so verify it end-to-end on a
real GNOME session before relying on it:

1. Install the extension.
2. Log out and back in.
3. Confirm ordinary `Super+L` locking works.
4. Confirm `loginctl lock-session` works.
5. Start the screensaver from Quick Settings.
6. Confirm the video is visible immediately, with no black gap (and, if
   clean mode is enabled, without the clock/date/notifications overlaid).
7. Interact with the keyboard or mouse.
8. Confirm GNOME's real password prompt appears.
9. Unlock successfully.
10. Confirm the extension does not immediately return from unlock-dialog to
    the normal session.
11. Test on AC and on battery.
12. Disable the extension and confirm normal locking still works.
13. Uninstall and confirm no lock-screen functionality is broken.
