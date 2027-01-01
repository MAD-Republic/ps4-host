# ps4-host

A PlayStation 4 jailbreak host: open the page in the console's browser, pick the
firmware, and the matching exploit chain runs and loads GoldHEN.

Live site: **https://mad-republic.github.io/ps4-host/**

## How to use it

1. On the PS4: **Settings → System Software → Console Information**. Note the firmware.
2. Save your game and close every app. A jailbreak can crash or freeze the console.
3. Open the console browser and go to the link above.
4. Pick your firmware (the page also reads it from the console by itself), then
   **Prepare offline cache** once, while online.
5. After that the console can go offline and the same page still runs.
6. Turn the console's automatic updates off, and do not sign in to PSN while the
   jailbreak is running.

## Firmware

| Firmware | Chain |
|---|---|
| 5.05 | BPF Double Free |
| 6.72 | Bad Hoist / CSSFontFace |
| 7.00 – 7.55 | PSFree + Lapse |
| 8.00 – 8.52 | PSFree + Lapse |
| 9.00 – 9.60 | PSFree + Lapse, CSSFontFace |
| 10.00 – 10.71 | Wobkot / Slopkit |
| 11.00 – 11.52 | Wobkot / Slopkit |
| 12.00 – 12.52 | Wobkot + Afterglow |
| 13.00 – 13.52 | Slopkit + Relapse |
| 14.00 – 14.02 | Slopkit + Afterglow |

Anything newer than 14.02 has no public browser chain in this build.

## What is in here

- `index.html` — the landing page: firmware buttons, status line, offline-cache
  preparation, warning.
- `webkitty/` — [WebKitty](https://github.com/ArabPixel/WebKitty) by ArabPixel
  (AGPL-3.0), which runs the chains, the payload loader and the per-firmware
  offline cache. Vendored unmodified except for the two changes listed in
  [NOTICE.md](NOTICE.md).

## Licence and credits

See [NOTICE.md](NOTICE.md). The exploit chains and payloads belong to their
authors; the host software is AGPL-3.0 and its source is this repository.
