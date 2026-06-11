# Turbo Racer 🏎️

A retro LCD-style car racing game inspired by the handheld gaming devices of the 90s. Built as a single self-contained HTML file with no build step required.

![Game Preview](https://img.shields.io/badge/style-retro_LCD-7b9f3a?style=flat-square)

## Play

Just open `turbo-racer.html` in any modern browser. That's it. No install, no build, no server.

## Features

- **Authentic LCD look** with green-on-green color scheme, scanlines, ghost car shadows, and a chunky handheld device frame
- **3-lane dodge gameplay** with increasing speed as your score climbs
- **Safe spawning system** that guarantees you always have an escape lane
- **Retro sound engine** with background music, move/dodge/crash effects, and milestone chimes (all generated via Web Audio API, no audio files needed)
- **Pause/resume** via button or keyboard
- **Mute toggle** for when you need stealth mode
- **Mobile-friendly** with swipe gestures and large touch buttons
- **How To Play popup** on first load
- **High score tracking** within the session

## Controls

### Keyboard
| Key | Action |
|-----|--------|
| ← → or A D | Switch lanes |
| Enter / Space | Start game |
| P / Escape | Pause / Resume |
| M | Mute / Unmute |

### Touch Screen
- Swipe left/right on the LCD screen
- Tap the ◀ ▶ buttons
- Tap START to begin, ⏸ to pause

## Tech

Single HTML file, zero dependencies on disk. Loads React 18 and Babel from CDN for JSX transpilation. All graphics are inline SVG. All audio is synthesized at runtime via the Web Audio API.

## License

MIT
