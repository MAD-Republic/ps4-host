# ps4-host

A PlayStation 4 jailbreak host. Open the page in the console's browser and it
reads the firmware, caches what it needs and starts the matching exploit chain,
which then loads GoldHEN. There is nothing to pick and nothing to press.

Live site: **https://mad-republic.github.io/ps4-host/**

## How it works

1. Open the link in the PS4 browser. The page reads the firmware from the console.
2. It caches that firmware's files by itself, so the console can run offline afterwards.
3. It hands off to the exploit chain, which starts on its own after a short countdown.

After a cold boot, open the page again. The jailbreak lasts until you power off.

Turn the console's automatic updates off, and do not sign in to PSN while the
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
| 14.04 | Slopkit + Blackpool |
| 14.05 | FontFace + Exlpo |

Anything newer has no public browser chain.

## What is in here

- `index.html` — the page: logo, status line, detection, automatic offline
  caching and hand-off. No buttons.
- `assets/mad-republic-logo.png` — the logo.
- `webkitty/` — [WebKitty](https://github.com/ArabPixel/WebKitty) by ArabPixel
  (AGPL-3.0), which runs the chains, the payload loader and the per-firmware
  offline cache. Vendored unmodified except for the changes listed in
  [NOTICE.md](NOTICE.md).

## Licence and credits

See [NOTICE.md](NOTICE.md). The exploit chains and payloads belong to their
authors; the host software is AGPL-3.0 and its source is this repository.
