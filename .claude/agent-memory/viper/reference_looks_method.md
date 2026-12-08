---
name: reference-looks-method
description: "How to pick a new seat's tab icon (glyph by name from the font) and color (CIEDE2000 gap + contrast, chroma floor per theme) so the numbers match the AGENT_LOOKS comments"
metadata:
  node_type: memory
  type: reference
  originSessionId: 90f04fdf-81e5-4bf0-9967-52b71f8f84a5
  modified: 2026-12-08T22:26:01.823Z
---

**Icon by name.** `wezterm ls-fonts --text "<chars>"` prints `glyph=md-<name>` and the
font for each codepoint, so the bundled Symbols Nerd Font Mono is its own name index.
Dump the ranges (md U+F0001..F1AF0, fa, oct, cod, fae) in chunks of ~400 chars, parse
with Python. The glyph-name field is padded with NUL bytes: strip `\x00` first (that is
why grep "misbehaved": it saw binary). Exits 1 on big input but still prints. Check
`x_adv` too: most are 11.25 (one cell); md-currency_gbp is 14.7, fine on the fancy bar.

**Color by gap — CIEDE2000 since 2026-12-08.** Min dE00 against every color in
AGENT_LOOKS (named colors via COLOR_NAMES), WCAG contrast against the inactive plate
`#2c2c2a`, floor 4.0; build hands ≥ 5 where the band allows, Berater muted 4.0–4.8
(as bowtie, pathfinder, cupel, degroot). 8-step sRGB grid, theme band in LCh
(hue, chroma, L). Pick in sequence, each pick joining the pool; record final gaps
against the finished bar. Good gaps on this bar run 9–13 dE00.

Why dE00: CIE76 (the method before 12-08, still the "dE" in older comments)
overstates gaps between saturated colors — it put a vivid green 22 from kalman that
dE00 puts at 4.4. But pure dE00 maximizing drifts to greys, which read dim: give each
theme band a chroma floor. Script lived in scratchpad (pick.py, de2k.py, auto.py);
rebuild from this note.

Related: [[project_icon_font_drop]]
