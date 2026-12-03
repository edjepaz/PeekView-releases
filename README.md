# PeekView

A lightweight, borderless Windows desktop player for YouTube videos and web pages — paste a link and watch, with no browser chrome around it.

## What it does

- **Paste-to-play** — press `Ctrl+V` with a YouTube or web page URL anywhere in the app (or type it into the input field). `Ctrl+Shift+N` opens an additional floating window.
- **Floating windows** — each window is independent, can show different videos or pages, and can be resized, dragged, minimized, always-on-top, or fullscreen-toggled right from the desktop.
- **Bookmarks panel** — a slim handle on the right edge holds bookmarks for the videos and pages you keep coming back to, plus a home button and a new-window button.
- **Aspect-correct viewing** — YouTube windows lock to the video's real aspect ratio as soon as metadata arrives; web pages stay freely resizable.
- **Autofill history** — idle windows suggest previously visited links as you type.
- **Browser-style zoom** — on web pages, `Ctrl+scroll` or `Ctrl+=` / `Ctrl+-` / `Ctrl+0` zooms in, zooms out, or resets to 100%. The zoom for each page is remembered and restored when you open it again, including when navigating within the page. (Zoom does not apply to YouTube player windows.)
- **Remembered sessions** — cookies, logins, and localStorage persist between launches, so signed-in web pages stay signed in.
- **Automatic updates** — installed copies check this repository for a new release and prompt you to restart when one is available.

## Install

1. Go to the [latest release](https://github.com/edjepaz/PeekView-releases/releases/latest) and download `PeekView-Setup-<version>.exe`.
2. Run the installer. PeekView installs per-user (no admin needed) and offers a desktop shortcut.
3. Launch PeekView, copy a YouTube video or web page URL (e.g. from a browser or search results), and press `Ctrl+V`.

The installer is unsigned, so Windows may warn about the source. PeekView reads only URLs you paste and never evals remote code. Update checksums are published with each release in its update metadata (latest.yml).

## Updating

Installed copies check this repo about 10 seconds after startup. When an update downloads, PeekView asks whether you want to restart now or later; if you quit before restarting, the update installs on next quit. Updates fail silently and never block the app.

You can always install the newest version manually by downloading from the [latest release](https://github.com/edjepaz/PeekView-releases/releases/latest).

## Uninstall

Uninstall through Windows Settings > Apps > PeekView. The app is per-user with no admin rights required. Your remembered data (bookmarks, history, saved sessions) lives in the PeekView user data directory under your profile's local app data and is removed only if you delete it yourself.

## Important notes

- The embedded player includes YouTube's official player UI — ads, titles, consent messages, and branding are retained and not hidden.
- Videos that are private, age-restricted, region-restricted, or DRM-protected may not play due to YouTube's own restrictions.
- This repository contains the released binaries and release metadata only. The source lives in a private repository and is never published here.

## Getting help

Open an issue on the [public releases repository](https://github.com/edjepaz/PeekView-releases/issues) — the source code repo is private, so issues here are the public channel.

