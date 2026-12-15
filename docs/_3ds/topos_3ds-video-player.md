---
author: mockmodular
avatar: https://avatars.githubusercontent.com/u/85780766?v=4
categories:
- app
- media
color: '#425254'
color_bg: '#425254'
created: '2026-04-08T13:03:39Z'
description: ' topos — True SBS 3D (and normal 2D) Video Player for 3DS | RGB888,
  MVD Hardware Decode, Smooth & Clean '
download_filter: (3dsx|cia)
download_page: https://github.com/mockmodular/topos_3ds-video-player/releases
downloads:
  topos.cia:
    size: 9978816
    size_str: 9 MiB
    url: https://github.com/mockmodular/topos_3ds-video-player/releases/download/0.12.3.5/topos.cia
github: mockmodular/topos_3ds-video-player
icon: https://raw.githubusercontent.com/mockmodular/topos_3ds-video-player/main/resource/icon.png
image: https://raw.githubusercontent.com/mockmodular/topos_3ds-video-player/main/resource/icon.png
image_length: 5767
layout: app
license: gpl-3.0
license_name: GNU General Public License v3.0
llm_generation: 'yes'
qr:
  topos.cia: https://db.universal-team.net/assets/images/qr/topos-cia.png
source: https://github.com/mockmodular/topos_3ds-video-player
stars: 26
systems:
- 3DS
title: topos_3ds-video-player
update_notes: '<h2 dir="auto">Old 3DS: three decoding threads for software video (MPEG-2
  24 fps target)</h2>

  <ul dir="auto">

  <li>Old 3DS now uses 3 software-decoding threads instead of 2. This matches the
  New 3DS "fake Old 3DS" mode, which is where 800×240 SBS MPEG-2 at 24 fps was previously
  measured to play smoothly.</li>

  <li>Why it was different: the thread count came from the number of CPU cores detected
  at boot, while the core placement followed the (fake-aware) console model. A New
  3DS in fake Old 3DS mode therefore ran 3 threads, but a real Old 3DS ran only 2.</li>

  <li>With 2 threads, FFmpeg''s MPEG-2 slice threading creates a single worker, and
  it was placed on core 1 together with the thread that calls FFmpeg. Both halves
  of every frame were decoded on core 1 (where the app gets at most 80% of the time),
  and core 0 did no video decoding.</li>

  <li>New layout on a real Old 3DS (same as fake Old 3DS mode): core 1 = the decoding
  caller + 1 worker, core 0 = 1 worker. New 3DS is unchanged (core 1 = caller, cores
  0 and 2 = workers).</li>

  <li>Cost: one more thread (64 KB stack) and one more small slice context.</li>

  </ul>

  <h2 dir="auto">Faster UI text drawing (text layout cache)</h2>

  <ul dir="auto">

  <li>UI strings were laid out again (glyph lookup, positions, sheet sorting) on every
  redraw, and each line in the shared text drawer was laid out up to three times,
  with a temporary allocation every time. On Old 3DS this ran on core 0, which now
  also decodes video.</li>

  <li>Strings that have not changed are now laid out once and reused. They are still
  drawn every frame with the same position, color, scale and depth, so the screen
  looks exactly the same and no input, menu, playback or 3D logic was changed.</li>

  <li>The cache compares the full string (not just a hash), clears and refills itself
  when full, and falls back to the previous code path for anything it cannot cache.</li>

  <li>Fixed: on the bottom-screen panel, long text could be cut off when the shared
  text buffer filled up.</li>

  <li>Uses about 190 KB of regular memory.</li>

  </ul>

  <h2 dir="auto">Playback pipeline: event-driven wakeups and packet refill</h2>

  <ul dir="auto">

  <li>The packet reader is now driven by low/high water marks (64/128 compressed packets):
  refill starts as soon as the cache drops below the low mark and stops at the high
  mark, instead of polling for a half-empty cache.</li>

  <li>The conversion thread is woken by an event when a decoded frame is ready or
  a texture slot is released, replacing a blind 5 ms poll (up to 5 ms of extra latency
  per frame and ~200 wakeups per second on core 0).</li>

  <li>The dispatcher thread waits on its notification queue while the video decoder
  is busy, replacing a 1 ms sleep poll (~1000 wakeups per second at the highest priority
  on core 0).</li>

  <li>Texture slots are released after the GPU has finished with them, and the texture
  ring now has 6 slots instead of 4.</li>

  <li>The decoded-frame cap is 64 (was 128), and the software-decoder backlog throttle
  was removed.</li>

  </ul>

  <h2 dir="auto">Stability fixes</h2>

  <ul dir="auto">

  <li>Seeking: if reopening the file fails (for example, the SD card was removed or
  the file was deleted), playback now stops with the "Unable to open file" message
  instead of hanging in seeking/buffering.</li>

  <li>Seeking: fixed a crash risk where the audio resampler cache could be freed while
  the audio thread was still using it.</li>

  <li>Y2R color conversion: every wait is now checked; on a timeout the conversion
  is canceled and reported instead of using an incomplete image.</li>

  <li>Hardware H.264 (New 3DS): files whose codec header the hardware path cannot
  handle (not one SPS/PPS with 4-byte NAL lengths) now fall back to software decoding
  instead of failing.</li>

  <li>If a decode request cannot be queued, the packet is released and skipped, so
  playback can no longer stall waiting for a frame that will never come.</li>

  <li>The decoded-frame queue limit now uses the per-session maximum instead of a
  fixed constant (software and hardware paths).</li>

  <li>A/V sync now uses a freshly computed audio position right before each video-timing
  decision.</li>

  <li>Added the missing memory barriers between the conversion and drawing threads
  for texture slot handoff.</li>

  <li><code class="notranslate">linearRealloc(ptr, 0)</code> now returns NULL instead
  of a freed pointer.</li>

  <li>Removed an SBS 3D buffer that was allocated but never used (about 375 KB of
  linear memory at 800×240, about 4 MB at 1920×1080).</li>

  </ul>

  <h2 dir="auto">System</h2>

  <ul dir="auto">

  <li>The bottom-screen backlight is controlled from the main loop, including the
  5-second auto-dim timer. The background thread that polled battery and Wi-Fi status
  every cycle was removed.</li>

  <li>The system APT event thread runs at a fixed priority above the playback threads.</li>

  </ul>

  <h2 dir="auto">Notes for testing</h2>

  <ul dir="auto">

  <li>If you switch the fake console model in settings, restart the app before testing.
  The decoding core layout is applied only at startup.</li>

  <li>Old 3DS testers: please report whether 800×240 SBS 3D MPEG-2 at 24 fps plays
  to the end without the picture falling behind the audio, and the C0/C1 CPU usage
  shown on the bottom screen.</li>

  </ul>

  <h2 dir="auto">Validation</h2>

  <ul dir="auto">

  <li>Built and linked with devkitARM using the project''s full warning set: 0 errors,
  0 warnings.</li>

  <li>Text layout cache: 17 host-side tests passed under AddressSanitizer and UndefinedBehaviorSanitizer
  (hits, misses, refill when full, long strings, empty strings, embedded NUL, multi-byte
  UTF-8).</li>

  <li>Decoder core placement was checked by running the project''s own core-assignment
  code on a host for real Old 3DS, fake Old 3DS mode and New 3DS. The thread count
  was confirmed in the built ELF.</li>

  <li>Hardware H.264 header check: tested with the codec headers of the bundled H.264
  sample files (still use hardware decoding) and with invalid headers (fall back to
  software).</li>

  <li><strong>On-device validation of this build is still pending</strong>, including
  Old 3DS 24 fps MPEG-2 playback.</li>

  </ul>

  <h2 dir="auto">Download</h2>

  <ul dir="auto">

  <li><code class="notranslate">topos.cia</code></li>

  </ul>'
updated: '2026-12-15T14:14:01Z'
version: 0.12.3.5
version_title: topos 0.12.3.5
---
