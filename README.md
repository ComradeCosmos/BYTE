# BYTE

> Interactive terminal mascot for RedTeamX — a pixel-art AI daemon that reacts to your commands in real time.

![mood: idle](https://img.shields.io/badge/mood-idle-ff2020?style=flat-square&labelColor=0c0c0c)
![built with](https://img.shields.io/badge/built_with-vanilla_js-e2e2e2?style=flat-square&labelColor=0c0c0c)
![font](https://img.shields.io/badge/font-DM_Mono-e2e2e2?style=flat-square&labelColor=0c0c0c)

---

## What is BYTE?

BYTE-DÆMON is a standalone, zero-dependency HTML widget built for the [RedTeamX](https://github.com/redteamx) cybersecurity club. It renders a pixel-art daemon face on a `<canvas>` inside a retro CRT monitor shell. Type commands into the terminal and BYTE reacts — changing its facial expression, cycling through mood-specific log output, and talking back.

---

## Features

- **Pixel-art canvas rendering** — hand-coded sprite system drawn via `CanvasRenderingContext2D`, scaled at 9× for a crisp pixel aesthetic
- **14 mood states** — idle, happy, sad, angry, excited, confused, nervous, proud, surprised, hype, sleeping, and more
- **Keyword-driven reactions** — BYTE parses your input against pattern rules and responds with mood-appropriate log sequences and dialogue
- **CRT aesthetic** — scanline overlay, vignette, rolling scan beam, and grid background
- **Boot sequence** — plays a POST/kernel boot log on first load
- **Auto-idle** — returns to idle state 6 seconds after the last command
- **Embeddable** — drop in as an `<iframe>` anywhere on your site
- **Themeable** — fully customisable via CSS variables

---

## Usage

### Standalone

Just open `byte.html` in any browser. No build step, no dependencies, no server required.

```bash
open byte.html
```

### Embed via iframe

```html
<iframe
  src="byte.html"
  width="360"
  height="620"
  style="border: none; background: #0c0c0c;">
</iframe>
```

---

## Theming

Override the CSS custom properties in `:root` to change the colour scheme:

```css
:root {
  --daemon-accent: #ff2020;   /* primary red — highlights, borders, caret */
  --daemon-bg:     #080808;   /* screen background */
  --daemon-shell:  #111111;   /* monitor shell */
  --daemon-fg:     #e2e2e2;   /* foreground text */
  --daemon-grid:   #0c0c0c;   /* page background grid */
}
```

---

## Commands & Moods

BYTE responds to keywords anywhere in your input. Some examples:

| Input keyword(s) | Mood triggered |
|---|---|
| `hack`, `exploit`, `pentest`, `xss`, `sqli` | excited |
| `sudo`, `root`, `admin`, `escalate` | proud |
| `kill`, `rm -rf`, `terminate` | angry |
| `virus`, `malware`, `alert` | surprised |
| `error`, `bug`, `crash`, `fail` | sad |
| `help`, `what`, `how`, `why` | confused |
| `hype`, `fire`, `banger`, `goat` | hype |
| `sleep`, `rest`, `zzz` | sleeping |
| `bye`, `exit`, `quit` | sad |
| `wtf`, `huh`, `lol` | nervous |
| anything positive (`good`, `cool`, `awesome`) | happy |
| unrecognised input | nervous |

---

## File Structure

```
byte.html        ← single self-contained file (HTML + CSS + JS)
README.md
```

---

## Built With

- Vanilla JavaScript (ES5-compatible)
- HTML5 Canvas API
- [DM Mono](https://fonts.google.com/specimen/DM+Mono) — Google Fonts (weight 300 & 400)
- Zero external runtime dependencies

---

## Part of RedTeamX

BYTE-DÆMON is the official mascot of **RedTeamX**, the cybersecurity club at Pandit Deendayal Energy University (PDEU), Gandhinagar.

> *"ready. awaiting input."*

---

## License

MIT — free to use, embed, and modify.
