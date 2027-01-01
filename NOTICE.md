# NOTICE — sources, licences and changes

## Host software

The exploit host under `webkitty/` is **[WebKitty](https://github.com/ArabPixel/WebKitty)**
by ArabPixel, licensed **AGPL-3.0** (full text: `webkitty/LICENSE`).

- Upstream commit vendored: `dca53fd56be9fee76b3596b84f8184c4526b0ca9` (1 Jan 2027).
- Retrieved from `https://github.com/ArabPixel/WebKitty` on 1 Jan 2027.
- Because this repository is what GitHub Pages serves, this repository is also
  the complete corresponding source for the hosted version (AGPL-3.0 §13).

### Changes made to WebKitty

1. Removed `CNAME` (it pointed at `webkitty.arabpixel.net`, which would break
   serving from a `github.io` project path).
2. Patched `includes/js/firmware.js` → `getPs4FwVersion()` so a firmware version
   pinned by the landing page (`sessionStorage.fwOverride`, set only by the
   buttons on this site) is used before user-agent detection. With nothing
   pinned, behaviour is unchanged.
3. Added the landing page `index.html` at the repository root, plus this notice
   and the README. Nothing else in `webkitty/` was edited.

## Exploit chains and payloads

WebKitty bundles the chains and payloads below. They are included under
WebKitty's distribution and remain the work and property of their authors,
under their own terms. No licence text was removed.

- PSFree userland and Lapse kernel — abc
- PSFree Lapse modular and bundle — Al-Azif, Feyzee61
- CSSFontFace userland — Nathan Fargo, ufm42
- Slopkit / Relapse / Netctrl / Afterglow ports — Jordy, Sonic-Iso, ufm42, m0zz, Raw Game
- Bad Hoist — Fire30
- BPF Double Free — qwertyoruiopz
- 6.7x kernel exploit — sleirsgoevy
- Netctrl kernel — TheFlow
- Slopkit Blackpool — saudid0s, Mansour
- GoldHEN and the other payloads — the GoldHEN team and each payload's author

Full credit list: `webkitty/README.md` (§ Credits).

## Warning

This is a kernel exploit for a games console. It can crash, hang or require a
cold boot. Run it only on hardware you own, only on firmware listed on the
landing page, and keep the console offline and signed out of PSN while it runs.
