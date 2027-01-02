# Fast DL

An Android browser with a built-in download accelerator.

Fast DL splits each download into several parts (1 to 16 connections) and downloads them at the same time, which can be much faster when a server limits the speed of each connection.

![Personal debug release](https://img.shields.io/badge/PERSONAL%20DEBUG%20RELEASE-dc2626?style=for-the-badge&logo=github&logoColor=white)

Personal debug release shared on GitHub mainly for people I know; worked in my testing, no support or auto-updates for app code (WebView updates separately), provided **AS IS** with no blame/liability for issues.



## Features
- Chrome-style interface with a rounded address bar, tabs, and a tab switcher
- Dark mode and light mode
- Download accelerator with 1 to 16 connections
- Pause, resume, and cancel for each download
- Live speed and time-left display
- Background downloads with a notification
- Download confirmation popup before anything starts
- Asks before a page opens pop-ups, redirects, or other apps
- Built-in speed test
- History and bookmarks
- Desktop site mode
- Tablet layout with a side download panel

## Build
The APK is built by GitHub Actions. Open the Actions tab, run "Build APK", and download the FastDL-apk artifact from the finished run.

## Notes
- Downloads are saved to Downloads/FastDL.
- Pausing needs a server that supports resuming.
- Speed depends on your plan and the server. Multiple connections cannot beat your plan's maximum.
