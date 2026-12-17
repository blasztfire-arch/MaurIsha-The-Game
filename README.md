# Maura, Where Are You?

A 3D browser game in a single HTML file. You play Isha, searching the city for Maura by following clues and calling out to her.

## Run it

Open `Maura__Where_Are_You.html` in a modern browser. It loads Three.js r128 from the jsDelivr CDN, so you need an internet connection.

To host it, upload that one file to any static web host (rename it to `index.html` if you want it at the site root).

## PC and phone modes

The game detects the device when it loads.

| Setting | PC | Phone or tablet |
|---|---|---|
| Style | Normal or Isometric diorama | Isometric diorama only |
| Shadows, post-processing, anti-aliasing | On | Off |
| Resolution | Up to 2× | 1× |
| Frame rate | Not capped | Capped at 30 fps |
| Roof flags, clouds, live portrait, character outlines | On | Off |

On phones, **Start looking** goes fullscreen and locks landscape. The Pause screen has an **Exit** button that leaves fullscreen and releases the lock. Some browsers, including Safari on iPhone, may not allow this, so turn the phone by hand.

To force a mode for testing, add `?mobile` or `?desktop` to the address.

## Controls

Movement follows the direction you push.

**Touch:** use the joystick on the left side to move, and the **Jump**, **Hold Run** and **Call Maura** buttons.

**Keyboard and mouse:**

| Key | Action |
|---|---|
| W A S D or arrows | Move |
| Mouse drag | Turn the view (Normal style) |
| Shift | Run |
| Space | Jump |
| F | Call out |
| E | Interact |
| X | Extras menu |
| O | Wardrobe |
| H | Companion |
| I | Photo mode |
| C | Pastel colours |
| T | Sunset |
| G | Graphics effects |
| M | Mute |
| P or Esc | Pause |

On PC, the style is under **Extras → Look → Style**.

**Two-player (same keyboard):** turn it on in the Extras menu. Player two uses the arrow keys, Enter to hop, `/` to dash and `.` to call or sniff. Player one then uses WASD.

## Saved progress

Settings and progress are stored in the browser's `localStorage`, so they stay on that device and browser.

## Development notes

- Everything is in the one HTML file. Modules are marked with `// ===== name =====` comments.
- `window.__MOB` is `true` in phone mode.
- Phone performance targets a Redmi 9A (2 GB RAM, Helio G25). It has not yet been confirmed on that device.
