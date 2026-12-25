---
author: Just-a-Spider
avatar: https://avatars.githubusercontent.com/u/120763283?v=4
categories:
- utility
created: '2025-02-10T01:38:42Z'
description: Vide-coded app that allows to see RAM, GPU and CPU stats from a linux
  PC in a browser or a 3DS console.
download_page: https://github.com/Just-a-Spider/SysMon/releases
downloads:
  SHA256SUMS.txt:
    size: 559
    size_str: 559 Bytes
    url: https://github.com/Just-a-Spider/SysMon/releases/download/v0.3.6/SHA256SUMS.txt
  sysmon-3ds.3dsx:
    size: 4517568
    size_str: 4 MiB
    url: https://github.com/Just-a-Spider/SysMon/releases/download/v0.3.6/sysmon-3ds.3dsx
  sysmon-3ds.cia:
    size: 4580288
    size_str: 4 MiB
    url: https://github.com/Just-a-Spider/SysMon/releases/download/v0.3.6/sysmon-3ds.cia
  sysmon-server-0.3.6-1_amd64.deb:
    size: 4339288
    size_str: 4 MiB
    url: https://github.com/Just-a-Spider/SysMon/releases/download/v0.3.6/sysmon-server-0.3.6-1_amd64.deb
github: Just-a-Spider/SysMon
icon: https://raw.githubusercontent.com/Just-a-Spider/SysMon/refs/heads/main/sysmon-3ds/icon.png
image: https://raw.githubusercontent.com/Just-a-Spider/SysMon/refs/heads/main/sysmon-3ds/banner.png
image_length: 14209
layout: app
license: mit
license_name: MIT License
llm_generation: 'yes'
qr:
  sysmon-3ds.cia: https://db.universal-team.net/assets/images/qr/sysmon-3ds-cia.png
screenshots:
- description: Sysmon
  url: https://db.universal-team.net/assets/images/screenshots/sysmon/sysmon.png
source: https://github.com/Just-a-Spider/SysMon
stars: 6
systems:
- 3DS
title: SysMon
unique_ids:
- '0x1337'
update_notes: '<h2 dir="auto">What''s New in v0.3.6</h2>

  <h3 dir="auto">Linux Compatibility &amp; Stability</h3>

  <ul dir="auto">

  <li><strong>Better Linux distro support:</strong> Fixed missing system tray dependencies
  in <code class="notranslate">.deb</code>, <code class="notranslate">.rpm</code>,
  and Arch packages, and verified installation across Debian 13 (Trixie), Ubuntu 24.04,
  Fedora, and Arch Linux.</li>

  <li><strong>No more crashes without a system tray:</strong> <code class="notranslate">sysmon-server</code>
  now runs cleanly in headless mode or desktop environments without a system tray
  (such as Q4OS / Trinity) instead of crashing on startup.</li>

  <li><strong>Virtual controller without <code class="notranslate">sudo</code>:</strong>
  Installing the <code class="notranslate">.deb</code> package now automatically configures
  <code class="notranslate">/dev/uinput</code> permissions.</li>

  <li><strong>Improved Linux hardware sensors:</strong> Added support for open-source
  NVIDIA (<code class="notranslate">nouveau</code>) GPU sensors and improved CPU package
  temperature detection.</li>

  </ul>

  <h3 dir="auto">Visual Refresh (3DS &amp; Web)</h3>

  <ul dir="auto">

  <li><strong>New SYSMON / KUMO theme:</strong> Added the new SYSMON color theme to
  the 3DS app and redesigned the web dashboard &amp; configuration interface to match.</li>

  <li><strong>Updated 3DS branding:</strong> Refreshed the 3DS app icon and banner.</li>

  </ul>

  <p dir="auto"><strong>Full Changelog</strong>: <a class="commit-link" href="https://github.com/Just-a-Spider/SysMon/compare/v0.3.5...v0.3.6"><tt>v0.3.5...v0.3.6</tt></a></p>'
updated: '2026-12-17T02:21:18Z'
version: v0.3.6
version_title: v0.3.6
wiki: https://github.com/Just-a-Spider/SysMon/wiki
---
**IMPORTANT: This app requires the companion server to be running on your PC!**

SysMon is a hardware monitor and macro executor that turns your Nintendo 3DS into a secondary dashboard for your PC.

### Features
* **Live Telemetry:** View your PC's CPU/GPU temperatures, RAM usage, and Fan speeds in real-time on the top screen.
* **Process Manager:** View the heaviest processes running on your PC and tap them to instantly kill frozen applications.
* **Productivity:** Includes a built-in Pomodoro timer to help you focus.
* **Media Controls:** Native MPRIS integration to play, pause, and skip music running on your host system.
* **Custom Macros:** Map your physical 3DS buttons (A, B, X, Y) or on-screen touch buttons to execute bash scripts, terminal commands, or keyboard shortcuts directly on your PC.

**Setup Instructions:**
To use this app, you must download and run the lightweight `sysmon-server` background service on your PC (currently supports Linux).

Visit the official [GitHub Repository](https://github.com/Just-a-Spider/SysMon) to download the server and for complete configuration instructions