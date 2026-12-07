# Not Plex Server — for Windows

Share the movies, TV shows, courses, music and photos on your PC with the
**[Not Plex app](https://github.com/UAFTV/Not-Plex)** on Android phones, tablets and Fire TV, at home or away.

## ⬇ Download

### [**Download NotPlexServer.exe (latest version)**](https://github.com/UAFTV/Not-Plex-Server/releases/latest/download/NotPlexServer.exe)

Older versions and release notes: [all releases](https://github.com/UAFTV/Not-Plex-Server/releases)

Needs Windows 10 or 11 (64-bit). No admin rights needed to install (only the optional firewall step asks for permission).

## Install

1. Run **NotPlexServer.exe**.
   Windows may show **"Windows protected your PC"** because the file is not code-signed.
   Click **More info → Run anyway**.
2. The setup guide opens the first time and walks you through five steps:
   1. **Install Not Plex Server** — copies it to your user Programs folder and adds Desktop and Start menu shortcuts.
      You can also start it with Windows and allow it through the Windows Firewall.
   2. **Remote access (Tailscale)** — explains why Tailscale is needed and helps you install it.
   3. **Find your media** — searches your drives for video and music folders and lets you add them as libraries
      (Movies, TV Shows, EDU Series, Music…). You can also pick folders yourself.
   4. **Tour of the main page** — step bubbles show what each button does.
   5. **Get the Android / Fire TV app** — opens the [app download page](https://github.com/UAFTV/Not-Plex).

You can run the guide or the step bubbles again any time from **Settings → Setup & help**.

## Why Tailscale?

At home, the app talks to the server over your Wi-Fi. Away from home, your router blocks devices from outside.
**Tailscale** makes a private, encrypted link between your PC and your phone or TV, so the app can reach the server
from anywhere without opening ports on your router. It is free for personal use: install it on the PC and on each
device, and sign in to the same account on all of them. Download: <https://tailscale.com/download>

## Network ports

| Port  | Use                                     |
|-------|-----------------------------------------|
| 32450 | TCP — the app's connection to the server |
| 32451 | UDP — finding the server on the home network |

## Uninstall

**Windows Settings → Apps → Installed apps → Not Plex Server → Uninstall.**
You can keep your settings (libraries, paired devices, watch history) for a later reinstall.
Your media files are never touched.

---

Movie and TV information and images come from TMDB (themoviedb.org).
This product uses the TMDB API but is not endorsed or certified by TMDB.
